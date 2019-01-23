Listing the bultin providers and how to use them

please read [Explainging the voodoo DSL](./Explaining-the-voodoo-DSL) first to understand the samples

In the previous wiki entry the common properties were explained

### Curse Provider

Voodoo generated the file `Mod.kt` which contains all known curse mods so you can refer to them by name

property     | type          | description
-------------|---------------|------------
metaUrl      | String        | url to a instance of CurseProxy
releaseTypes | Set<FileType> | set of filetypes can be `ALPHA`, `BETA` or `RELEASE`
projectID    | ProjectID     | this is usually set automatically
fileID       | FileID        | set this to skip the file resolution process

the CurseProvider does not accept adding entries with Strings, instead use `ID`s generated in `Mod.kt`

<!--
a CurseProvider entry is automatically tranformed into a Direct Provider
so any properties of the direct provider can also be set
-->

### Jenkins Provider

property     | type   | description
-------------|--------|------------
jenkinsUrl   | String | baseurl of the jenkins instance
job          | String | jobname eg. `elytra/InfraRedstone/master`
buildNumber  | Int    | set this to pin the build

jenkins will try to use the lastSucessFull build and filters the files of the build with the `filenameRegex` property

<!--
a Jenkins Provider entry is automatically tranformed into a Direct Provider
so any properties of the direct provider can also be set
-->

in some packing solutions like `curse` jenkins entries will be packages along with the zip  
because direct downloads of non curse mods is not possible

### Direct provider

Direct provider may also be called Direct Download or URL Provider 

property     | type    | description
-------------|---------|------------
url          | String  | direct downloadlink (ideally no changing redirects)
useUrlTxt    | Boolean | disabling this will cause the file to be redistributed instead of downloading from the original source (default: `true`)

in some packing solutions like `curse` direct download entries will be packages along with the zip  
because direct downloads of non curse mods is not possible

### Local Provider

the Local provider can only distribute files from the `lccalDir` which is set on pack level

property | type    | description
---------|---------|------------
fileSrc  | String  | relative path to file in `localDir`

### UpdateJson Provider

a provider that tries to make use of the forge updatechecker format

even though its by itself insufficient for getting a url fo updating, given the newest or recommended version 
it can be inserted int oa template url

there is only few mods that support this AND have direct downloads suited for a template

property | type          | description
---------|---------------|------------
json     | String        | url to the json
channel  | UpdateChannel | update channel can be `RECOMMENDED` or `LATEST`
template | String        | URL template replacing `{version}` with the string specified in the UpdateJson
