This command creates or updates snapshots.

# Help message

```
usage: mpm.py snapshot [-h] [-v {MINOR,MEDIUM,MAJOR}] [--include-mpm]
                       curse_zip snapshot

Creates or updates a snapshot zip from the provided curse modpack zip

positional arguments:
  curse_zip             path to the zip file exported by the curse/twitch app
  snapshot              path to the snapshot file to create or update

optional arguments:
  -h, --help            show this help message and exit
  -v {MINOR,MEDIUM,MAJOR}, --version-incr {MINOR,MEDIUM,MAJOR}
                        Version number of the snapshot to increase. Defaults
                        to MINOR
  --include-mpm         Bundle MPM into the snapshot as an override. This is
                        useful when client update from an http server and you
                        want to update MPM with the pack (you still need to
                        use --include-mpm to bundle it in the release)
```