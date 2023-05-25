There are a handful of different forms that values can take in circle spells, each with their distinct properties and uses.
# Booleans
Booleans represent true or false and can be treated as the number 1 or 0. If used as an input to a circle, they can be used to create a circle which only runs at all if certain conditions are met.
# Numbers
Numbers are any conventional value that is used in mathematics, both as rounded integers (1, 2, 3, etc.) and with decimal points (0.4, -0.75, 0.666, 3.14159265359, etc). In boolean logic, any number greater than 0 is treated as true.
# Vectors
Vectors are groups of 3 numbers representing either a direction or a position in the world. Treated as a boolean, they return true if their length (the distance to them from 0,0,0) is greater than 0. They can also be treated as a tower of 3 numbers, allowing the individual numbers to be easily retrieved. They are often referred to as "paths" in the translations.
# Entities
Entities are most creatures encountered in the world, including players, mobs, and items. Treated as a vector, they return the entity's position in the world. Treated as a boolean, they return whether the entity is currently alive. More specific properties of entities can be retrieved using certain glyphs.
# Towers
Towers are a special kind of value containing other values all of the same type (a tower of numbers, a tower of vectors, etc). This is helpful for grouping values together for later use in the same context, such as creating blocks in all directions around a position or, more commonly, affecting every entity in an area. When used as a number, it is treated as the number of values it contains, so it can be used as an input to a circle to examine every entry using the sigil of the clock hand as an index value.
# Elements
Elements are special values that are only accepted by function glyphs, modifying the consequences of the function as a result. By storing an element in a sigil and using the sigil as an input, you can create a spell whose functions change depending on the contents of that sigil. Currently, players have all elements available, but will ultimately need to complete various gameplay milestones to unlock them.