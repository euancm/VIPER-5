

## Setting up the project

Requires Blender 5.2.2 or newer, [STALKER 2 Arsenal v1.3](https://github.com/euancm/Arsenal) , and ZoneKit.

  

Open the supplied Blender project.

In STALKER 2 → Set Up, select the folder you've downloaded the project to.
In Zonekit, create a new empty mod called "ViperMod"

Click Create ZoneKit Setup Script, then run the generated script in ZoneKit’s Python console. It creates the mod-owned donor assets and exports the reference files into ZoneKit Export.

Back in blender, you should be able to click "Export All", then run the newly generated import script from Blender Export in ZoneKit. The mod is then ready for packaging and in-game testing.

The viper mod includes custom pieces and an inspect animation, which means it also requires PP weapon framework. Because of this, there is an extra generate release step after packaging - it will tell you what to do when the import is finished.
