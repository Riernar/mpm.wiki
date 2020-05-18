This guides assumes familiarity with important [Concepts](Concepts). If you are not familiar with that, read the page first.

# Introduction
This guide is targeted at pack makers. MPM will assist in creating serverfiles and releases, as well as creating pack variants



# Main Steps
When developping a pack with MPM, the main steps are:
- create your modpack in the curse/twitch app and export it as a *curse zip*
- create a *snapshot* with `mpm.py snapshot`
- create the release files for the server and your pack variants
- Repeat above for each version



# Creating snapshot
This is easy to do with the `mpm.py snapshot` command. See [its documentation](Snapshot) for the arguments. Snapshots are also updated with the same command.

When creating a snapshot, GUIs will open to assign your mods and overrides to *packmodes*. By default, only the packmode `server` exists. It should contain mods (and associated overrides) that should be on __both__ client and server for your modpack to work. In particular:
- Put server-side only mods and overrides in a different packmode, e.g. `server-addon`
- Put client-side only mods and overrides (textures, etc...) in a different packmode, e.g. `client`

> If you don't have server-side only mods, you can just have a `client` and a `server` packmode

Assigning mods and overrides like that marks them as client or server. This will be useful when releasing your modpack. Packmodes are remembered upon mod updated, so you'll only ever have to assign a mod once. Similarly, overrides are identified by their path within the `minecraft/` directory, so as long as they are not renamed, there packmode are remembered too.

This means the first snapshot you'll create will be a long process, because you will have to assign every mod and overrides (don't fret about overrides, you can assign whole folders in a few clicks !). When updating your pack after that, you'll only have to assign new mods and overrides.

> In case you want to modify the assignements, MPM will always launch the GUIs. If you have nothing to do, just click "finish" or close th windows

### Including MPM
If you plan on allowing users to use MPM to update their pack install, and want MPM to update itself, you'll have to specify the `--include-mpm` flag to the `mpm.py snapshot` command. This causes MPM to copy its files inside the snapshot.

> WARNING: once you have included MPM once, if you forget to include it afterwards, MPM will de-install itself from the clients

### Pack variants
If you want to have pack variants, use different packmodes for the variants and their dependencies. If you want a lite pack variant, here is what you can do:

- put shared mods and overrides in the `server` packmode
    + this include configs, crafttweaker scripts, etc...
- Create a packmode `server-addon` and put in it mods and overrides that are server-side only. It automatically depends on `server` and therefore include everything in it
- Create a packmode `lite`. Put in it mods and overrides that are both in your LITE and FULL version, and that must be on the client and the server for the lite variant to work
- Create a packmode `full`, that depends on `lite` Put mods and overrides that are in the FULL version only, and that must be on both the client and the server for the full variants.
- Create a packmode `server-lite` that depends on both `server-addon` and `lite`
- Create a packmode `server-full` that depends on both `server-addon` and `full`
- Create a packmode `client-lite` that depends on `lite`. Add in mods and overrides that are client-side only and that are in both FULL and LITE variants
- Create a packmode `client-full` that depends on `client-lite`, and put in it all client-side only mods and overrides that are only present in the FULL variants of your pack

> If you don't have server-only mods or overrides, you can skip the `server-addon` packmode, and rename `lite` and `full` to `server-lite` and `server-full`

### Fine-grained configuration
You can go further and allow players to fine-tune their pack by adding more packmodes.
For instance, you can have a `HUD` packmode that groups all mods and overrides that improve the user interface (e.g. Overloaded Armor Bar, JourneyMap, etc...), an `jei-addon` packmode that contains the memory-hungry jei addons, etc...

Players will be able to pick the components they want.

It is a good idea to then create a `client-all` packmode or something like that that just includes everything for the client.



# Releasing your pack
Once you have created your snapshot, you have at least two packmodes, `client` and `server` (or other names, you chose them !).
Then, there are 3 kind of release you might want to do:
- a *curse zip* release (e.g. to submit your modpack to curse, or for a first install)
- a serverfiles release (for create the files for a server)
- a MPM release, so that players can update their pack using MPM

## Curse zip release
This is done with the `mpm.py release curse` command. Head over to its [documentation](Curse) for it's arguments. We will only highlight techniques you might want to know off here.

Since you want to create a *curse zip* for clients, create a *curse zip* for the `client` packmode, by specifying it at the end of the command:

```bash
$ ./mpm.py release curse PATH_TO_SNAPSHOT OUTPUT_ZIP client
```

> MPM resolve all dependencies automatically. You don't have to manually include them all

### Including MPM
If you want to give the option to users to update their pack installation using MPM, or to change packmodes, use the `--include-mpm` flag. This will cause MPM to add itself to the curse zip as an override, as well as a cache file. When the player install the pack using the generated *curse zip* (with the curse/twitch app or MultiMC, for instance), they will have a `minecraft/mpm/` directory in their pack that contains MPM, ready for updates. They will also have a `minecraft/pack-manifest.json` file, that MPM uses to keep track of the state of the modpack.

### Modpack variants
If you are making modpack variants, you took care of everything when creating the snapshot. You just have to select the proper packmode(s) to export to the *curse zip*. 

If you used the names suggested in the previous section, it is really easy since MPM solves the dependencies automatically:
- to generate the LITE client *curse zip*, use
```bash
$ ./mpm.py release curse PATH_TO_SNAPSHOT OUTPUT_ZIP client-lite
```
- to generate the FULL client *curse zip*, use
```bash
$ ./mpm.py release curse PATH_TO_SNAPSHOT OUTPUT_ZIP client-full
```

## Serverfiles release
Creating a zip for a server is done with the `mpm.py serverfiles` command. Head over to its [documentation](Serverfiles) for its arguments. It generates a .zip file that contains mods' jar file and overrides, to use for a server. Since it contains jar files, please check that you are not violating a mod's license before distributing that file.

Since you only want to include server mods in your server release, the `mpm.py serverfiles` command *by default* only exports the `server` packmode. If you have server-only mods and overrides, add the necessary packmode at the end of the command.

If you used the names suggested in the previous section, use
```bash
$ ./mpm.py release serverfiles PATH_TO_SNAPSHOT OUTPUT_FILE server-addon
```

> NOTE: MPM does *not* handle forge and doesn't even know it exists. You'll have to add the forge files manually to the zip. This usually just boils down to a minecraft server jar, and a forge-specific jar. The forge server installer provides them to you

### Modpack variants
If you are creating modpack variants, you did all the work when creating the first snapshot. You just have to specify the proper packmode(s) to export.

If you used the suggested names above, since we used dependencies to avoid having multiple packmodes to specify, you can use:

```bash
$ ./mpm.py release serverfiles PATH_TO_SNAPSHOT OUTPUT_FILE server-lite
```
for the LITE server files, and 

```bash
$ ./mpm.py release serverfiles PATH_TO_SNAPSHOT OUTPUT_FILE server-full
```
for the FULL server files