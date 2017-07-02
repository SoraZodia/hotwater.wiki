As of v3.0.2, users can now add items or blocks that will get boiled by hot water.

### Getting Started
To get started, find/create an folder named "hot_water" - this is where you would store your recipes. In there you can choose to create one/multiple text files that contains all of your custom recipes.

### Formatting
A sample file can be found [[here|Sample-Recipe]].   
Each recipes needs to be in a separate line, and each variable is separated by a comma.   
Format is as follow:      
**`[unlocalized name (input)],[unlocalized name (output)],<respect metadata (true/false, defaults to true if left empty and only applies to the input)>`**   
The brackets ([]) means that that value is required, while the angle brackets (<>) means that that value is optional.

Example:   
`minecraft:dirt,minecraft:diamond,true` will work and only Dirt will be converted to a Diamond when boiled.   
`minecraft:dirt,minecraft:diamond` will also work and will have the same effect as above.   
`minecraft:dirt,minecraft:diamond,false` will work and allow for all types of Dirt (Grass, Podzol, etc.) to be  be converted to a Diamond when boiled.   

Metadata is also supported, the item in question just needs to have an hashtag followed by the metadata value

Example:
`minecraft:dirt#2,minecraft:diamond,true` or `minecraft:dirt#2,minecraft:diamond` will cause only Podzol to be boiled into a Diamond   
`minecraft:diamond,minecraft:dirt#2`, `minecraft:diamond,minecraft:dirt#2,true`, or `minecraft:diamond,minecraft:dirt#2,false` will cause Diamond to be boiled into Dirt.

Commenting is also possible, simply starting any line with "//" will cause the parser to skip that line. 







