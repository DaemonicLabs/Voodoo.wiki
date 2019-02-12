Lets set up the framework for using voodoo

## Automated Setup

Setting up a Voodoo project/workspace

### Easy

install `idea` [IntelliJ Idea Download](https://www.jetbrains.com/idea/download)

install `gradle` [Gradle Download](https://gradle.org/install/)

make sure both idea and gradle are on the `PATH` and launching when invoked via commandline

download `bootstrap-voodoo.jar` from [jenkins](https://jenkins.modmuss50.me/job/NikkyAI/job/DaemonicLabs/job/Voodoo/job/master/)

optionally install `idea` https://www.jetbrains.com/idea/download
and `gradle` https://gradle.org/install/
(it will help a lot)

```bash
java -jar bootstrap-voodoo.jar 
```

this might work for a bit (the main jar it downloads is huge)  
eventually it will ask for a project folder, pick a new/empty folder.  
It will create a gradle project there  
It will install the gradle-wrapper if `gradle` is installed  
and it will open the project with `idea` if IntelliJ Idea is installed  

## Manual Setup

[sample project](https://github.com/DeamonicLabs/VoodooSamples)

required gradle version is **5**  
recommended: `${GRADLE_VERSION}`

`build.gradle.kts`
```kotlin
plugins {
    id("voodoo") version "${VOODOO_VERSION}-SNAPSHOT"
}

voodoo {

// for configuration of folders
// these are the defaults

//    rootDir { project.rootDir }
//    generatedSource { rootDir -> rootDir.resolve(".voodoo") }
//    packDirectory { ootDir -> rootDir.resolve("packs") }
//    docDirectory { project.rootDir.resolve("docs") }

// task shorthands
    addTask(name = "build", parameters = listOf("build"))
    addTask(name = "testMMC", parameters = listOf("test mmc"))
    addTask(name = "sk", parameters = listOf("pack sk"))
    addTask(name = "packServer", parameters = listOf("pack server"))
    addTask(name = "buildAndPackAll", parameters = listOf("build", "pack sk", "pack server", "pack mmc"))
}
repositories {
    maven(url = "http://maven.modmuss50.me/") {
        name = "modmuss50"
    }
    maven(url = "https://kotlin.bintray.com/kotlinx") {
        name = "kotlinx"
    }
    mavenCentral()
    jcenter()
}

dependencies {
    implementation(group = "moe.nikky.voodoo", name = "dsl", version = "${VOODOO_VERSION}+")
    implementation(group = "moe.nikky.voodoo", name = "voodoo", version = "${VOODOO_VERSION}+")
}

```

`gradle wrapper --gradle-version ${GRADLE_VERSION} --distribution-type all`

sadly ou still have to add quite a bit to the pluginManagement block,
but i think this is the most compatible solution still

`settings.gradle.kts`
```kotlin
pluginManagement {
    repositories {
        maven(url = "https://kotlin.bintray.com/kotlinx") { name = "kotlinx" }
        maven(url = "http://maven.modmuss50.me/") { name = "modmuss50" }
        maven(url = "https://jitpack.io") { name = "jitpack" }
        gradlePluginPortal()
    }
}
rootProject.name = "YourModpackname"
```

## Modpack File

Creatng a new modpack within the workspace

### Automatic

let the plugin automatically generate a pack skeleton
```bash
./gradlew createpack --id awesomepack --mcVersion 1.12.2 --title "Awesome Pack Demo"
```

### Manual

`packs/awesomepack.voodoo.kts`
```kotlin
mcVersion = "1.12.2"
title = "Awesome Pack Demo"
forge = Forge.mc1_12_2_recommended
authors = listOf("insert-author-name")
root = rootEntry(CurseProvider) {
    TODO("add mods here")
}
```

continue with the [Basics](../basics)