## Using the Python Script

You can use the [script](https://github.com/MarioAndWeegee3/Lite-Conversion/blob/no_tweaking/json%20recipe%20builder/_builder.py) that I created to make new JSON recipes much faster than doing it by hand.

The script will ask for namespaced ids for the items. For items this is something like `minecraft:iron_ingot`. For tags, you will need to insert a `#`, like this: `minecraft:#logs`. This is true for all of the different types. For vanilla Minecraft items, you don't need to include the namespace.

If you don't want to add any recipes of a particular type, just input `skip` as the input item and it will skip that recipe type.

## Using the Vanilla Recipe System

You can also just make a JSON recipe like any other. It is recommended that you make simple conversion recipes using the script, but if you need something a little more complex, use a custom recipe. 

## Guidelines

However you make your recipes, be sure to follow the following guidelines:
* Try to stick to the ProjectE/Equivalent Exchange EMC values. This is just a suggestion, for balance reasons.
* Try to make your recipes not conflict with each other and the default recipes. For example, if your recipe has a `minecraft:diamond` as the output, make the recipe not reversible.