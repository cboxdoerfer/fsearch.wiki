# 1. Install build dependencies
## Ubuntu & Debian & Linux Mint
```bash
sudo apt install git build-essential automake autopoint autoconf libtool pkg-config intltool autoconf-archive libicu-dev libpcre3-dev libglib2.0-dev libgtk-3-dev libxml2-utils
```
## Fedora
```bash
sudo dnf install automake autoconf intltool libtool autoconf-archive pkgconfig glib2-devel gtk3-devel libicu-devel
```

## openSUSE
```bash
sudo zypper install automake autoconf intltool libtool autoconf-archive pkgconfig glib2-devel gtk3-devel libicu-devel
```
## Arch Linux & Manjaro
```bash
sudo pacman -S git autoconf-archive intltool pcre gtk3 icu
```

# 2. Get the source
```bash
git clone https://github.com/cboxdoerfer/fsearch.git
cd fsearch
```
# 3. Build (and install)
```bash
./autogen.sh
./configure
make && sudo make install
```
