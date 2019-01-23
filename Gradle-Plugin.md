what does the gradle plugin actually do ?

it does a few things

1. it applies the correct kotlin plugin
2. it adds some folders `packs`, `tome` to the sourceSets
3. loops though all `.voodoo.kts` files in `packs` and registers tasks
4. registers shorthand tasks for for every pack
5. passes the configured folders to the voodoo main function as java properties

so nothing too complicated, it is not strictly necessayr and i try my best to always provide sane fallback values
so voodoo can also be used with **just** the `bootstrap-voodoo.jar`
