# StatusEffectDataBuilder
`CardDataBuilder(WildfrostMod mod)`
- The builder for creating StatusEffectData

## Methods

### Create
`Create(string name)`
OR
`Create<T>(string name)` where T is a class that inherits from StatusEffectData
- Used to create a status effect.
- name is the internal name for your status effect.
- T is a class that inherits from StatusEffectData (e.g. StatusEffectApplyXOnTurn)
- Note, if you wanna modify properties unique to a specific StatusEffectData class, use DataFileBuilder's (from which StatusEffectDataBuilder inherits) FreeModify<T>()
- You can find existing StatusEffectData classes by using a decompiler and looking through the source code of the game. Some classes inherit from other classes that inherit from StatusEffectData.
- You can create your own StatusEffectData classes.

### WithCanBeBoosted
`WithCanBeBoosted(bool value)`
- Used to set your status effect's "canBeBoosted" property
- Determines whether your effect can be boosted (e.g. lumin ring, frostbite shard, or lumin vase)

### WithDoesDamage
`WithDoesDamage(bool value)`
- Used to set your status effect's "doesDamage" property
- doesDamage property is only used for checking TargetConstraintDoesKill.

### WithIconGroupName
`WithIconGroupName(string type)`
- Used to set your status effect's "iconGroupName" property
- Determines where to show the effect icon if the effect is a visible one (e.g. Frost & Spice next to Attack, Snow Resist & Frenzy next to Counter, etc.)
- Existing iconGroupNames are: health, attack, counter, crown. 
- crown is only used by Lumin

### WithIsKeyword
`WithIsKeyword(bool value)`
- Used to set your status effect's "isKeyword" property
- Makes the status effect display even with no description (no idea how this works yet - KDev)

### WithIsReaction
`WithIsReaction(bool value)`
- Used to set your status effect's "isReaction" property
- If a status effect is a reaction, the card that has it will gain the reaction icon in the counter icon group

### WithIsStatus
`WithIsStatus(bool value)`
- Used to set your status effect's "isStatus" property
- A "status" is a status effect like snow, frost, shell, etc.  (fact check this, this is just what im assuming based on the cleanse code - KDev)
- If a status effect is a status, is visible, and is offensive, it will be cleared by cleanse.

### WithKeyword
`WithKeyword(string type)`
- Used to set your status effect's "keyword" property

### WithMakesOffensive
`WithMakesOffensive(bool value)`
- Used to set your status effect's "makesOffensive" property
- Determines whether or not the card with this as a status effect is offensive.

### WithOffensive
`WithOffensive(bool value)`
- Used to set your status effect's "offensive" property
- Determines whether or not the card with this as an attack effect is offensive.
- Determines the "offensiveness" of a hit from a card with this as a status effect. (which in turn is used for camera shake intensity calculations)

### WithOrder
`WithOrder(int order)`
- Used to set your status effect's "textOrder" property
- Determines where your status effect description is placed if there are multiple (if unchanged ordered in the same order you add the effects)

### WithStackable
`WithStackable(bool value)`
- Used to set your status effect's "stackable" property
- Determines whether your status effect can have multiple "count" stacks.

### WithText
`WithText(string title, SystemLanguage lang)`
- Used to set your status effect's in-game text
- lang is set to SystemLanguage.English by default

### WithTextInsert
`WithTextInsert(string value)`
- Used to set your status effect's "textInsert" property
- Determines what to replace {0} in your card description with.
- <{a}> will display your status effect stack count as a yellow number
- <keyword=x> will display a keyword (e.g. <keyword=overload> will display Overburn & the overburn icon)

### WithType
`WithType(string type)`
- Used to set your status effect's "type" property
- Determines what sfx and vfx to use when the status effect is triggered.
- Currently known types: "max counter down", "max counter up", "max health down", "max health up", "counter up", "counter down", "damage up", "damage down", "heal", "point_vanish", "demonize", "overload", "shroom", "frenzy", "shell", "spice", "block", "frost", "teeth", "scrap", "snow", "heal", "haze", "vim", " "

### WithVisible
`WithVisible(bool value)`
- Used to set your status effect's "visible" property
- Determines whether your status effect has an icon or not.
