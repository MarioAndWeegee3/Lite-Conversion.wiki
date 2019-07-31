NOTE: THIS SYSTEM DOES NOT WORK FOR VERSIONS OLDER THAN 1.5.0 OR FOR THE FORGE VERSION

You can make your own recipes using data packs. I made some handy tools you can use to make conversion recipes very quickly.

### The Script

Create a `.js` script in the data pack's `data/<namespace>/tweakers` folder. At the top of the script, add `var Conversion = Java.type("marioandweegee3.liteconversion.tweaker.ConversionTweaker")`. This will give you access to `addRecipe`, `addMultiRecipe`, and `addCycle`.

### addRecipe

Use `Conversion.INSTANCE.addRecipe()` to add a Standard Conversion recipe. It takes the following arguments:
* `String input` - the Item/tag you want to be the input; in `namespace:item_name` or `#namespace:tag_name` form
* `String output` - the Item you want to be the output; in `namespace:item_name` form
* `int inCount` - the number of items in the input. For example, putting 2 in for this would make your recipe require 2 of the input item. **This number cannot be higher than 8.**
* `int outCount` - the number of items in the output. For example, putting 2 in for this would make your recipe craft 2 of the output item. **This number cannot be higher than 8, unless your recipe is not reversible.**
* `boolean reversible` - determines whether or not the recipe can be reversed.

You only need to pass `input` and `output` when adding a recipe.

### addCycle

Use `Conversion.INSTANCE.addCycle()` to add a Conversion Cycle recipe. It takes the following arguments:
* `int numItems` - the number of items in the cycle. **This number cannot be less than 1, and should match the number of items in the cycle**
* `String[] inputs` - the items in the cycle. The recipes will loop through all the items in this list, and then back to the start. **The number of items in this list should match `numItems`**

### addMultiRecipe

Use `Conversion.INSTANCE.addMultiRecipe()` to add a Conversion Recipe with multiple items in the input. It takes the following arguments:
* `Map<String, Integer> inputs` - the items to be used as the inputs, and the number of that item to be added to the recipe. **The total of all the numbers you pass to this function must be 8 or less**
* You can also pass the inputs as a `String[]`; this will make every item have a count of 1.
* `String output` - the item to be output
* `int outCount` - the number of the output to be given

You only need to pass the inputs and the output.