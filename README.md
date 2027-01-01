# Krang

Custom **LLVM/Clang + GNOME + systemd** Gentoo profile for building local binary packages (`binpkgs`).

---

## Overview & Specifications

* **Toolchain:** LLVM/Clang (`llvm-libunwind`, `lld`)
* **Init & Desktop:** `systemd` + Wayland-first GNOME desktop
* **Target Architecture:** `x86-64-v3` tuned for AMD Zen 3 (`-march=x86-64-v3 -mtune=znver3`)
* **ABI / Multilib:** Pure 64-bit (`x86-64`) by default; 32-bit multilib (`abi_x86_32`) enabled strictly where required for gaming (`mesa`, `nvidia-drivers`, `steam`)
* **Graphics:** NVIDIA (`nvidia-drivers` with open kernel modules, NVENC/NVDEC) & AMD (`amdgpu`, `radeonsi`, VA-API)
* **Localization:** English (`en`, `en-US`) and Dutch (`nl`)

---

## Global USE Flags

```text
X aac acl acpi alsa amd64 asm audit avif bluetooth branding bzip2 cairo cet clang
colord crypt cryptsetup dav1d dbus dist-kernel dri dts eds encode evo exif ffmpeg flac
flatpak fontconfig fpm ftp gdbm gdk-pixbuf gif gnome gnome-keyring gnome-online-accounts
gnome-shell google gstreamer gtk gtk3 gtk4 iconv icu imagemagick introspection ipv6 jit
jpeg jpeg2k jpegxl keyring lame lcms libnotify libtirpc llvm-libunwind lm-sensors lvm
lz4 lzma lzo mad matroska mng modules-compress modules-sign mp3 mp4 mpeg multilib
nautilus ncurses networkmanager nfs nftables nls nvdec nvenc ogg opengl openmp orc pam
pango pcre pdf pipewire png policykit ppds pulseaudio qml qsv rar readline screencast
sdl seccomp secureboot smart sound spell ssl svg systemd test-rust theora threads tiff
tpm tracker truetype udev udisks ukify unicode upower usb v4l vaapi vorbis vpx vulkan
wayland webkit webp wxwidgets x264 x265 xattr xcb xft xml zip zlib zstd
```
