Builders allow u to easily create and manipulate game data files, like cards and effects. The main API provides you a handful of those.

First i suggest making something like this in your mod file, to simplify the process of extending your code later.

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/0b6b8f1f-41be-40aa-bb9f-a221169d113d)

***

Then later just extend them with other data types.

***
# CardDataBuilder
`CardDataBuilder(WildfrostMod mod)`
- The builder for creating CardData

Now if u followed the previous tutorial declare this.

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/7784f73b-a737-4e43-bb17-18fc26349898)

Thats basically all u need to be ready to create cards.

***

## Adding cards
![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/31f9af85-7fde-4362-87e8-855655894b1e)

***

This makes a simple card that does nothing much yet, but we can modify it using everything with [CreateUnit](#createunit) and [CreateItem](#createitem)

***

## Methods
### Create
`Create(string name)`
- Used to create an empty CardData
- name is the internal name for your card the game uses.

### CreateUnit
`CreateUnit(string name,string englishTitle, string targetMode="TargetModeBasic",string cardType="Friendly",string bloodProfile="BloodProfileNormal",string idleAnim="SwayAnimationProfile")`
- Generates a simple unit card that u can edit.
- name is the internal name for your card the game uses.
- englishTitle is the in-game display title for your card in the english localization.
- targetMode is the Target Mode (NOTE TO EDITORS UHHH I DONT ACTUALLY KNOW HOW TO MAKE HIDDEN NOTES SO PEOPLE READING THE DOCUMENTATION WILL SEE THIS BUT UHH CHANGE THIS TO A REFERENCE WHEN WE ADD TARGET MODES TO THE DOCUMENTATION I GUESS, SAME APPLIES FOR CARD TYPE, BLOOD PROFILE, AND IDLE ANIM I GUESS) that your card will use. Is "TargetModeBasic" by default, meaning the unit will target the front-most enemy.
- cardType is the Card Type your card will use. is "Friendly" by default, meaning the unit will be a companion.
- bloodProfile is the Blood Profile your card will use. is "BloodProfileNormal" by default.
- idleAnim is the Idle Animation your card will use. is "SwayAnimationProfile' by default.

### CreateItem
`CreateItem(string name,string englishTitle, string targetMode="TargetModeBasic",string cardType="Item",string ildeAnim="SwayAnimationProfile")`
- Generates a simple item card that u can edit.
- name is the internal name for your card the game uses.
- englishTitle is the in-game display title for your card in the english localization.
- targetMode is the Target Mode that your card will use. Is "TargetModeBasic" by default, meaning the item will target the enemy it's played on.
- cardType is the Card Type your card will use. is "Item" by default, meaning it will be an item card.
- idleAnim is the Idle Animation your card will use. is "SwayAnimationProfile' by default.

### WithTitle
`WithTitle(string title, SystemLanguage lang)`
- Used to set your Card's in-game title
- title is what the card's in-game display title will be
- lang is equal to SystemLanguage.English by default. defines what localization your card's title is to be used in.

### WithDescription
`WithDescription(string desc)`
- Used to set your card's description

### AsUnit
`AsUnit()`
- Used to set your Card  as a Unit.

### IsCompanion
`IsCompanion(ChallengeData challenge, bool value)`
- Used to set your Card as an unlockable companion.
- challenge is the ChallengeData of the challenge the player must complete to unlock the companion.
- value is set to true by default and determines whether the companion is unlocked from the beginning or not.

### IsItem
`IsItem(ChallengeData challenge, bool value)`
- Used to set your Card as an unlockable item.
- challenge is the ChallengeData of the challenge the player must complete to unlock the item.
- value is set to true by default and determines whether the item is unlocked from the beginning or not.

### IsPet
`IsPet(string challenge, bool value)`
- Used to set your Card as an unlockable pet.
- challenge is the name of the ChallengeData of the challenge the player must complete to unlock the pet.
- value is set to true by default and determines whether the pet is unlocked from the beginning or not.
- There is a version of this method that uses the ChallengeData instead of it's name as the first argument.

### WithCardType
`WithCardType(string type)`
- Used to set your Card's type
- type is the Card Type. It is set to "Friendly" by default
- There is a version of this method that uses the CardType instead of it's name as the argument.

### SetStats
`SetStats(int health, int damage, int counter)`
- Used to set your Card's stats (health, damage, counter)
- health and damage correspond to the Health and Attack stats of your card. They are set to null by default. Null Health means the card will have no Health stat (Useful for adding scrap health), Null Damage means the card will have no Attack stat (Useful for adding Teeth allies).
- counter is the Turn Counter stat of your card. It is set to 0 by default. 0 Counter means the card will not trigger on a turn timer (Useful for adding event triggers)

### SetStartWithEffect
`SetStartWithEffect(params CardData.StatusEffectStacks[] stacks)`
- Used to set your Card's status effects
- You can access a StatusEffectData by using `Get<StatusEffectData>(string name)`, from which you can get stacks by doing `Get<StatusEffectData>(string name).StatusEffectStacks(int stacks)`.
- You can assign several StatusEffectStacks by separating them with a comma (",").

### SetTraits
`SetTraits(params CardData.TraitStacks[] stacks)`
- Used to set your Card's traits
- You can access a TraitData by using `Get<TraitData>(string name)`, from which you can get stacks by doing `new TraitStacks(Get<TraitData>(string name), int stacks`.
- you can assign several TraitStacks by separating them with a comma (",").

### SetSprites
`SetSprites(string mainSprite, string backgroundSprite)`
- Used to set your Card's card art and background art
- mainSprite and backgroundSprite are the path to the main card art and background art respectively
- directory format for using this: Mods/ModName/images/test.png and Mods/ModName/images/testBackground.png , `SetSprites(test.png, testBackground.png)`
- There is a variant that uses Sprites rather than their path strings
- if your images folder is called something other than "images" you can reference them manually and use the version that uses Sprites instead of strings

### AddPool
`AddPool(string pool)`
- Used to add your card to a pool (either unit pool or item pool)
- pool is equal to "GeneralUnitPool" by default.
- There is a variant that uses RewardPool as it's first argument.

### WithText
`WithText(string text, SystemLanguage lang)`
- Used to add text to your card.... whatever that means. TO-DO learn what's the different between a text and a description (ITS NOT FLAVOUR TEXT BECAUSE THAT'S SEPARATE)
- lang is set to SystemLanguage.English by default.

### WithValue
`WithValue(int price)`
- Used to set your item's average price in the shop.

### WithTargetMode
`WithTargetMode(string mode)`
- Used to set your card's target mode
- mode is set to "TargetModeBasic" by default.
- There is a variant that uses TargetMode as it's argument.

### WithPlayType
`WithPlayType(Card.PlayType type)`
- Used to set your card's play type
- Card.PlayType is an enum which is defined as [None, Play, Place]
- the correct syntax for setting a playtype to Play would be .WithPlayType(Card.PlayType.Play)

### WithFlavour
`WithFlavour(string flavour, SystemLanguage lang)`
- Used to set your card's flavour text
- lang is the language in which your flavour text will show up, and is equal to SystemLanguage.English by default

### Clone
`Clone()`
- Used to clone a CardData.

### CanBeHit
`CanBeHit(bool value)`
- Used to set whether or not your card can be hit
- value is equal to true by default

### CanBePlayedOnBoard
`CanBePlayedOnBoard(bool value)`
- Used to set whether or not your card can be played on empty board spaces.
- value is equal to true by default

### CanBePlayedOnEnemy
`CanBePlayedOnEnemy(bool value)`
- Used to set whether or not your card can be played on enemies.
- value is equal to true by default

### CanBePlayedOnFriendly
`CanBePlayedOnFriendly(bool value)`
- Used to set whether or not your card can be played on friendly units (Companions, Leaders, Pets).
- value is equal to true by default

### CanBePlayedOnHand
`CanBePlayedOnHand(bool value)`
- Used to set whether or not your card can be played on cards in your hand.
- value is equal to true by default

### CanShoveToOtherRow
`CanShoveToOtherRow(bool value)`
- Used to set whether or not your card can push other cards to a different row when being played.
- value is equal to true by default

### SetNeedsTarget
`SetNeedsTarget(bool value)`
- Used to set whether or not your card needs a target to be played
- value is equal to true by default

### WithBloodProfile
`WithBloodProfile(string bp)`
- Used to set your card's Blood Profile
- bp is the Blood Profile your card will use, and is equal to "BloodProfileNormal" by default
- There is a variant that uses BloodProfile as it's argument.

### WithIdleAnimationProfile
`WithIdleAnimationProfile(string bp)`
- Used to set your card's animation profile
- bp is equal to "SwayAnimationProfile" by default.
- There is a variant that uses CardAnimationProfile as it's argument.

### WithPools
`WithPools(string[] pools)`
- Used to add your card to a reward pool
- You can input more than one pool, separated by a comma ","
- There is a variant that uses RewardPool[] as it's argument.
***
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

# CardUpgradeDataBuilder
`CardDataBuilder(WildfrostMod mod)`
- The builder for creating CardUpgradeData: charms and crowns

## Methods

### Create
`Create(string name)`
- Used to create an empty CardUpgradeData.
- name is the internal name for your card the game uses.

### CreateCharm
`CreateCharm(string name)`
- Similar to `Create(string name)` except that the CardUpgradeData has type `Charm` and can be found in the `"GeneralCharmPool"`.
- name is the internal name for your card the game uses.

### AddPools
`AddPools(string pool)`
- Used to add your card upgrade to a reward pool.
- pool is set to "GeneralCharmPool" by default.
- There is a version that uses RewardPool as the first argument.

### WithPools
`WithPools(params string[] pools)`
- Used to add your card upgrade to multiple reward pools.
- You can assign several pools by separating them with a comma (",").
- There is a version that uses RewardPool[] as its first argument.

### WithTier
`WithTier(int tier)`
- Used to determine the tier of your card upgrade, which determines its price in shops.
- Shops add 10 times a charm's tier to the base price.
- Typical range is between -3 and 3.

### WithImage
`WithImage(string img)`
- Used to set your card upgrade's sprite
- directory format for using this: Mods/ModName/images/test.png, `WithImage(test.png)`
- There is a variant that uses Sprites rather than their path strings
- if your images folder is called something other than "images" you can reference them manually and use the version that uses Sprites instead of strings

### WithTitle
`WithTitle(string title, SystemLanguage lang)`
- Used to set the displayed title of your card upgrade in the desired language.
- lang is set to SystemLanguage.English by default.
- There is a version of this method that takes a localized string as its only parameter.

### WithText
`WithText(string title, SystemLanguage lang)`
- Used to set the displayed description of your card upgrade in the desired language.
- lang is set to SystemLanguage.English by default.
- There is a version of this method that takes a localized string as its only parameter.

### WithType
`WithType(CardUpgradeData.Type type)`
- Used to set the type of your card upgrade.
- There are four type: None, Charm, Token, and Crown. 
- (I don't know what Token does)

### SetAttackEffects
`SetAttackEffects(params CardData.StatusEffectStacks[] efs)`
- Used to set the attack effects a card gains when your card upgrade is assigned to them.
- You can assign multiple StatusEffectStacks by separating them with a comma (",").

 ### SetEffects
`SetEffects(params CardData.StatusEffectStacks[] efs)`
- Used to set the starting effects a card gains when your card upgrade is assigned to them.
- You can assign multiple StatusEffectStacks by separating them with a comma (",").

### SetTraits
`SetAttackEffects(params CardData.TraitStacks[] efs)`
- Used to set the traits a card gains when your card upgrade is assigned to them.
- You can assign multiple TraitStacks by separating them with a comma (",").

### SetScripts
`SetScripts(params CardScript[] efs)`
- Used to set the scripts that run when your card upgrade is assigned to them.
- Useful for one-time modifications to the CardData.
- Ex: Durian Charm, Peppernut Charm.
- You can assign multiple CardScripts by separating them with a comma (",").

### SetConstraints
`SetConstraints(params TargetConstraint[] efs)`
- Used to specify the criteria a card must satisfy to be a valid target for your card upgrade.
- You can assign multiple TargetConstraint by separating them with a comma (",").

### SetBecomesTarget
`SetBecomesTarget(bool val)`
- Used to set whether or not your card upgrade will gain an attack stat if it did not have one already.
- By default, your card upgrade will not grant an attack stat.

### SetCanBeRemoved
`SetCanBeRemoved(bool val)`
- Used to set whether or not your card upgrade can be removed from cards.
- Only relevant for crowns.
- By default, card upgrades are not removeable.

### ChangeDamage
`ChangeDamage(int val)`
- Used to increase a card's attack by the given value.
- Can be negative.
- Using `WithSetDamage(true)` will cause this method to set a card's attack instead.
- When val is not 0, your card upgrade can only be placed on cards with an attack stat.

### ChangeHP
`ChangeHP(int val)`
- Used to increase a card's hp by the given value.
- Can be negative.
- Using `WithSetHP(true)` will cause this method to set a card's hp instead.
- When val is not 0, your card upgrade can only be placed on cards with an hp stat.

### ChangeCounter
`ChangeCounter(int val)`
- Used to increase a card's counter by the given value.
- Can be negative.
- Using `WithSetCounter(true)` will cause this method to set a card's counter instead.
- When val is not 0, your card upgrade can only be placed on cards with a counter.

### ChangeUses [Depreciated?]
`ChangeUses(int val)`
- Used to increase a card's uses [Depreciated?] by the given value.
- Can be negative.
- Using `WithSetUses(true)` will cause this method to set a card's counter instead.

### ChangeEffectBonus
`ChangeEffectBonus(int val)`
- Used to increase a card's effect values by the given value.
- Can be negative.
- Using `WithSetCounter(true)` will cause this method to set a card's effect values instead.
- When val is not 0, your card upgrade can only be placed on cards with effects that are boostable.

### WithSetDamage
`WithSetDamage(bool val)`
- Used to determine whether `ChangeDamage` adds to attack (val = false) or sets attack (val = true).
- By default, `ChangeDamage` adds attack.

### WithSetHP
`WithSetHP(bool val)`
- Used to determine whether `ChangeHP` adds to hp (val = false) or sets hp (val = true).
- By default, `ChangeHP` adds hp.

### WithSetCounter
`WithSetCounter(bool val)`
- Used to determine whether `ChangeCounter` adds to counter (val = false) or sets counter (val = true).
- By default, `ChangeCounter` adds counter.

### WithSetUses [Depreciated?]
`WithSetUses(bool val)`
- Used to determine whether `ChangeUses` adds to uses (val = false) or sets uses (val = true).
- By default, `ChangeUses` adds uses.

### IsCharm
`IsCharm(ChallengeData challenge, bool value)`
- Used to set your card upgrade as an unlockable charm.
- challenge is the ChallengeData of the challenge the player must complete to unlock the charm.
- value is set to true by default and determines whether the charm is unlocked from the beginning or not.

***
- For more info on the builders take a look at the insides of the builder using inspection tool of your IDE.

***
TO-DO FOR ANYONE WHO WANTS TO CONTRIBUTE: all the modding api classes i haven't yet written down, 
actually adding the existing vanilla datafiles (existing status effects, existing keywords, etc.),
correcting some stuff if im wrong (im tupid),
ADD IMAGES PLEASE will make wiki much easier to look at :thumbsup: