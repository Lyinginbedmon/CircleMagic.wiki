The magic system provided by Circle Magic is ancient and supernatural, comprised of bizarre shapes known as "circles" interlocking to produce various effects. These spells are created using [the editor screen](https://github.com/Lyinginbedmon/CircleMagic/wiki/The-Editor).

# Basics
For ease of comprehension, here is an analogy: Each glyph and its inputs and outputs is a singular sentence on a page, such as "2 + 4 = 6". Each circle therefore is a paragraph, and the core glyph is where the writing starts.

The basic structure of a spell begins with a core glyph. That core glyph can then be given a set of glyphs to do things, but cannot have more than 6. In order to do more things, additional circles must be added, each with their own set of up to 6 glyphs. Circles can also be made to run multiple times by giving them a numerical input, further increasing the amount of things that a spell can do in a single run.

There are two types of circle: Orthodox and Clockwork. Orthodox circles run all of their glyphs in order every time they are run, whereas clockwork circles execute only one glyph per run, allowing for a less-costly step-by-step approach. Circles can be placed in other circles, allowing for even more complex behaviour.

With the exception of functions, which usually cannot have outputs, all glyphs have a result which must either be stored in a sigil or fed directly into another glyph to be used. Otherwise the result is immediately forgotten.

# Limitations
There is a hard limit of 128 operations per spell per run. Any spell that tries to execute an operation after having reached this limit immediately stops its current run. This is a precaution to protect server performance, though it is by no means iron-clad.

Additionally, every component has an associated mana cost which will (ultimately, mana is currently not implemented beyond the cost value) be extracted from the caster and may cause the caster to die if they cannot provide enough mana for all their active consumers. Any spell that is unable to recoup its mana cost, usually because the caster is dead, also stops running. Since spells can use temporality glyphs to alter how frequently they run, players are encouraged to make efficient spells that either do things gradually over time and/or with the fewest glyphs possible.

# Copy/Paste
In the editor screen of the crucible and sandbox there are two buttons located next to the Inscribe button in the lower left corner. These allow you to copy the NBT data of the displayed arrangement to, and paste an arrangement currently stored in, your computer's clipboard. This makes it very easy to share spells with your peers!