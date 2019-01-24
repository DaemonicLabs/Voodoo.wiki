Voodoo packs can be packages in a multitude of ways

### SkCraft

command: `pack sk`

prepares a folder to upload to your webserver

please also follow the [Initial Steps]{(https://github.com/SKCraft/Launcher/wiki/Initial-Steps)  
compiling and distributing the launcher along a multimc pack is not necessary but will work  
so you may save yourself the hassle

### Multimc

requires having deployed `sk` already

requires the following configuration in the pack
```kotlin
pack {
    multimc {
        skPackUrl = "replace-me"
    }
}
```
with skPackUrl pointing to the SKLauncher pack json

command: `pack mmc`

this uses `Hex` a reimplementation of the SKLauncher Client
it is bundled as a MultiMC instance,  
it will selfupdate the pack and `Hex`

### Multimc-static

requires having deployed `sk` already

requires the following configuration in the pack
```kotlin
pack {
    multimc {
        skPackUrl = "replace-me"
    }
}
```
with skPackUrl pointing to the SKLauncher pack json

command: `pack mmc-static`

same as `Multimc`, but `Hex` will not selfupdate

### Multimc-fat

command: `pack mmc-fat`

This will produce a MultiMC pack with all files included and no selfupdating behaviour at all

### Curse

command: `pack curse`

This produces a zip that should be ready for uplading to curseforge,
a html modlist is included, but please chekc the redistribution rights for any mods not on curse
