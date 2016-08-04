# 1. Install build dependencies
## Ubuntu & Debian
```bash
sudo apt install git build-essential automake autoconf libtool pkg-config intltool autoconf-archive libpcre3-dev libglib2.0-dev libgtk-3-dev libxml2-utils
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
