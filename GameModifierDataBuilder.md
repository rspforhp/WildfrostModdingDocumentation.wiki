# GameModifierDataBuilder
`GameModifierDataBuilder(WildfrostMod mod)`
- The builder for creating game modifiers: sun bells, storm bells, and daily bells.
- All vanilla modifiers can be found in [references](https://wildfrost.jakobt.dev/).

## Methods
Some methods inherited from `DataFileBuilder` are not shown. They can be found on the [Builders](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Builders) page.

### Create (Inherited from `DataFileBuilder`)
`Create(string name)` OR `Create<T>(string name)` where `T` is a class that inherits from GameModifierData 
- Used to create a game modifier.
- `name` is the internal name for your status effect.
- `T` is a class that inherits from GameModifierData (there isn't any in the base game)
- This is the first method to use after creating builder.

### WithBellSprite
`WithBellSprite(string bellSprite)` OR `WithBellSprite(Sprite bellSprite)`
- Used to set the bell's dinger sprite.
- `bellSprite` is the sprite file's relative address or the sprite itself.
- Directory format for using this: Mods/ModName/images/test.png and Mods/ModName/images/testBell.png , WithBellSprite("testBell.png")
- The sprite dimensions vary from bell to bell.
- Width is around 250 pixels.
- Height is about 350 pixels.

### WithBlockedBy (Needs Verifying)
`WithBlockedBy(params GameModifierData[] blockedBy)`
- (Theory) Used to block the bell from appearing in rewards if other bells are present in inventory/choices.
- `blockedBy` determines which bells are blocked by/block this bell. 
- You can assign several blocking/blocked bells by separating them with a comma (",").
- Consider using `SubscribeToAfterAllBuildEvent` if you need to set a different custom bell (or self) to be blocked. 

### WithDescription
`WithDescription(string title, SystemLanguage lang = English)` OR `WithDescription(LocalizedString title)`
- Used to set the description of the bell's popup.
- `title` is the description displayed for the popup.
- `lang` defines what localization your card's title is to be used in and is equal to SystemLanguage.English by default.

### WithDingerSprite
`WithDingerSprite(string dingerSprite)` OR `WithDingerSprite(Sprite dingerSprite)`
- Used to set the bell's dinger sprite.
- `dingerSprite` is the sprite file's relative address or the sprite itself.
- Directory format for using this: Mods/ModName/images/test.png and Mods/ModName/images/testDinger.png , WithDingerSprite("testDinger.png")
- The sprite dimensions vary from bell to bell.
- Width is around 90 pixels.
- Height is about 160 pixels.

### WithLinkedStormBell
`WithLinkedStormBell(HardModeModifierData linkedStormBell)`
- Used to link the modifier with a storm bell.
- `linkedStormBell` is the associated HardModeModifierData, holding info about unlock requirements and storm points. 

### WithSfxEvent
`WithSfxEvent(EventReference ringSfxEvent)`
- Used to determine the sound effect for hovering/picking the bell.
- `ringSfxEvent` is the reference to the sound effect file.
- (I don't know how to define my own EventReference, so just copy the EventReference from a base game bell).

### WithSfxPitch
`WithSfxPitch(Vector2 ringSfxPitch)` OR `WithSfxPitch()`
- Modify the pitch range of the bell.
- `ringSfxPitch` is the pitch range. By default, this is always [1,1].
- The argument-less version resets the pitch range to [1,1].

### WithScriptPriority
`WithScriptPriority(int scriptPriority)`
- Used to determine the order in which setup/start scripts execute in campaign generation.
- `scriptPriority` is the script's priority. Scripts with higher priority execute first/

### WithSetupScripts / WithStartScripts
`WithSetupScripts(params Script[] setupScript)` OR `WithStartScripts(params Script[] startScripts)`
- Used to execute scripts on pickup or before the game begins
- `setupScript` are for scripts that execute before campaign generation (Events.OnCampaignInit) or immediately after pickup.
- `startScripts` are for scripts that execute after campaign generation (Events.OnCampaignGenerated) or immediately after pickup.
- You can assign several scripts by separating them with a comma (",").

### WithSystemsToAdd
`WithSystemsToAdd(params string[] systemsToAdd)`
- Used to add a modifier system component to the current campaign systems.
- Use systems for modifiers with ongoing effects (i.e., Bell of Recall, Bell of Charge).
- Systems are added sometime around campaign generation (???) or immediately after pickup.
- `systemsToAdd` are the name of the systems to add.
- Each name must be associated to a GameSystem-derived class of the same name.
- GameSystem-derived classes must extend its OnEnable and OnDisable methods.
- You can assign several system names by separating them with a comma (",").

### WithTitle
`WithTitle(string title, SystemLanguage lang = English)` OR `WithTitle(LocalizedString title)`
- Used to make the title of the bell's popup.
- `title` is the title that would be displayed in the popup.
- `lang` defines what localization your card's title is to be used in and is equal to SystemLanguage.English by default.

### WithValue
`WithValue(int value = 100)`
- Used to determine the beneficial value of the bell.
- Used in calculating starting bells in dailies.
- `value` is the value of the bell. By default, `value` is 100 without using this method.

### WithVisible
`WithVisible(bool visible = true)`
- Affects the chance of appearing in dailies. Although the bell has to be manually added to the daily bell pool anyway.
- Possibly affects actual visibility?
