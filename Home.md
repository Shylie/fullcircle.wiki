# A basic intro to Fullcircle
A spell is an instance of a VM executing bytecode compiled from terracotta blocks in-world representing a stack-based language. Each spell begins with a ![][lime] and proceeds to read blocks in a line based on the direction the caster was facing when casting the spell. Instructions are then read down the line and processed with the following meanings (`Operation (Blocks) - Description of stack modification ║ Stack before 🠪 Stack after`):

***

## NEGATE (![][green]![][green]) - Negates the top value on the stack
…, NumberValue 🠪 …, NumberValue

## ADD (![][green]![][brown]) - Adds the top two values on the stack
…, NumberValue (2) 🠪 …, NumberValue

## SUBTRACT (![][green]![][blue]) - Subtracts the top value from the value below it on the stack
…, NumberValue (2) 🠪 …, NumberValue

## MULTIPLY (![][green]![][purple]) - Multiplies the top two values on the stack
…, NumberValue (2) 🠪 …, NumberValue

## DIVIDE (![][green]![][cyan]) - Divides the second-top-most value on the stack by the top value on the stack
…, NumberValue (2) 🠪 …, NumberValue

## DUPLICATE (![][green]![][light-gray]) - Duplicates the top value on the stack
…, Value 🠪 …, Value (2)

***

## VECTOR NEGATE (![][brown]![][green]) - Negates the top three values on the stack
…, NumberValue (3) 🠪 …, NumberValue (3)

## VECTOR ADD (![][brown]![][brown]) - Adds the top six numbers on the stack in pairs (as if they were two 3D vectors)
…, NumberValue (6) 🠪 …, NumberValue (3)

## VECTOR SUBTRACT (![][brown]![][blue]) - Subtracts the top six numbers on the stack in pairs (as if they were two 3D vectors)
…, NumberValue (6) 🠪 …, NumberValue (3)

## VECTOR MULTIPLY (![][brown]![][purple]) - Multiplies the top six numbers on the stack in pairs (as if they were two 3D vectors)
…, NumberValue (6) 🠪 …, NumberValue (3)

## VECTOR DIVIDE (![][brown]![][cyan]) - Divides the top six numbers on the stack in pairs (as if they were two 3D vectors)
…, NumberValue (6) 🠪 …, NumberValue (3)

## VECTOR DUPLICATE (![][brown]![][light-gray]) - Duplicates the top three values on the stack, preserving order (as if it was a 3D vector)
…, NumberValue (3) 🠪 …, NumberValue (6)

***

## RAYCAST BLOCK POSITION (![][blue]![][green]) - Performs a raycast given the position (second vector from top) and look (top vector) and pushes the found block position (if succeeded) to the stack, followed by a 0 for success and 1 for failure.
…, NumberValue (6) 🠪 …, NumberValue (4)

## RAYCAST BLOCK SIDE (![][blue]![][brown]) - Performs a raycast given the position (second vector from top) and look (top vector) and pushes a vector representing the side of the block looked at (if succeeded) to the stack, followed by a 0 for success and 1 for failure.
…, NumberValue (6) 🠪 …, NumberValue (4)

***

## ENTITY POSITION (![][purple]![][green]) - Pushes the position of the entity on the top of the stack to the stack
…, EntityValue 🠪 …, NumberValue (3)

## ENTITY EYE POSITION (![][purple]![][brown]) - Pushes the eye position of the entity on the top of the stack to the stack
…, EntityValue 🠪 …, NumberValue (3)

## ENTITY LOOK (![][purple]![][blue]) - Pushes the look vector of the entity on the top of the stack to the stack
…, EntityValue 🠪 …, NumberValue (3)

## ENTITY LOOKED AT (![][purple]![][purple]) - Pushes the entity looked at by the entity on the top of the stack to the stack
…, EntityValue 🠪 …, EntityValue

***

## CASTER (![][cyan]![][green]) - Pushes the entity that casted the spell to the top of the stack
… 🠪 …, EntityValue

***

## PAUSE (![][light-gray]![][green]) - Pauses execution of the spell
…, NumberValue 🠪 …

## ADD MOTION (![][light-gray]![][brown]) - Adds motion to the entity specified
…, EntityValue, NumberValue (3) 🠪 …

## SPAWN ENTITY (![][light-gray]![][blue]) - Summons the entity via registry name (eg, `minecraft:cow`) at the specified position
…, StringValue (2), NumberValue (3) 🠪 …, EntityValue

## CREATE EXPLOSION (![][light-gray]![][purple]) - Creates an explosion that does not destroy blocks with size specified on the top of the stack and position beneath that
…, NumberValue (4) 🠪 …

## MOVE BLOCK (![][light-gray]![][cyan]) - Moves the block at the second vector on the stack by the delta vector on the top of the stack
…, NumberValue (6) 🠪 …

## MODIFY ENTITY NBT (![][light-gray]![][light-gray]) - Sets the entity's NBT data
…, EntityValue, NBTValue 🠪 …

***

### Valid NBT types
Formatted as `type (fullcircle type)` are any of the following:
* byte (NumberValue)
* short (NumberValue)
* int (NumberValue)
* long (NumberValue)
* float (NumberValue)
* double (NumberValue)
* string (StringValue)
* nbt (NBTValue)

## NEW NBT (![][gray]![][green]) - Pushes a blank NBTValue to the stack
… 🠪 …, NBTValue

## NBT GET (![][gray]![][brown]) - Gets a value from a NBT tag and pushes it to the stack. Uses `.` to indicate nested NBT, such as `Item.Count` for `{Item:{Count:1b}}`
…, NBTValue, StringValue 🠪 …, Value

## NBT SET (![][gray]![][blue]) - Sets a value on a NBT tag of the given type, keeping the NBT tag on the stack. Uses `.` to indicate nested NBT, such as `Item.Count` for `{Item:{Count:1b}}`
…, NBTValue, StringValue (value location), StringValue ([value type](#Valid-NBT-types)), Value 🠪 …, NBTValue

***

### ![][unknown] can be any of
0. ![][green]
1. ![][brown]
2. ![][blue]
3. ![][purple]
4. ![][cyan]
5. ![][light-gray]
6. ![][gray]
7. ![][yellow]
8. ![][light-blue]
9. ![][orange]

## CONSTANT (![][orange]![][green]![][unknown]![][unknown]) - Pushes a number constant to the stack
… 🠪 …, NumberValue

## CONSTANT LONG (![][orange]![][brown]![][unknown]![][unknown]![][unknown]![][unknown]) - Pushes a number constant to the stack (has more digits than CONSTANT)
… 🠪 …, NumberValue

## CONSTANT DOUBLE (![][orange]![][blue]![][unknown]![][unknown]![][unknown]![][unknown]![][unknown]![][unknown]) - Pushes a floating-pointe number to the stack with the last two numbers after the decimal place
… 🠪 …, NumberValue

## STRING (![][red]) - Pushes a string to the stack - right click with a named piece of paper to change the string
… 🠪 …, StringValue

***

## RETURN (![][lime]) - Ends program execution

***

### ![][unknown] can be any of
0. ![][green]
1. ![][brown]
2. ![][blue]
3. ![][purple]
4. ![][cyan]
5. ![][light-gray]
6. ![][gray]
7. ![][yellow]
8. ![][light-blue]
9. ![][orange]

## LOAD (![][white]![][unknown]![][unknown]) - Loads the value at register ![][unknown]![][unknown] and pushes it to the stack
… 🠪 …, Value

## VECTOR LOAD (![][white]![][white]![][unknown]![][unknown]) - Loads the 3 values at vector register ![][unknown]![][unknown] and pushes them to the stack
… 🠪 …, Value (3)

## STORE (![][black]![][unknown]![][unknown]) - Stores the value on the top of the stack into register ![][unknown]![][unknown] and pops it from the stack
…, Value 🠪 …

## VECTOR STORE (![][black]![][black]![][unknown]![][unknown]) - Stores the top three values of the stack into vector register ![][unknown]![][unknown] and pops them from the stack
…, Value (3) 🠪 …

***

## REDIRECTION (![][magenta]) - Redirects execution in the direction of the arrow on the top of the block's texture.
… 🠪 …

## IF (![][pink]) - Pops the top value on the stack and turns execution to the left if negative, continues straight if zero, and turns execution to the right if positive.
…, NumberValue 🠪 …

***
# KEY
### ![][white]: White glazed terracotta
### ![][orange]: Orange glazed terracotta
### ![][magenta]: Magenta glazed terracotta
### ![][light-blue]: Light blue glazed terracotta
### ![][yellow]: Yellow glazed terracotta
### ![][lime]: Lime glazed terracotta
### ![][pink]: Pinkglazed terracotta
### ![][gray]: Gray glazed terracotta
### ![][light-gray]: Light gray glazed terracotta
### ![][cyan]: Cyan glazed terracotta
### ![][purple]: Purple glazed terracotta
### ![][blue]: Blue glazed terracotta
### ![][brown]: Brown glazed terracotta
### ![][green]: Green glazed terracotta
### ![][red]: Red glazed terracotta
### ![][black]: Black glazed terracotta
### ![][unknown]: any of the following:
0. ![][green]
1. ![][brown]
2. ![][blue]
3. ![][purple]
4. ![][cyan]
5. ![][light-gray]
6. ![][gray]
7. ![][yellow]
8. ![][light-blue]
9. ![][orange]

[white]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/6/6b/White_Glazed_Terracotta_JE2_BE2.png/revision/latest/scale-to-width-down/25
[orange]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/3/3f/Orange_Glazed_Terracotta_JE2_BE2.png/revision/latest/scale-to-width-down/25
[magenta]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/f/f1/Magenta_Glazed_Terracotta_JE2_BE2.png/revision/latest/scale-to-width-down/25
[light-blue]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/2/22/Light_Blue_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[yellow]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/f/f1/Yellow_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[lime]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/6/66/Lime_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[pink]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/9/94/Pink_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[gray]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/d/d1/Gray_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[light-gray]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/a/a5/Light_Gray_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[cyan]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/1/10/Cyan_Glazed_Terracotta_JE2_BE2.png/revision/latest/scale-to-width-down/25
[purple]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/3/3d/Purple_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[blue]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/8/84/Blue_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[brown]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/f/f2/Brown_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[green]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/8/8d/Green_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[red]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/1/13/Red_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[black]: https://static.wikia.nocookie.net/minecraft_gamepedia/images/a/aa/Black_Glazed_Terracotta_JE1_BE1.png/revision/latest/scale-to-width-down/25
[unknown]: https://static.wikia.nocookie.net/minecraft/images/3/3e/MissingTextureBlock.png/revision/latest/scale-to-width-down/25