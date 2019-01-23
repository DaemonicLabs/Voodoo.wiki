There is many top level properties of a modpack you can modify

the most notable ones are:

variable | type | function | example
---------|------|----------|---------
`mcVersion` | String | Minecraft Version | `mcVersion = "1.12.2"`
`version` | String | Modpack Version | `verison = "1.0"`
`title` | String? | userfacing modpack name | `title = "My New Pack"`
`authors` | List<String> | names of all contributors | `authors = listof("me", "friends")`
`forge` | Int | forge version | `forge = Forge.recommended`

there is also `localDir`, it should be explained along with `LocalProvider`
and `userFiles` which should be explained along with the sklauncher export

// TODO: add localDir, userFiles
