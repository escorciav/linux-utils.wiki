My first steps after installing Fedora

# adding steroids

```bash
sudo dnf update
sudo dnf install dkms screen htop vim-enhanced environment-modules fuse-sshfs
```

## Extras torch

```bash
sudo dnf install cmake curl readline-devel ncurses-devel nodejs npm czmq czmq-devel
```

For go back, remove the followings:

```bash
sudo dnf remove cmake cmake-data czmq czmq-devel jsoncpp libsodium libuv ncurses-c++-libs ncurses-devel nodejs npm openpgm readline-devel zeromq zeromq-devel  
```

BTW, dnf should have something like history that you just say go back to this point.

# ssh: enable it on boot and restart

```bash
sudo systemctl enable sshd
sudo systemctl restart sshd
```