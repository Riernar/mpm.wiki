This subcommand creates files ready for use on a server (excluding forge).

# Help message
```
usage: mpm.py release serverfiles [-h] [-f] [--include-mpm]
                                  snapshot output_zip
                                  [packmode [packmode ...]]

Creates the server files for the selected packmodes, with mods' jar and
overrides. Be mindfule of mods' licence before ditributing this. WARNING: this
does *not* contains minecraft or minecraftforge

positional arguments:
  snapshot       Path to the snapshot file generated with 'mpm snapshot'
  output_zip     Path to the zip file to create
  packmode       Packmodes to export to the release. MPM will only include
                 mods and overrides belonging to those packmodes or their
                 dependencies. Defaults to 'server'

optional arguments:
  -h, --help     show this help message and exit
  -f, --force    overwrite the output zip if it already exists
  --include-mpm  Bundle MPM into the release, ready tor use fo auto-updates
```