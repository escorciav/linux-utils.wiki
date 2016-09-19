My first steps after installing Fedora

# adding steroids

```bash
sudo dnf update
sudo dnf install dkms screen htop vim-enhanced environment-modules fuse-sshfs
```

# ssh: enable it on boot and restart

```bash
sudo systemctl enable sshd
sudo systemctl restart sshd
```