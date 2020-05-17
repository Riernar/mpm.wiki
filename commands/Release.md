This subcommands creates serverfiles and curse zip to release your modpack.

# Help message
```
usage: mpm.py release [-h] {curse,serverfiles} ...

Creates a curse modpack zip or server files from a MPM snapshot

positional arguments:
  {curse,serverfiles}  Release type
    curse              Makes a curse modpack zip. Used to release a pack
                       version for Curse or MultiMC
    serverfiles        Creates server files, with mod jars and overrides.
                       Doesn't include minecraft or minecraftforge

optional arguments:
  -h, --help           show this help message and exit
```

### Curse
This subcommand create curse zip for submitting your modpack to curse, and for client installation. See [Curse subcommand](Curse)

### Serverfiles
This subcommand creates files ready for use on a server (excluding forge). See [Serverfiles subcommand](Serverfiles)