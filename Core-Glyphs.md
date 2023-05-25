Core Glyphs are always the first component of a spell and everything ultimately connects back to them. Depending on which core glyph is used, certain variable sigils are populated and updated each time the spell runs. The Hourglass (containing the number of times the spell has run) and Creator (containing the player that cast the spell) sigils are always populated, regardless of which core glyph is used.

Core Glyphs are also the only spell component that is able to receive temporality glyphs as an input, which alters how frequently the spell runs.

# Basic Glyph
This core glyph does not populate any variables beyond those shared by all core glyphs. It is therefore useful only for a spell that needs to perform cheap abstract operations based on the caster as an entity.

# Glyph of the Creator
This core glyph populates the Whereabouts, Other, and Raven's Path sigils with values relevant to the caster (their position, look target, and look vector). It also continually updates these values, making it useful for spells that need to follow the caster's direction.

# Glyph of the Other
This core glyph populates the Whereabouts and Other sigils with values relevant to wherever the caster was looking when it was cast (the target position and entity if there was one). It does not update these values, so it is useful for casting spells to affect a specific target location or entity.

# Glyph of Whereabouts
This core glyph only populates the Whereabouts sigil with the caster's location, and continually updates that variable. This makes it useful for making simple area-of-effect spells around the caster.