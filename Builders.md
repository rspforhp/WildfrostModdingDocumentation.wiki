Builders allow u to easily create and manipulate game data files, like cards and effects. The main API provides you a handful of those.

First i suggest making something like this in your mod file, to simplify the process of extending your code later.

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/0b6b8f1f-41be-40aa-bb9f-a221169d113d)

***

Then later just extend them with other data types.

***
# Adding Cards

Now if u followed the previous tutorial declare this.

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/7784f73b-a737-4e43-bb17-18fc26349898)

Thats basically all u need to be ready to create cards.

***
![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/31f9af85-7fde-4362-87e8-855655894b1e)

***

This makes a simple card that does nothing much yet, but we can modify it using everything with `CreateUnit` and `CreateItem`. See [CardDataBuilder](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/CardDataBuilder) for more information.

***

# More About Builders
In total, there are 18 data types that can use builders: 
- BattleData
- BossRewardData
- CampaignNodeType
- [CardData*](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/CardDataBuilder)
- CardType
- [CardUpgradeData*](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/CardUpgradeDataBuilder)
- ChallengeListener*
- ChallengeData
- ClassData
- EyeData
- GameMode
- GameModifierData
- [KeywordData*](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/KeywordDataBuilder)
- [StatusEffectData*](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/StatusEffectDataBuilder)
- BuildingPlotType
- BuildingType
- TraitData
- UnlockData*

Those marked with asterisks (*) already have a builder as of the time of writing (3/17/24), and those with documentation have links attached. If a builder of the data type you want is not implemented yet, feel free to create your own builder and register it to `WildfrostMod.allBuiledrs`. Note that only the first builder of each data type will be used, so communicate with the rest of the community to avoid compatibility issues with other mods. <sub> Or don't use builders and load/unload things manually, I guess. </sub>

For more info on the undocumented builders take a look at the insides of the builder using inspection tool of your IDE.

***

# Useful Methods for Builders

### Create
`Create(string name)`
- Creates an empty instance of the desired data type, which copies will be built from. 
- Specific builders will almost certainly not use or build on top of it.

### FreeModify
`FreeModify(Action<T> action)` or `FreeModify<D>(Action<D> action)`
- Allows you to perform an action on the data instance directly rather than through the builder.
- Useful for fine-tuning parameters or editing parameters not possible through the builder's other methods.
- This is very useful for `StatusEffectData` as it allows you to edit parameters of classes that extend `StatusEffectData`, such as `StatusEffectApplyX`.

### SubscribeToBuildEvent
`SubscribeToBuildEvent(AfterBuildDelegate d)`
- Assigns a delegate that is executed when the instance is built.
- The built object is given to d as a parameter.
- There is an unsubscribe variant to this method.

### SubscribeToAllBuildEvent
`SubscribeToAfterAllBuildEvent(AfterBuildDelegate d)`
- Assigns a delegate that is executed after all builders have built and loaded their respective data into the game (so `Get` can now find them).
- Used to allow flexibility in referencing other created objects
- The built object is given to d as a parameter.
- There is an unsubscribe variant to this method.

### Edit (DataFile)
`Edit<T, Y>(this T data)`
- This is not a `DataFileBuilder` method; this is a `DataFile` method.
- Used to create a `DataFileBuilder` Y with the `DataFile` T as its data.
- When used in conjuction with `Clone()` or `InstantiateKeepName()`, this method allows you to make a modified version of an existing card, status effect, etc.

***

TO-DO FOR ANYONE WHO WANTS TO CONTRIBUTE: all the modding api classes i haven't yet written down, 
updating vanilla references,
correcting some stuff if im wrong (im tupid),
ADD IMAGES PLEASE will make wiki much easier to look at :thumbsup: