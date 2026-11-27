# THINX

**A small Linux system you can hold in your head.**

![Architecture](https://img.shields.io/badge/architecture-x86__64-132C3E) ![Boot](https://img.shields.io/badge/boot-UEFI-132C3E) ![Image](https://img.shields.io/badge/image-66%20MiB-008786)

THINX boots the running Ubuntu kernel into an interactive BusyBox `ash` shell. The entire Linux userspace runs in RAM. No installed operating system or hard disk is required on the target machine.

This guide is divided into two independent parts: **build the image once, then boot it whenever you like**, either in QEMU or on real hardware.

- [Part I — Build the image](#part-i--build-the-image)
- [Part II — Run the image](#part-ii--run-the-image)
- [What you have built](#what-you-have-built)

## Part I — Build the image

### 1. Install the build dependencies

On an amd64 Ubuntu host:

```bash
sudo apt update
sudo apt install busybox python3 libc-bin kmod zstd dosfstools mtools fdisk \
  grub2-common grub-efi-amd64-signed shim-signed
```

The build uses the host's running kernel and matching modules (`linux-image-$(uname -r)` and `linux-modules-$(uname -r)`). The original procedure was reported tested on Ubuntu 26.10 with kernel `7.3.0-11-generic`.

### 2. Build `thinx.img`

Copy the entire block below into a file named `build.sh`. Run it with `bash build.sh` from the directory where you want the image to appear. Only kernel access may require elevated privileges; the image is assembled without mounting a filesystem or writing to a physical disk.

> **Note:** An existing `thinx.img` in the current directory will be replaced after image verification succeeds.

```bash
#!/usr/bin/env bash
set -euo pipefail
work=$(mktemp -d)
trap 'rm -rf -- "$work"' EXIT
output="$PWD/thinx.img"
kernel_release=$(uname -r)
kernel_image=${KERNEL_IMAGE:-/boot/vmlinuz-$kernel_release}

# Copy and verify the running kernel.
if [ -r "$kernel_image" ]; then
  cp "$kernel_image" "$work/thinx-kernel"
else
  sudo cat "$kernel_image" > "$work/thinx-kernel"
fi

expected=$(awk -v image="boot/vmlinuz-$kernel_release" '$2 == image {print $1}' \
  "/var/lib/dpkg/info/linux-image-$kernel_release.md5sums")
test -n "$expected"
printf '%s  %s\n' "$expected" "$work/thinx-kernel" | md5sum -c -

# Build the BusyBox initramfs.
python3 - "$work" "$kernel_release" <<'PY'
import gzip
import pathlib
import re
import stat
import subprocess
import sys

work = pathlib.Path(sys.argv[1])
release = sys.argv[2]
entries = {}

def add(name, mode, data=b"", major=0, minor=0):
    entries[name] = (mode, data, major, minor)

for directory in ("bin", "dev", "proc", "sys", "tmp", "lib", "lib64", "lib/modules"):
    permissions = 0o1777 if directory == "tmp" else 0o755
    add(directory, stat.S_IFDIR | permissions)

add("dev/console", stat.S_IFCHR | 0o600, major=5, minor=1)

busybox = pathlib.Path("/usr/bin/busybox")
add("bin/busybox", stat.S_IFREG | 0o755, busybox.read_bytes())
applets = subprocess.check_output([busybox, "--list"], text=True)
for applet in applets.splitlines():
    add(f"bin/{applet}", stat.S_IFLNK | 0o777, b"busybox")

libraries = subprocess.check_output(["ldd", busybox], text=True)
for library in re.findall(r"(/[^\s]+) \(0x", libraries):
    path = pathlib.Path(library)
    for parent in reversed(path.parents):
        if parent != pathlib.Path("/"):
            name = str(parent).lstrip("/")
            if name not in entries:
                add(name, stat.S_IFDIR | 0o755)
    add(library.lstrip("/"), stat.S_IFREG | 0o755, path.read_bytes())

modules = {}
for module in ("hid_generic", "usbhid", "bochs"):
    dependencies = subprocess.check_output(
        ["modprobe", "--set-version", release, "--show-depends", module],
        text=True,
    )
    for line in dependencies.splitlines():
        if line.startswith("insmod "):
            path = pathlib.Path(line.split()[1])
            modules[path.name.removesuffix(".zst")] = path

init = """#!/bin/ash
export PATH=/bin HOME=/ TERM=linux
mount -t devtmpfs devtmpfs /dev
mount -t proc proc /proc
mount -t sysfs sysfs /sys
"""
for name, path in modules.items():
    data = (
        subprocess.check_output(["zstd", "-dc", path])
        if path.suffix == ".zst"
        else path.read_bytes()
    )
    add(f"lib/modules/{name}", stat.S_IFREG | 0o644, data)
    init += f"insmod /lib/modules/{name}\n"

init += """
printf '\\nThinx — BusyBox ash\\n'
while true; do
    setsid cttyhack /bin/ash -i
done
"""
add("init", stat.S_IFREG | 0o755, init.encode())
add("TRAILER!!!", 0)

with gzip.GzipFile(work / "initramfs.gz", "wb", mtime=0) as archive:
    for inode, (name, (mode, data, major, minor)) in enumerate(entries.items(), 1):
        filename = name.encode() + b"\0"
        links = 2 if stat.S_ISDIR(mode) else 1
        fields = (inode, mode, 0, 0, links, 0, len(data),
                  0, 0, major, minor, len(filename), 0)
        header = b"070701" + "".join(f"{value:08x}" for value in fields).encode() + filename
        archive.write(header + b"\0" * (-len(header) % 4))
        archive.write(data + b"\0" * (-len(data) % 4))
PY

# Configure GRUB.
cat > "$work/grub.cfg" <<'GRUB'
search --no-floppy --file --set=root /thinx-kernel
loadfont /boot/grub/unicode.pf2
set gfxmode=auto
terminal_output gfxterm
terminal_input console
set gfxpayload=keep
set timeout=2

menuentry 'Thinx' {
    search --no-floppy --file --set=root /thinx-kernel
    linux /thinx-kernel quiet console=tty1 rdinit=/init
    initrd /initramfs.gz
}

menuentry 'Thinx (serial console)' {
    search --no-floppy --file --set=root /thinx-kernel
    linux /thinx-kernel quiet console=tty1 console=ttyS0,115200n8 rdinit=/init
    initrd /initramfs.gz
}
GRUB

# Create the 64 MiB EFI system partition.
esp="$work/esp.fat"
truncate -s 64M "$esp"
mkfs.vfat -F 32 -n THINX "$esp"
mmd -i "$esp" ::/EFI ::/EFI/BOOT ::/EFI/ubuntu ::/boot ::/boot/grub
mcopy -i "$esp" /usr/lib/shim/shimx64.efi.signed ::/EFI/BOOT/BOOTX64.EFI
mcopy -i "$esp" /usr/lib/grub/x86_64-efi-signed/grubx64.efi.signed ::/EFI/BOOT/grubx64.efi
for folder in EFI/BOOT EFI/ubuntu boot/grub; do
  mcopy -i "$esp" "$work/grub.cfg" "::/$folder/grub.cfg"
done
mcopy -i "$esp" /usr/share/grub/unicode.pf2 ::/boot/grub/
mcopy -i "$esp" "$work/thinx-kernel" "$work/initramfs.gz" ::/
fsck.fat -n "$esp"

# Assemble and verify the GPT disk image.
disk="$work/thinx.img"
truncate -s 66M "$disk"
sfdisk "$disk" <<'GPT'
label: gpt
start=2048, size=131072, type=uefi
GPT
dd if="$esp" of="$disk" bs=1M seek=1 conv=notrunc status=none
sfdisk --verify "$disk"
mdir -i "$disk@@1048576" ::/EFI/BOOT
cp --sparse=always "$disk" "$output"
sha256sum "$output"
```

If the kernel is available at another readable path, use `KERNEL_IMAGE=/path/to/kernel bash build.sh`. It must still match the installed kernel checksum.

### 3. Keep the result

```bash
ls -lh thinx.img
sha256sum thinx.img
```

The build is now complete. You can close the terminal, move the image to another machine, or archive it for later. None of the build variables or temporary files are needed to boot it.

---

## Part II — Run the image

### Option A — QEMU

QEMU is not required to build THINX. On an Ubuntu machine where you want to run the image, install:

```bash
sudo apt install qemu-system-x86 qemu-system-gui ovmf
```

Open a terminal in the directory containing `thinx.img`. Copy the following block into `run.sh`, then execute `bash run.sh` whenever you want to boot THINX.

```bash
#!/usr/bin/env bash
set -euo pipefail
cd -- "$(dirname -- "${BASH_SOURCE[0]}")"
test -f thinx.img

# Keep a private, writable copy of the UEFI variable store.
if [ ! -e OVMF_VARS.fd ]; then
  cp /usr/share/OVMF/OVMF_VARS_4M.fd OVMF_VARS.fd
fi
chmod u+w OVMF_VARS.fd

qemu-system-x86_64 \
  -machine q35 -m 512 -nic none \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
  -drive if=pflash,format=raw,file=./OVMF_VARS.fd \
  -device qemu-xhci \
  -drive if=none,id=stick,format=raw,readonly=on,file=./thinx.img \
  -device usb-storage,drive=stick,bootindex=1 \
  -vga none -device VGA,xres=1280,yres=960 \
  -display gtk
```

This configuration emulates a UEFI computer with 512 MiB of RAM, no network, a 1280 × 960 display configuration, and a read-only USB boot drive. The actual guest display mode is selected by firmware and GRUB.

The OVMF firmware filenames may vary by Ubuntu release. If necessary, inspect `/usr/share/OVMF/` and select a matching CODE/VARS pair. To use the serial GRUB entry, add `-serial stdio` to the QEMU command.

### Option B — A physical USB flash drive

> **Warning:** Restoring a disk image erases the selected drive. Double-check its model and capacity before proceeding.

1. Open Ubuntu Disks and select the **whole USB drive**.
2. Choose **Restore Disk Image** from the drive menu and select `thinx.img`.
3. Restart the computer and select the USB drive from its UEFI boot menu.
4. Let GRUB start **Thinx**.

The image targets x86-64 UEFI systems, not legacy BIOS or ARM machines. Signed Ubuntu bootloaders are included, but Secure Boot compatibility depends on the target firmware and trust configuration.

### First commands

At the BusyBox prompt, try:

```sh
uname -r
tty
ls /
cat /proc/meminfo
mount
busybox --list
```

The local console should be `/dev/tty1`. Exiting `ash` starts a fresh shell; it does not shut down the machine. Files created in RAM disappear when the machine reboots.

---

## What you have built

```text
UEFI firmware
    |
    v
Ubuntu shim + GRUB
    |
    v
Linux kernel + compressed initramfs
    |
    v
/init (PID 1)
    |
    v
BusyBox ash
```

| Component | Purpose |
| --- | --- |
| GPT disk image | 66 MiB bootable disk |
| FAT32 EFI partition | 64 MiB containing the boot files |
| Shim and GRUB | Load the kernel and initramfs |
| Ubuntu kernel | Hardware support and Linux system calls |
| Initramfs | Root filesystem unpacked into RAM |
| `/init` | Mounts kernel filesystems, loads modules, starts the shell |
| BusyBox | Shell and Unix utilities in one executable |

The Python build code writes a compressed `newc` CPIO archive, including a root-owned `/dev/console` device node. The initramfs contains BusyBox, its shared libraries, and selected keyboard and display modules. Python itself is a **build dependency**, not part of the resulting guest system.

This is deliberately the minimal, non-persistent edition of THINX. It does not include a package manager, desktop environment, or persistent data partition. The fixed-size EFI partition must be large enough for the selected host kernel and initramfs.

**Ordinary Unix, made understandable.**
