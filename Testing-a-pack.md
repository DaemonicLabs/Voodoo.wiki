Currently there is 2 ways to test a pack

### Multimc

requires multimc to be on the path and possible to invoke from commandline

command: `test mmc`

example: `java -jar boostra-voodoo.jar packs/cotm.voodoo.kts build - test mmc`

this will create a new instance (or update the existing test instance) in multimc  
and launch it


### SKLauncher

[package](./Package-and-Deployment) the pack with `sk`  
and use the [Modpack Creator](https://github.com/SKCraft/Launcher/releases)  
to open the `workspace` directory that was just created  
from there you can start a test client