Cool things  for Fedora

# Recommendations after install it

## adding steroids

```bash
sudo dnf update
sudo dnf install dkms screen htop vim-enhanced environment-modules fuse-sshfs
```

## ssh: enable it on boot and restart

```bash
sudo systemctl enable sshd
sudo systemctl restart sshd
```

# Build RPM

- The best [guide](https://ask.fedoraproject.org/en/question/87205/how-do-i-install-a-src-rpm-with-dnf/) to compile RPMs as non-root user.

  I would just add that you can replace gcc by the specs-file (with `.specs` extension) for the step `sudo dnf builddep gcc`