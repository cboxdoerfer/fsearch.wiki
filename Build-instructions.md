# 1. Install build dependencies
## Ubuntu & Debian & Linux Mint
```bash
sudo apt install git build-essential meson libtool pkg-config intltool libicu-dev libpcre2-dev libglib2.0-dev libgtk-3-dev libxml2-utils
```
## Fedora
```bash
sudo dnf install meson intltool libtool pkgconfig glib2-devel gtk3-devel libicu-devel pcre2-devel
```

## openSUSE
```bash
sudo zypper install meson intltool libtool pkgconfig glib2-devel gtk3-devel libicu-devel pcre2-devel
```
## Arch Linux & Manjaro
```bash
sudo pacman -S git meson intltool pcre2 gtk3 icu
```

# 2. Get the source
```bash
git clone https://github.com/cboxdoerfer/fsearch.git
cd fsearch
```
# 3. Build (and install)
```bash
meson builddir
ninja -C builddir install
```
