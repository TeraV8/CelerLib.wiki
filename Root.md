# Welcome to the CelerLib wiki!

CelerLib is a lightweight optimization mod designed to accelerate simple tasks.

* This is nothing like OptiFine.
* This does not modify any feature or function from vanilla Minecraft or third-party mods.
* Thus, it does not depend on the Minecraft version.

## Function and configuration

Most of CelerLib functions are optimized by replacing repetitive calculations with a temporary result memory. This can be adjusted in the configuration depending on the function and the optimization; a general rule of thumb for tweaking is as follows:

* Disabling a setting will result in less memory usage, and greater processing. Use this if you need more memory or can support the extra load.
* Setting an optimization feature to "smart recall" (where applicable) will result in the _best_ series processing rates, at the expense of additional concurrent processing. Use this if you are experiencing TPS or graphical lag.
* Setting an optimization feature to the default setting will consume more memory, but reduce series and concurrent processing. Note the effects may not be as noticable, depending on the internal usage.

If you are creating a modpack and decide to use CelerLib, it is recommended you leave all settings default, unless you use an unusually large number of mods, then you should disable some of the more memory-intensive settings.

Whether you are creating a dependent mod, an inclusive modpack, or just changing your config, it can benefit you to read the developer content as well. Reading further can help you understand how CelerLib functions to appropriately optimize your game.

## Versioning

The versioning number for the project has three components:

* The major version number - When this changes, re-read the dev wiki to rewrite your dependency.
* The minor version number - When this changes, check for removed functions and patch to compensate.
* The tweak version number - You can safely ignore this. Something may have been added or modified, but everything will continue to work fine.

If you are not a mod developer, don't worry about this.