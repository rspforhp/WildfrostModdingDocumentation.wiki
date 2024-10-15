# CampaignNodeTypeBuilder

`CampaignNodeTypeBuilder(WildfrostMod mod)`
- The builder for creating CampaignNodeType data.
- CampaignNodeType is the template to which the map nodes are made. They establish what the node looks like, the data it pulls, and how the player interacts with them. Common examples are battle nodes, shop nodes, treasure nodes, etc.
- Many CampaignNodeType classes that open the Event scene are paired with a corresponding EventRoutine. 
- CampaignNodeType's implement the following methods:
  - `SetUp`: determines the data to be obtained for the map node (battle for battle nodes, cards/charms for shop nodes).
  - `Run`: executes when the player clicks on the corresponding map node. Usually, this takes the player to the Event or Battle scene.
  - `HasMissingData`: determines whether there is missing data for the node. If so, the run cannot be continued.

## Example

Nothing yet :/

Maybe a tutorial coming soon.

## Methods
> [!Note]
> Some methods inherited from DataFileBuilder are not shown. They can be found on the [Builders](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Builders) page.

### Create (Inherited from `DataFileBuilder`)
`Create(string name)` or `Create<T>(string name)` where `T` is a class that inherits from `CampaignNodeType`
- Used to create a campaign node type.
- `name` is the internal name for your status effect.
- `T` is a class that inherits from CampaignNodeType (e.g. CampaignNodeTypeBattle)

### FreeModify (Inherited from `DataFileBuilder`)
- `FreeModify<T>(Action<T> action)` where `T` is a class that inherits from CampaignNodeType
- The DataFileBuilder is wrapped around the DataFile instance you are editing. This method allows you to edit the data directly. If you need to reference **modded** data that have to be loaded in (e.g. CardData, StatusEffectData), use `SubscribeToAfterAllBuildEvent` instead.
- `T` ideally should match the identically match the `T` from `Create<T>`.
- As each CampaignNodeType class is only used once, use of this method is rare, but still possible.

### SubscribeToAfterAllBuildEvent
`SubscribeToAfterAllBuildEvent(AfterBuildDelegate d)`
- Similar to `FreeModify<T>` with two notable difference.
  - The execution action `d` is delayed. When it executes, DataFiles from your mod can be referenced using `Get / TryGet`.
  - `T` is absent from this method, so the argument passed into `d` is assumed to be of the class CampaignNodeType. Use casting if you need the particular derived class of CampaignNodeType.
- `d` is an action (void method) that takes in a CampaignNodeType argument.

### WithCanEnter
`WithCanEnter(bool canEnter)`

### WithCanLink
`WithCanLink(bool canLink)`

### WithCanSkip
`WithCanSkip(bool canSkip)`

### WithFinalNode
`WithFinalNode(bool finalNode)`

### WithInteractable
`WithInteractable(bool interactable)`

### WithIsBattle
`WithIsBattle(bool isBattle)`

### WithIsBoss
`WithIsBoss(bool isBoss)`

### WithLetter
`WithLetter(string letter)`

### WithMapNodePrefab
`WithMapNodePrefab(MapNode mapNodePrefab)`

### WithMapNodeSprite
`WithMapNodeSprite(string mapNodeSprite)` or `WithMapNodeSprite(Sprite mapNodeSprite)`

### WithModifierRewards
`WithModifierRewards(bool modifierRewards)`

### WithMustClear
`WithMustClear(bool mustClear)`

### WithSize
`WithSize(bool size = 1f)`

### WithStartRevealed
`WithStartRevealed(bool startRevealed)`

### WithZoneName
`WithZoneName(string zoneName)`