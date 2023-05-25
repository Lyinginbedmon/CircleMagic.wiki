Glyphs are the major component of all calculations in a spell, taking inputs and storing the result in any given outputs. They can also be used as inputs to other components themselves, but only to a depth of 1 (ie. no massive chains of nested glyphs). Colloquially, "glyphs" is also used to describe most other possible output components for circles and core glyphs, such as [functions](https://github.com/Lyinginbedmon/CircleMagic/wiki/Functions).

As a standard, glyphs **NEVER** alter their input values, they always return a new value that must be stored in a sigil to be used later.

# Arithmetic Glyphs
These glyphs deal primarily with mathematical operations.
* **Axiom** - Passes an input value to its outputs, usually so it can be modified without affecting the original, especially when dealing with greater truths and other values that cannot ordinarily be altered.
* **Addition** - Combines all input values
* **Subtraction** - Subtracts all input values from each-other in order
* **Multiplication** - Multiplies all input values together
* **Division** - Divides all input values by each-other in order
* **Modulus** - Returns the remainder after the first input value is divided by the second. For example, the modulus of 3 by 2 is 1 (3 / 2 = 1, 3 - (2 x 1) = 1).
* **Chaos** - Returns a random number between 0 and the number value of its input.

# Comparison Glyphs
These glyphs deal with boolean logic by comparing their inputs to one another
* **Equivalency** - Returns true if all inputs are of equal numerical value
* **Inequality+** - Returns true if each input has greater numerical value than the next in order
* **Inequality-** - Returns true if each input has lower numerical value than the next in order
* **Conjunction** - Returns true if all inputs are true
* **Disjunction** - Returns true if any input is true
* **Denial** - Returns true if all inputs are false
* **Exclusivity** - Returns true if only one input is true

# Vector Glyphs
Vector glyphs create and examine vector values
* **Path Creation** - Combines 3 given numbers into a new vector
* **Projection** - Returns the dot product of two vectors
* **Directed Area** - Returns the cross product of two vectors
* **Unit** - Returns a given vector reduced to its smallest length, usually with values between 1 and -1
* **Distance** - Returns the distance of the vector from 0,0,0

# World Glyphs
World glyphs perform operations in the world to aid more complex calculations.
* Get Entities - Returns a tower containing all player, mob, or item entities within a given range around a given vector position. This is primarily useful for creating area-of-effect spells.
* Ray Trace - Fires a line between two given vectors, returning either the first solid block or entity hit by the line. An example of using this is determining where a falling entity will land or to find what an entity is looking at beyond the limited range of the glyph of the other.
* Block Emptiness - Returns a value between 0 and 2 representing if a given vector position in the world is filled with a solid block. 0 = irreplaceable block, 1 = completely empty, 2 = not empty but replaceable.

# Entity Glyphs
Entity glyphs retrieve values from an entity that are not otherwise accessible from the entity value itself.
* **Whereabouts** - Returns the entity's current vector position
* **Raven's Path** - Returns a vector representing the direction the entity is looking
* **Path** - Returns a vector representing the current direction the entity is moving
* **Vitality** - Returns the entity's current health
* **Other** - Returns the entity's current look target, either a vector position or another entity, up to 64 blocks away

# Tower Glyphs
Tower glyphs examine and manage towers, surprisingly.
* **Tower Opening** - Retrieves a value from a tower. Does not modify the tower.
* **Tower Building** - Adds a value to a tower, provided it is of the same type as other values in the tower already, returns the modified tower.
* **Tower Levelling** - Removes a value from a tower, returns the modified tower.