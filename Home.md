# Welcome
Welcome to the documentation for Minecraft Pack Manager (MPM) !

Below, you will find the main ideas behind using MPM. There is also dedicates guide on the sidebar, for:
+ pack makers
+ server owners
+ players

Check out the section(s) that interest you !

# MPM Concepts
## Mods and Overrides
Modpacks are made from mods, and additional files. Following the terminology used in the cursefore format, any additional file is called an **override**. It can be a mod's config file, a CraftTweaker script or anything else, really.

**Mods** are mods _which are available on curseforge_. MPM actually depends on the curseforge service and just downloads mods from them. If you include mods in you modpack that are not available on curseforge, the Curse/Twitch App handles them as overrides, and so does MPM.

## Packmodes

MPM enriches the modpack representation used by curse by adding **packmodes**. Packmodes are simply a set of mods and overrides that are related together. Packmodes can depend on another packmode, meaning they include everything their parent packmodes has.

There is a special packmodes, named `server`. It always exists, and all packmodes implicitely depends on `server`. Why ? Because in your modpack, there is a set of mods you *must* have in order to connect to a server. This is the `server` packmode.

Packmodes are used to distinguish between client-only mods and server mods, to have a LITE version of your modpack, and more. You can fine-grain the client configuration, for instance by grouping JEI addons in a packmodes, or ambiance mods into one, so that players can choose what they want.

Packmodes are remembered when you update a snapshot (see below), so you only have to assign a mods or an overrides once.


## Snapshots
Snapshot is the name of the augmented representation MPM creates from a zip files exported by the Curse/Twitch App. It is also a zip file, very much alike the original, but with additional files. They contains the information about which mods and overrides belong to which packmodes, for instance.

They are created using the command `./mpm.py snapshot CURSE_ZIP SNAPSHOT_PATH`.



# MPM Workflow
MPM augments the format of the curse app. You have to develop your pack in the curse app, and then export it to a zip file, using the "export" functionality. Then, MPM comes into play.

The following diagram shows how MPM is used:

```
                                        mpm.py release
                                      ┌────────────────> curse zip or server files
           mpm.py snapshot            │
Curse zip ────────────────> MPM's snapshot
                                      │
                                      └────────────────> modpack update (including remote server)
                                        mpm.py update
```
## Releases
You might wonder why you start from a Curse zip, only to go back to a curse zip. In between, you have packmodes, meaning you can assign some mods to a "LITE" packmode, some others to a "full" packmode, and then have a single modpack developpement instance for both your LITE modpack and full-fledged modpack. They share configurations and everything, the LITE version just removes a bunch of things.

Releases subcommands can also be used to generate the server files for your modpack, with only some packmodes. You want to exclude all client-only mods ? Just create the serverfiles for the packmode "server", and none of them are included ! (that is even the default behavior for a serverfiles releas)

## Updates
Using it's format, MPM can update client just before the pack starts in an intelligent manner. MPM supports updating from an http server, for instance you github master branch for the pack. It also only updates the files that needs to be, mods or overrides, so the update is quicker than re-installing the pack.

So you can have a github page with you pack release, and when you merge your work in a specific branch, all clients will automatically update to the latest version. What about your server ? You run the update command on the server, and it is updated remotely. It's that easy.