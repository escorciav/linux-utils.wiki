My first steps after installing Fedora

# adding steroids

```bash
sudo dnf update
sudo dnf install dkms screen 
```

# ssh: enable it on boot and restart

```bash
sudo systemctl enable sshd
sudo systemctl restart sshd
```