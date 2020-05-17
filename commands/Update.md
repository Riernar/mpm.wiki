This commands update a modpack installation (local client or over FTP for minecraft servers), either from a local snpashot or using a snpashot on a web server (e.g. a github repository).

# Help message

```
usage: mpm.py update [-h] [-u {local,http}] [-i {local,ftp}]
                     source install [packmode [packmode ...]]

Updates a modpack installation to a different version and/or set of packmodes

positional arguments:
  source                Update source, by default a path. See also --update
  install               Installation path or url, by default a path. See also
                        --pack
  packmode              Packmodes to update to. MPM will only install mods and
                        overrides belonging to those packmodes and their
                        dependencies, and remove others mods and overrides it
                        knows of

optional arguments:
  -h, --help            show this help message and exit
  -u {local,http}, --update {local,http}
                        Specifies the type of the update source. Defaults to
                        'local'. LOCAL: path to a local MPM snapshot file.
                        HTTP: url to a http(s) server exposing the content of
                        the MPM snapshot
  -i {local,ftp}, --install {local,ftp}
                        Specifies the type of the pack installation. Defaults
                        to 'local'. LOCAL: ath to a local modpack directory.
                        FTP: ftp url to a remote modpack installtion, e.g. a
                        hosted minecraft server

NOTE: Changing packmodes without changing versions is fully supported
```