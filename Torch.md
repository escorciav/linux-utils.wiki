#1. Install requirements

If you (a) have a backup plan, or (b) no care to break things or (c) no care about start from scratch, execute this file.

This is a step by step solution, doing pretty much the same by yourself.

## Fedora 24

```bash
sudo dnf install cmake curl readline-devel ncurses-devel nodejs npm czmq czmq-devel
```

For go back, remove the previous one. In my case, also:

```bash
sudo dnf remove cmake cmake-data czmq czmq-devel jsoncpp libsodium libuv ncurses-c++-libs ncurses-devel nodejs npm openpgm readline-devel zeromq zeromq-devel  
```

BTW, if you want to go back check indexes in `dnf history`. There should be a good to go back to a specific index 😉 .