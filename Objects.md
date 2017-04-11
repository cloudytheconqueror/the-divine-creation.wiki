Below are the objects that could be included on the implementation of the game. I don't know how to make objects in JavaScript yet; I'll find it out later.

## Unit

`Unit (name, powerMultiplier, powerExpBase, prevUnit, isPoint, parentSpace)`

* If `prevUnit` is null, then the first generator costs 10 units. Otherwise it costs 1000000 `prevUnit`s.
* The generators after the first unlock when the previous one is bought and costs 10^n units, where n is 1 on the first generator, 2 on the second generator, etc.
* Each generator creates 0.1*`powerMultiplier`*`powerExpBase`^(n-1) units every second.
* If `isPoint` is true, the 11th or later generators of this unit also create `powerMultiplier`*10^(n-17) thoughts of `parentSpace` every second.

### Examples

The values in square brackets indicate an object, and should be changed when the examples are actually used in the code.

* `Unit ("Unit", 1, 11, null, false, [Nothingness])`
* `Unit ("Kilounit", 1, 12, [Unit], false, [Nothingness])`
* `Unit ("Megaunit", 1, 13, [Megaunit], false, [Nothingness])`
* ...
* `Unit ("Yottaunit", 1, 19, [Zettaunit], false, [Nothingness])`
* `Unit ("Point", 1, 20, [Yottaunit], true, [Nothingness])`
* `Unit ("Abstract Unit", 1.5, 11, null, false, [Abstract])`
* `Unit ("Abstract Kilounit", 1.5, 12, [Abstract Unit], false, [Abstract])`
* ...
* `Unit ("Idea", 1.5, 20, [Abstract Yottaunit], true, [Abstract])`
* `Unit ("Dot", 2.25, 11, null, false, [Point Space])`
* `Unit ("Dot Point", 2.25, 20, [Yottadot], true, [Point Space])`
* `Unit ("Line", 3.375, 11, null, false, [Linear Space])`
* `Unit ("Line Segment", 3.375, 20, [Yottaline], true, [Linear Space])`
* `Unit ("Plane", 5.0625, 11, null, false, [Planar Space])`
* `Unit ("Square", 5.0625, 20, [Yottaplane], true, [Planar Space])`
* `Unit ("Brane", 7.59375, 11, null, false, [Cubic Space])`
* `Unit ("Cube", 7.59375, 20, [Yottabrane], true, [Cubic Space])`

## Space

`Space (name, powerMultiplier, unitNameBeforePrefix, unitNameAfterPrefix, pointName, thoughtName, prevSpace)`

* Each space contains 10 types of units. The name of the first unit is `unitNameBeforePrefix + unitNameAfterPrefix`, the names of units from the second to the nineth are `unitNameBeforePrefix + "Kilo" + unitNameAfterPrefix` to `unitNameBeforePrefix + "Yotta" + unitNameAfterPrefix`, and the name of the tenth unit is `pointName`. The first letter of the names should be capitalized.
* The `powerMultiplier` of the units are equal to the `powerMultiplier` of the space.
* The `powerExpBase` of the first unit is 11, the second is 12, all the way to 20.
* The `prevUnit` of the first unit is null; others' `prevUnit`s are set to the unit right before that one.
* The `isPoint` of the last unit is true; all the others' `isPoint` are false.
* The `parentSpace` of the units are set to this space.
* A button is added to the top of the space, that when clicked does the following: If `prevSpace` is null, then it increases the amount of the first unit of this space by 1. Otherwise, it converts the thought of `prevSpace` into the first unit of this space, at a ratio of 1e12 to 1.

### Examples

The values in square brackets indicate an object, and should be changed when the examples are actually used in the code.

* `Space ("Nothingness", 1, "", "unit", "Point", "Thought", null)`
* `Space ("Abstract", 1.5, "Abstract ", "unit", "Idea", "Concept", [Nothingness])`
* `Space ("Point Space", 2.25, "", "dot", "Dot Point", "Point Particle", [Abstract])`
* `Space ("Linear Space", 3.375, "", "line", "Line Segment", "Line Particle", [Point Space])`
* `Space ("Planar Space", 5.0625, "", "plane", "Square", "Plane Particle", [Linear Space])`
* `Space ("Cubic Space", 7.59375, "", "brane", "Cube", "Space Particle", [Planar Space])`
* `Space ("Tesseractic Space", 11.390625, "4-", "brane", "4-Cube", "4-Space Particle", [Cubic Space])`
