Commands and process that I search every once in a while

# ssh-agent running?

```
if [ $(ps ax | grep [s]sh-agent | wc -l) -gt 0 ] ; then
    echo "ssh-agent is already running"
else
    eval $(ssh-agent -s)
    if [ "$(ssh-add -l)" == "The agent has no identities." ] ; then
        echo "add you key to ssh-agent";
    fi
fi
```

Credits: [SO](https://stackoverflow.com/a/48509425)

# Add key to ssh-agent

```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```

Credits: [Github](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#adding-your-ssh-key-to-the-ssh-agent)

# tar

## add files not symlinks

Apparently, tar adds symlink-files as symlinks (which is really nice), to archive the file itself use `-h`.

Credits: [SO](https://unix.stackexchange.com/questions/32633/how-to-create-backup-from-symbolic-links)

## track progress

WIP: not test

`tar cf - /folder-with-big-files -P | pv -s $(du -sb /folder-with-big-files | awk '{print $1}') | gzip > big-files.tar.gz`

Credits: [SE](https://superuser.com/questions/168749/is-there-a-way-to-see-any-tar-progress-per-file?answertab=votes#tab-top)

# rsync

WIP: nice explanation [here](https://www.tecmint.com/sync-new-changed-modified-files-rsync-linux/)

The simplest instantiation, but not the best transfer performance

`rsync -a --progress /source/a/ /dest/a`

in case you don't wanna preserve ownerships (users, etc.)

`rsync -rlptD --progress /source/a/ /dest/a`

## considerations for exFAT drives

Apparently, exFAT drives are picky. Hopefully, there are workarounds:

`rsync -rltD --progress /source/a/ /dest/a`

Check [this](https://www.scivision.co/rsync-to-exfat-drive/) from details

Thanks: Bhautik Joshi

# Split

Split large files in chunks of ~5G.

`split -b 5G big-filename big-filename.part`

To recover the original file just do:

`cat big-filename.part* > big-filename`

Credits: [tecmint](https://www.tecmint.com/split-large-tar-into-multiple-files-of-certain-size/)

# md5

md5sum in Linux

md5 in [osx](http://osxdaily.com/2009/10/13/check-md5-hash-on-your-mac/)

# other unix tricks

WIP: move them from [gist](https://gist.github.com/escorciav/c283bad0e98f01ac86b565fd7b83e71a) to here.