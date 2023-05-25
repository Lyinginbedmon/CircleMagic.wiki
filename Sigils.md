Sigils are references to [values](https://github.com/Lyinginbedmon/CircleMagic/wiki/Values) of which the spell is aware. Every spell has its own repository of sigils and must operate on them, but values stored in sigils are preserved inbetween runs of that spell.

There are two main classes of sigil: [Greater truths](https://github.com/Lyinginbedmon/CircleMagic/wiki/Sigils#greater-truths) and [Lesser truths](https://github.com/Lyinginbedmon/CircleMagic/wiki/Sigils#lesser-truths).

# Greater Truths
These are intrinsic properties of the world and cannot be altered, but can be referenced and manipulated for other purposes.

## True and False Sigils
These sigils contain the values of true and false, 1 and 0. These are the most common results of [comparison glyphs](https://github.com/Lyinginbedmon/CircleMagic/wiki/Glyphs#comparison-glyphs).
## Sigils of Twos, Fours, Eights, and Sixteens
These sigils contain the values of 2, 4, 8, and 16. Using arithmetic glyphs, in combination with the true sigil, these values can create any number necessary.
## Sigil of the True Circle
This sigil contains the value of 3.14159265359. You're not sure why this number is important, but it's probably something to do with circles.
## Sigils of Descent and Ascension
These sigils contain the vectors of up and down.
## Sigils of the North, South, Sunset, and Sunrise
These sigils contain the vectors for North, South, West, and East respectively.
## Sigil of the Six Paths
This sigil contains a tower with the values of down, up, North, South, West, and East.

# Lesser Truths
These are circumstantial values that can be altered within the spell, they are the major components of all calculations. Whilst many can be manipulated by the player's design, there are a handful that are managed exclusively by the spell itself.

## Sigil of the Hourglass
Contains a number representing how many times the spell has run. Cannot be altered.

## Sigil of the Creator
Contains the entity that originally cast the spell. Cannot be altered.

## Sigil of Whereabouts
Contains a vector representing where the spell is operating from, depending on the core glyph used. Cannot be altered.

## Sigil of the Other
Contains a target position or entity, depending on what the caster was looking at when the spell was used. Cannot be altered.

## Sigil of a Raven's Path
Contains the caster's look vector. Cannot be altered.

## Sigil of the Clock Hand
Contains the number of times a given circle has run in the current run of the spell, useful for finding a sequential entry when acting on every element in a tower. Cannot be altered.

## Sigil of Continuity
Contains a value representing whether or not the spell should continue after the current run. Can be altered, and almost any value (except for the False Glyph and equivalent values) is treated as affirmation that the spell should continue.

## Sigils of Ancient Gods
These are 16 distinct sigils that can both provide and receive values from operations in the spell. They are primarily used for storing and retrieving the results of different glyphs. The total selection is as follows:
* Amun
* Anubis
* Apep
* Bast
* Bes
* Hathor
* Horus
* Isis
* Nepthys
* Osiris
* Ptah
* Ra
* Sobek
* Sutekh
* Tawaret
* Thoth