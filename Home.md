# Introduction
Welcome to the documentation for the Minecraft Pack Manager (MPM) !

MPM is a utility to create, release and update minecraft modpacks easily, that works on top of the Curse/Twich app (and forge). The main features are:
- Easy modpack variants (e.g. a LITE version)
- Easy modpack release (both server files and modpack zip)
- Easy server update in a single command
- Automated modpack update upon launch (e.g. in MultiMC)
- Fine-grained modpack customization by end players

Most of those functionalities rely on **packmodes** (see [Concepts](concepts)).

# Tutorials

Concepts useful for using MPM are documented on the [Concepts](Concepts) page. The general workflow for using MPM is documented below. It explains how MPM works.

There are also several guides targeted at different users:
+ [Pack maker guide](Pack_maker_guide)
+ [Server owner guide](Server_owner_guide)
+ [Player guide](Player_guide)

The MPM commands are documented on the page [Commands](commands). You can also use the integrated documentation using `./mpm.py -h`

# MPM Workflow
MPM augments the format of the curse app. You have to develop your pack in the curse app, and then export it to a zip file, using the "export" functionality. Then, MPM comes into play.

The following diagram shows how MPM is used:

```
                                                        mpm.py release serverfiles
                                                       ┌──────────────────────────> server files
                                        mpm.py release │
                                      ┌────────────────┤
           mpm.py snapshot            │                │
Curse zip ────────────────> MPM's snapshot             └────────────────────> curse zip
                                      │                 mpm.py release curse
                                      │
                                      │
                                      └────────────────> modpack update (including remote server)
                                        mpm.py update
```

## Snapshot
The first step is always to create a snapshot with mpm. This augments the modpack representation with more informations that MPM needs, such as packmodes.

## Releases
This step is for created the server files or the zip file to submit to curse and/or give to player for installing the pack. If you wonder what you gain by starting with a curse zip and then use MPM only to go back to a curse zip, the answer is: packmodes, server files, and easy updates.

Once all mods have been assigned to a packmode by creating a snapshot, MPM can create a curse zip using only a subset of the packmodes. This allows make your complete and LITE pack in the same profile in teh twicth app, and let MPM handle which mods goes into which variant.

MPM can create in a single command the serverfiles for your pack, with the actual mods' jar in it, and only including mods that should be on the server (either because they are required, or because they are server-side only).


## Updates
Finally, MPM can update a remote server (using FTP) in a single command, update a client's pack upon launch (useful for those who have MultiMC) and can update to a remote version, e.g. a github repository. That way, players' instances are always in sync with your server, and they don't have to do a thing.

Updates are efficient. Only mods that needs to be removed, updated or added are changed, and only overrides that were actually modified are changed. The version comparison allows for small overhead when launching the pack.

It also means clients can add mods beside MPM: MPM won't touch those, because they were not added by MPM.