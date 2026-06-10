# u-center

UNOFFICIAL Debian packaging of u-blox u-center. 

## Install

1. Download .deb package from [Releases](../../releases).
2. Install .deb package:
```sh
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install "$PWD"/u-center*.deb
```
3. Add current user to dialout group to access serial devices:
```sh
sudo usermod -aG dialout "$USER"
```
4. Reboot or logout/login.
