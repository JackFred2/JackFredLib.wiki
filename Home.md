# JackFredLib

A small modular library I use for my mods, though you're free to use yourself.

## All

Contains all modules. Before 0.8.0, also includes [Mixin Extras](https://github.com/LlamaLad7/MixinExtras).

If a module requires mixin extras, you should either bundle it yourself or add a `depends` clause in your `fabric.mod.json` for `"fabricloader": >= 0.15.0`.

## Config

A small JiJ-able config library I use for server-sided mods, such as [Lenient Death](https://github.com/JackFred2/LenientDeath) and [Eye Spy](https://github.com/JackFred2/EyeSpy).

## Base

Common classes and utilities for other mods. Contains a memoizer, ephemeral value holder for mixins and a success/failiure/pass state holder for Fabric events. Used by most other modules, and for Where Is It and Chest Tracker's APIs, and Lenient Death internally.

## Colour

Utilities and builders for working with colours and gradients, as well as a predefined set of both. Used for [Where Is It's highlight colours](https://github.com/JackFred2/WhereIsIt/blob/68b39fe7e3ce801e5743db1084b79de79af64bf6/src/client/java/red/jackf/whereisit/client/render/CurrentGradientHolder.java#L31).

## GPS

Module designed for client mods to figure out where they are when connected to a server. Used for Chest Tracker to generate a [unique id per connection](https://github.com/JackFred2/ChestTracker/blob/1.20.2/src/client/java/red/jackf/chesttracker/ChestTracker.java#L78-L86), as well as [more precise location finding in Hypixel](https://github.com/JackFred2/ChestTracker/blob/1.20.2/src/client/java/red/jackf/chesttracker/compat/servers/hypixel/HypixelProvider.java#L71).

## Lying

Packet manipulation for sending fake data to the client - currently, this includes fake entities and outlines. Used for:
  - [Where Is It's server-side rendering](https://github.com/JackFred2/WhereIsIt/blob/68b39fe7e3ce801e5743db1084b79de79af64bf6/src/main/java/red/jackf/whereisit/serverside/ServerSideRenderer.java) for vanilla clients.
  - [Lenient Death's Item Glows](https://github.com/JackFred2/LenientDeath/blob/1.20.2/src/main/java/red/jackf/lenientdeath/ItemGlow.java)
  - Eye Spy's [rangefinder](https://github.com/JackFred2/EyeSpy/blob/1.20.2/src/main/java/red/jackf/eyespy/rangefinding/RangefindLie.java) and [pings](https://github.com/JackFred2/EyeSpy/blob/1.20.2/src/main/java/red/jackf/eyespy/ping/lies/LieManager.java).

Requires **Base**, **Colour**, and [MixinExtras](https://github.com/LlamaLad7/MixinExtras).

## Extra Command Source Data

Allows attaching additional data to command source stacks (the 'metadata' for the command, such as position, rotation, dimension, calling entity, etc). This also allows for repeatable arguments, which is used in [Where Is It's command](https://github.com/JackFred2/WhereIsIt/blob/68b39fe7e3ce801e5743db1084b79de79af64bf6/src/main/java/red/jackf/whereisit/command/WhereIsCommand.java).

Requires [MixinExtras](https://github.com/LlamaLad7/MixinExtras)

## Toasts

Helper utilities for creating 'toasts' at the top right of the screen on the client. Used in [Where Is It](https://github.com/JackFred2/WhereIsIt/blob/68b39fe7e3ce801e5743db1084b79de79af64bf6/src/client/java/red/jackf/whereisit/client/WhereIsItClient.java#L117) to tell the player if the mod isn't on the server.

Requires **Base**.

# Built Setup (Gradle)

JackFredLib requires Fabric API, and is designed to be bundled with your mod, either as a complete package or as part of your modules.

In your `repositories` block:

```kotlin
// Kotlin (build.gradle.kts)
maven {
    name = "JackFredMaven"
    url = uri("https://maven.jackf.red/releases/")
    content {
        includeGroupAndSubgroups("red.jackf")
    }
}
```

```groovy
// Groovy (build.gradle)
maven {
    name "JackFredMaven"
    url "https://maven.jackf.red/releases/"
    content {
        includeGroupAndSubgroups "red.jackf"
    }
}
```

In your `dependencies`:

```kotlin
// Kotlin (build.gradle.kts)
// replace 'modImplementation' with 'modApi' if you are exposing any parts as part of /your own/ API.

// using the whole library. bundles mixin extras automagically
include(modImplementation("red.jackf.jackfredlib:jackfredlib:${properties["jackfredlib_version"]}")!!)

// using certain modules. doesn't bundle mixin extras
// make sure to grab other modules and/or mixin extras if needed.
include(modImplementation("red.jackf.jackfredlib:jackfredlib-base:${properties["jackfredlib_base_version"]}")!!)
include(modImplementation("red.jackf.jackfredlib:jackfredlib-colour:${properties["jackfredlib_colour_version"]}")!!)
include(modImplementation("red.jackf.jackfredlib:jackfredlib-toasts:${properties["jackfredlib_toasts_version"]}")!!)
```

```groovy
// Groovy (build.gradle)
// replace 'modImplementation' with 'modApi' if you are exposing any parts as part of /your own/ API.

// using the whole library. bundles mixin extras automagically
include(modImplementation("red.jackf.jackfredlib:jackfredlib:${rootProject.jackfredlib_version}"))

// using certain modules. doesn't bundle mixin extras
// make sure to grab other modules and/or mixin extras if needed.
include(modImplementation("red.jackf.jackfredlib:jackfredlib-base:${rootProject.jackfredlib_base_version}"))
include(modImplementation("red.jackf.jackfredlib:jackfredlib-colour:${rootProject.jackfredlib_colour_version}"))
include(modImplementation("red.jackf.jackfredlib:jackfredlib-toasts:${rootProject.jackfredlib_toasts_version}"))
```

# Usage

All modules have sources which should be attached when downloading; alternatively [view the JavaDoc](https://maven.jackf.red/javadoc/releases/red/jackf/jackfredlib/jackfredlib/latest).

Per-module wiki pages will be made eventually™, or upon someone requesting it.