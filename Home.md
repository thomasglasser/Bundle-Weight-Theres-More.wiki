### For Players and Map Makers
When using the `/give` command or functions to add an item to the inventory, set the `bundleweight:bundle_weight` component to a decimal less than 1 or a fraction with a `numerator` and `denominator` field. Voila! That item will now occupy that much of a bundle's capacity when inside.

### For Mod Developers
Upon registration, add the `bundleweight:bundle_weight` component to your item's default components. Voila! Your item will now occupy that much of a bundle's capacity when inside.

It is recommended to `include` this API to avoid an additional download by players. This can be done with the `include` keyword on Fabric/Quilt and the [Jar-In-Jar](https://docs.neoforged.net/neogradle/docs/dependencies/jarinjar/) system on NeoForge.

In your repositories block, paste:
> For versions 3.1.1 and above
```groovy
    exclusiveContent {
        forRepository {
            maven {
                name = "TommyLib and Bundle Weight, There's More!"
                url = 'https://maven.thomasglasser.dev/releasess/'
            }
        }
        filter {
            includeGroupAndSubgroups("dev.thomasglasser.tommylib")
            includeGroupAndSubgroups("dev.thomasglasser.bundleweight")
        }
    }
```
> For other versions
```groovy
    exclusiveContent {
        forRepository {
            maven {
                name = "Bundle Weight, There's More!"
                url = 'https://dl.cloudsmith.io/public/thomasglasser/bundleweight/maven/'
            }
        }
        filter { includeGroupAndSubgroups "dev.thomasglasser.bundleweight" }
    }
    exclusiveContent {
        forRepository {
            maven {
                name = 'TommyLib'
                url = 'https://dl.cloudsmith.io/public/thomasglasser/tommylib/maven/'
            }
        }
        filter { includeGroupAndSubgroups "dev.thomasglasser.tommylib" }
    }
```

Then put one of these lines in your `dependencies` block:
#### NeoForge
```groovy
implementation "dev.thomasglasser.bundleweight:bundleweight-neoforge-${minecraft_version}:${bundleweight_version}"
```
#### Fabric/Quilt
```groovy
modImplementation "dev.thomasglasser.bundleweight:bundleweight-fabric-${minecraft_version}:${bundleweight_version}"
```
#### Common
```groovy
implementation "dev.thomasglasser.bundleweight:bundleweight-common-${minecraft_version}:${bundleweight_version}"
```