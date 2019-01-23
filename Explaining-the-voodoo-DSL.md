How Mod Entries work

Any modpack MUST have one root Entry which is initialized with a call to

```kotlin
root(SomeProvider) {
  // some configuration
}
```

### Structure

Any Entry has these vital properties

property | description 
---|---
provider | handles resolving and Downloading files for this Entry (eg. from curseforge)
child entries | Entries that inherit this entries properties unless overwritten

and many more properties that can be set depending on which Provider is used

### Common properties

these are the common properties that can be set on any entry *type*

// TODO: add info about EntryOnly or Group and entry properties

property          | type        | GroupBuilder | EntryBuilder | description
------------------|-------------|--------------|--------------|------------
`name`            | String      | ✔            |              | userfacing Mod name
`websiteUrl`      | String      | ✔            |              | link to the mods website
`fileNameRegex`   | String      | ✔            |              | regex literal for filtering files
`folder`          | String      | ✔            | ✔            | relative location of the install location
`comment`         | String      | ✔            | ✔            | currently unused
`description`     | String      | ✔            | ✔            | Short (preferably single line) description for users
`side`            | Side        | ✔            | ✔            | where to install the mod, can be `CLIENT`, `SERVER` or `BOTH`
`version`         | String      | ✔            | ✔            | Mod Version
`filename`        | String      | ✔            | ✔            | filename that the mod is going to be saved as
`validMcVersions` | Set<String> | ✔            | ✔            | set of Minecraft Versions that are used to filter for mod files

Most of these properties are automatically populated by Providers, 
but can be overriden if so desired

### Child Entries

child entries can be added with a call to

```kotlin
list {
    +Mod.foamfix
}
```

#### Replacing Provider

or when you want to add child entries with a different provider

```kotlin
withProvider(LocalProvider).list {
    +"something.jar"
}
```

new Entries are generally added with the `operator unaryPlus` unless otherwise Specified
it can be written as `+something` or `something.unaryPlus()`

### Configuring Entries

To override properties of entries `configure` can be called like tis

```kotlin
+("modid") configure {
    description = "Short description"
}
```

properties configured in this fashion fall under the `EntryBuilder` section in the table of properties

### Configuring Child Entries

As mentioned before child entries inherit their parents properties until overwritten

as such properties cna be set for many entries while inheriting the provider
```kotlin
group {
    side = Side.CLIENT
}.list {
    +(Mod.toastControl)
    +(Mod.wawlaWhatAreWeLookingAt)
    +(Mod.wailaHarvestability)
    +(Mod.jeiIntegration)
}
```

or while changing provider

```kotlin
withProvider(JenkinsProvider) {
    jenkinsUrl = "https://ci.elytradev.com"
}.list {
    +"fruitPhone" job "elytra/FruitPhone/1.12.2"
}
```

properties that cna be applied to multiple entries in this fashion fall under the `GroupBuilder` section in the table of properties

also showcased here.. inline functions for setting single properties, not all porperties may have associated inline functions yet

// TODO: explain feature