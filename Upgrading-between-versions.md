As this mod is in active development, it's not always the case that ships launched with parts from previous versions will be upward compatible.

This is how to edit your old ships and save files. The files to edit are all in the Saves subdirectory of your KSP install (one level up from GameData). They're in a text format which is reasonably well documented elsewhere. You need to open up the files in a text editor.

Save games include any missions post-launch. All the currently flying ships are stored in `persistent.sfs` and `quicksave.sfs`, under the subdir of `Saves` named for your save game. You can usually get away with just editing the first one as the other one is just the quick save.

Ships are stored in `Saves/<name>/Ships/*.craft` and under the `Saves/<name>/Subassemblies` for sub-assemblies.

## FAQ
* /But couldn't this be done automatically?/  Yes it probably could, if someone wants to contribute the code, go for it!
* /What happens if I don't do this?/ KSP will mess up your ships in flight. You can of course build new ships.

# 0.9.1 -> 0.9.2

There was an error in the xenon tanks, if you have any of these in flight you'll need to insert the bezier cone module for it to work properly.

Look for:

````
PART
{
	part = proceduralTankXenon_<some number here>
````

You need to put the module into the right position too, not just anywhere. Scan down the config file until you find:

````
	MODULE
	{
		name = TankContentSwitcher
````

And then insert immediately _before_ it:

````
	MODULE
	{
		name = ProceduralShapeBezierCone
		isEnabled = True
	}
````

Even thought there's no parameters there, it will do the job. If you load up a craft with this in in the VAB then the tank will be some weird size, just edit it until its right.

# Pre 0.9

I did have a play around with automatic module adding, but this was a bit of a failed experiment.

Basically you need to search for sections of config file like this:

````
MODULE
{
    name = PartMessageManager
}
````

And remove them completely.