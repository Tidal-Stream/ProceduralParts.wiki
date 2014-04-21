As this mod is in active development, it's not always the case that ships launched with parts from previous versions will be upward compatible.

This is how to edit your old ships and save files.

Saves are stored in Saves, look for persistent.sfs and quicksave.sfs
Ships are stored in Saves/<name>/Ships/*.craft

# Pre 0.9

I did have a play around with automatic module adding, but this was a bit of a failed experiment.

Basically you need to search for sections of config file like this:

````
MODULE
{
    name = PartMessageManager
}
````

And remove it.
