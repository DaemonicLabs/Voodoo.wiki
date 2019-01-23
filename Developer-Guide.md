How to develop Voodoo
or
How to make local changes

first the usual

optionally fork the project, clone it, read the source, maybe understand it  
feel free to ask a developer for help

```bash
git clone https://github.com/DaemonicLabs/Voodoo.git
```

the recommended IDE is IntelliJ Idea

when opening the project in idea wou want to import the gradle plugin  
and then clock on `File` > `New` > `Module From existing Sources` and select `samples/build.gradle.kts`

make your changes to the project and then run `./gradlew publishToMavenLocal`


To use voodoo from mavenlocal

1. add `mavenLocal()` to repositories and pluginManagement repositories
2. use `$version-dev` for all versions (plugin and dependencies)