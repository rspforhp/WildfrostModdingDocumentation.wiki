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
In total, there are 18 data types (all derived classes of `DataFile`) can use builders: 
- BattleData
- BossRewardData
- CampaignNodeType
- [CardData](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/CardDataBuilder)
- CardType
- [CardUpgradeData](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/CardUpgradeDataBuilder)
- ChallengeListener
- ChallengeData
- [ClassData](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/ClassDataBuilder)
- EyeData
- GameMode
- [GameModifierData](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/GameModifierDataBuilder)
- [KeywordData](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/KeywordDataBuilder)
- [StatusEffectData](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/StatusEffectDataBuilder)
- BuildingPlotType
- BuildingType
- TraitData
- UnlockData

All of these data types have an associated builder. These builders provide a nice base of methods for editing data files. Builders can also be extended if you desire to build your own helper methods. Using builders is highly recommended. Although creating these data files can be done in alternate ways, it is a worse experience. Getting help when things go awry is slim when you try to reinvent the wheel. 

For more info on the undocumented builders take a look at the insides of the builder using inspection tool of your IDE.

***

# Useful Methods for Builders

### Create
`Create(string name)` or `Create<X>(string name)`
- Creates an empty instance of the desired data type, which copies will be built from. 
- For `Create<X>`, X must be a derived class of the expected `DataFile` class (i.e. `CardData` for `CardDataBuilder`, `StatusEffectData` for `StatusEffectDataBuilder`, etc.).
- Specific builders may opt to build on top of it (i.e. `CardUpgradeBuilder` can use `CreateCharm` instead of `Create` directly).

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
- When used in conjunction with `Clone()` or `InstantiateKeepName()`, this method allows you to make a modified version of an existing card, status effect, etc.
