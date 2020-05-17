MPM has built-in documetation accessible with the `--help` or `-h` flag.

```
usage: mpm.py [-h] [-d] [-l LOGDIR] {snapshot,release,update} ...

Minecraft Pack Manager -- Helps manage minecraft modpacks

positional arguments:
  {snapshot,release,update}
                        Available subcommands:
    snapshot            Creates a snapshot from a curse-generated zip.
                        Snapshots are an improved version of curse's modpack
                        zip
    release             Creates a curse modpack zip or server files from a MPM
                        snapshot
    update              Updates a modpack installation from a MPM snapshot

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           Activate debug mode on the console
  -l LOGDIR, --logdir LOGDIR
                        Path to the directory to write the log into. If a file
                        is provided, its parent is used
```

### Snapshot
This subcommand creates or updates snapshots. See [Snapshot command](Snapshot)

### Release
This subcommands creates serverfiles and curse zip to release your modpack. See [Release command](Release)

### Update
This subcommands update a modpack installation (local client or over FTP for minecraft servers), either from a local snpashot or using a snpashot on a web server (e.g. a github repository). See [Update command](Update)