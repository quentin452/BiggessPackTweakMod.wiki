# **1.7.10 FORGE**

`enableMixinItemMysticWandTeleport`

Disabling Teleporter wand from Farlanders because made infinite teleportation (https://github.com/quentin452/privates-minecraft-modpack/issues/917)

# **1.16.5 FORGE**

'MixinUtl'

Replaces the GLFW call with System.nanoTime() on the server, to avoid the cost of JNI calls caused by getAsLong().

'MixinDEUF'

Avoid spam logs of "Changing UUID of entity ..." caused by DEUF mod

'MixinGlobalTrigger'

Increase onWorldTick performances of GlobalTrigger from Infinite Abyss

`MixinMutantBlazeEntity`

Avoid spam logs of "0" caused by mutant more mod
