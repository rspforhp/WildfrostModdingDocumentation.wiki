<sup>By Michael Coopman</sup>

# Table Of Contents
- [Overview](#overview)
  - [Background](#background)
  - [Map Portal](#map-node-mysterious-portal)
- [Setup](#setup)
  - [New Setup Code](#new-setup-code)
  - [Revised Setup Code](#revised-setup-code)
  - [Old Setup Code](#old-setup-code)
- [CampaignNodeTypeBuilder](#campaignnodetypebuilder)
  - [CampaignNodeType Class Template](#campaignnodetype-class-template)
  - [CampaignNodeTypeBuilder Methods](#campaignnodetypebuilder-methods)
  - [MapNode](#mapnode)
- [Map Node Generation](#map-node-generation)
  - [Mandatory Nodes](#mandatory-nodes-preset-editing)
  - [Common Nodes](#common-nodes-populator-editing)
  - [Rare Nodes](#rare-nodes-special-event-system)
- [Custom Class Creation](#campaignnodetype-class-creation)
  - [Setup](#setup)
  - [Run](#run)
  - [HasMissingData](#hasmissingdata)
- [Final Comments: EventRoutine](#final-comments-event-routines)

# Overview
This tutorial covers how to use the `CampaignNodeTypeBuilder` to make a map node. We will talk about the different ways of adding the map node into the run, and the pros and cons to each. Then, we will write a proper event to showcase the code that goes in to making a new `CampaignNodeType` class. Finally, 
some words will spoken on how to continue on to make an EventRoutine.

## Background
This tutorial will assume the reader has read [Tutorial 0](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-0:-Inspecting-In-and-Out-of-the-Game) and performed assembly publicizing in [Advanced Project Setup](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Advanced-Project-Setup). The reader is always assumed to have some familiarity with the common conventions and helper methods established in some of the other tutorials (
[1](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-1:-Making-a-Basic-Mod-(Gameplay-Modifier))
[2](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-2:-Making-Cards-and-Status-Effects),
[3](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-3:-Making-Charms-and-Keywords),
[5](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-5:-Creating-a-Tribe)
), but a recap on what's needed will be done in the next section.
There will be no patching done, so you have safely avoided the use of the [Patching Tutorials](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-4:-Patching-Methods). 

The [Addressables Tutorial](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-6:-Using-Addressables) can be applied here for the map sprites, but we will not do that at the moment. You are free (as you always are) to deviate from the code outlined here in order to be more efficient.

## Map Node: Mysterious Portal
The map node we aim to create is a portal that seems to leads somewhere beyond the current snow-filled world. The portal can be entered multiple times, and each time could bring unimaginable riches or unparalleled danger. But once the doors to the portal closes, there is no way to re-open them. Well, let's get started!

---
![MapPortalOpen1](https://github.com/user-attachments/assets/83dd195b-e442-4f49-beab-99bc2562a180)
![MapPortalClosed1](https://github.com/user-attachments/assets/bed50f00-d1ce-4846-a22e-45370f8ecb15)

Image dimensions are 360x274px, but will be scaled down to 180x137px.

---

# Setup

Most of the past setup will originate from past tutorials. That is, the [Basic project Setup](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Basic-project-setup) with the list `assets` and the overridden method `AddAssets` found in past tutorials.

## New Setup Code
### ScaledSprite and Typical Sprite Sizes
We will make a copy of the `MapNode` component and its associated GameObject.
As such, we do need to follow some protocols on the sprites we have. The `ScaledSprite` method will automate this.
```C#
//Place this method in your main mod class.
internal Sprite ScaledSprite(string fileName, int pixelsPerUnit = 100)
{
    Texture2D tex = ImagePath(fileName).ToTex();
    return Sprite.Create(tex, new Rect(0, 0, tex.width, tex.height), new Vector2(0.5f, (20f*pixelsPerUnit)/(tex.height*100f)), pixelsPerUnit);
}
```
The target dimensions for map nodes is somewhere in the ballpark of 125-175px wide and 70-170px tall. **The base game does not scale these sprites**, but the `pixelsPerUnit` allows you to scale them manually.

### PrefabHolder
Once we copy another node's `MapNode`, we need a place to store it.
So, the main mod class will have a GameObject called `PrefabHolder` that will hold all of our reference game object and keep them inactive (but also giving an option to clone them as active).
```C#
//Define this outside of any methods, similar to assets.
internal static GameObject PrefabHolder;

//The PrefabHolder will be created in the Load method.
public override void Load()
{
    PrefabHolder = new GameObject(GUID);                        //To hold prefabs and eventually UI elements
    UnityEngine.Object.DontDestroyOnLoad(PrefabHolder);         //Makes sure it doesn't get destroyed when moving scenes
    PrefabHolder.SetActive(false);                              //Set it (and its children) to inactive in the hierarchy.

    //The rest of the code in Load()
}

//On Unload, we can destroy the holder and everything it has will go with it.
public override void Unload()
{
    PrefabHolder.Destroy();

    //The rest of the code in Unload()
}
```

## Revised Setup Code

### Define SStack as a `public` or `internal` Method
`SStack` is a helper method whose only purpose is to type less. In some past tutorials, `SStack` was defined to be a private method. Make sure this is not the case; it must be `internal` or `public` because we will call it outside of the main mod class.
```C#
//TryGet is defined in the "Old Code" section.
//Place this like you would any method in the main mod class.
internal CardData.StatusEffectStacks SStack(string name, int amount) => new CardData.StatusEffectStacks(TryGet<StatusEffectData>(name), amount);
```

### Declare Instance in the Constructor
In Tutorial 5, it was erroneously declared in `Load`. This is not necessary, but it is good practice to declare the instance in the constructor. 
```C#
//The constructor was from Basic Project Setup.
public Tutorial7(string baseDirectory) : base(baseDirectory) 
{
    instance = this; //This is the new line. It was moved from Load to here.
}
```

## Old Setup Code
Click each drop-down for more information.

### Assets and AddAssets
<details><summary>Click here</summary>
When the game starts to load your mod, it'll ask for all of your `CardDataBuilder`'s so that they can build `CardData`. It'll do the same thing with `CardUpgradeDataBuilder`, `CampaignNodeTypeBuilder`, and so on. The list `assets` will record all of our builders while the method `AddAssets` will effectively organize and give the proper builders when the need arises.

``` C#
// Both of these pieces of code should be in the class but in another method.
public static List<object> assets = new List<object>();

//Credits to Hopeful for this method
public override List<T> AddAssets<T, Y>()
{
    if (assets.OfType<T>().Any())
        Debug.LogWarning($"[{Title}] adding {typeof(Y).Name}s: {assets.OfType<T>().Select(a => a._data.name).Join()}");
    return assets.OfType<T>().ToList();
}
``` 

</details>

### CreateModAssets and PreLoaded
<details><summary>Click here</summary>
The `CreateModAssets` method is where we create all of the builders to build the cards, status effects, charms, and campaign node types that we desire.
The method needs to be run once on the first load, but not on subsequent loads.
This is why we track whether `CreateModAssets` has run already with the `preLoaded` class variable.
Each tutorial starts with a clean slate for `CreateModAssets` and this one is no exception.

```C#
//Define this where you define your other class variables.
public bool preLoaded = false;

//Place this somewhere in your class
private void CreateModAssets()
{
    //Put builder code here
    

    //Signals that this method has run
    preLoaded = true;
}
```

</details>

### CreateLocalizedStrings
<details><summary>Click here</summary>
In order to support multiple languages, localized strings are used in place of normal strings. To help the translation process, these localized strings should be defined as early as possible. The method `CreateLocalizedStrings` will be used for that purpose. Note that localized strings can (and will) be defined in other places, such as the `SubscribeToAfterAllEvent` of `CreateModAssets`. Just like `CreateModAssets`, this method only needs to be called once per application load.

```C#
//Should be called in Load (see "Load and Unload")
private void CreateLocalizedStrings()
{
    StringTable uiText = LocalizationHelper.GetCollection("UI Text", SystemLanguage.English);
    //Once we start using it, expect a lot of uiText.SetString() and uiText.GetString().
}
```

</details>

### Load and Unload
<details><summary>Click here</summary>
The `Load` and `Unload` method are called whenever we click the bell associated with your mod. Typically, we would expect some to hook methods to `Events` onto `Load` and unhook them on the `Unload`. There are three things that `Load` needs to do right now: 

(1) Instantiate the PrefabHolder from the "New Setup Code" section, 

(2) Call `CreateModAssets` and `CreateLoacalizedStrings` if they have not been called already.

(3) Perform important tasks in the background in `base.Load`

All `Unload` has to do is its own version of (1) and (3). 

```C#
public override void Load()
{
    PrefabHolder = new GameObject("mhcdc9.wildfrost.tutorial"); //See an above section for more details
    UnityEngine.Object.DontDestroyOnLoad(PrefabHolder);         //Makes sure it doesn't get destroyed when moving scenes
    PrefabHolder.SetActive(false);                              //Set it (and its children) to inactive in the hierarchy.

    if (!preLoaded) 
    {
        CreateModAssets(); 
        CreateLocalizedStrings();
    }
    base.Load(); //The WildfrostMod class does a lot of stuff in the background through this line.

    //Some event hooking can be done here
}

public override void Unload()
{
    PrefabHolder.Destroy();

    base.Unload();
}
```


</details>

### TryGet
<details><summary>Click here</summary>
The helper method `TryGet` is a modified version of `Get`. It performs `StatusEffectData` casts automatically so you can avoid cumbersome syntax. It also throws an error if it cannot find the data file of the name you provided. This makes the debugging process move much more smoothly, and helps catch tiny misspellings more quickly. As shown above, `SStack` automatically uses it.

```C#
internal T TryGet<T>(string name) where T : DataFile
{
    T data;
    if (typeof(StatusEffectData).IsAssignableFrom(typeof(T)))
        data = base.Get<StatusEffectData>(name) as T;
    else
        data = base.Get<T>(name);

    if (data == null)
        throw new Exception($"TryGet Error: Could not find a [{typeof(T).Name}] with the name [{name}] or [{Extensions.PrefixGUID(name, this)}]");

    return data;
}
``` 

</details>

# CampaignNodeTypeBuilder
If you are used to the builders, most of this stuff will be second nature by now. 
An importance difference about the `CampaignNodeTypeBuilder` is that each map node uses a different `CampaignNodeType` class.
So, making a custom `CampaignNodeType` class here is unavoidable.
Additionally, like `ClassDataBuilder`, much of the builder code will be done in a `SubscribeToAfterAllEvent`.
In a sense, `CampaignNodeType`'s are less rigid, so the builders have trouble capturing that.
It also gives more freedom to those that can understand it.

> [!NOTE]
> <details><summary>Map Nodes in Detail</summary>
>
> The actual map node is divided into three classes: the MapNode, the CampaignNode, and the CampaignNodeType classes. Each focus on a different aspect of the map node
>
> The MapNode class handles all of the visual elements of node and all of the Unity side of things.
> We theoretically could create our own cluster of Unity Objects and place a custom MapNode on the parent object, but that is a lot of work.
> Every MapNode holds a variable called the campaignNode, which is of the CampaignNode class.
> 
> The CampaignNode holds the data for the entire node.
> It stores the item data and is the part of the map node that is saved in its entirety (in contrast to status effects where only the name and stack number are saved.)
> From the systems of the game, creating and implementing a custom CampaignNode class is very difficult.
> Every CampaignNode has a reference to the master instance of the CampaignNodeType class.
> 
> CampaignNodeTypes define the rules, procedures, and **logic** for how the map node interacts with the player and the data.
> It is easily editable, and there is an associated builder for it.
> Each node type has a prefab of a MapNode.
> </details>

## CampaignNodeType Class Template
For now, we will be focused on getting the map node to appear in-game first before we dive into the details of implementing the portal logic.
This is the bare minimum that you can do to make a custom `CampaignNodeType` class, so treat it as a template.
```C#
public class CampaignNodeTypePortal : CampaignNodeType
{
    public override IEnumerator SetUp(CampaignNode node)
    {
        node.data = new Dictionary<string, object>(); //Avoiding random null exceptions

        //More code here later

        return base.SetUp(node); //Placeholder. Does nothing.
    }

    public override IEnumerator Run(CampaignNode node)
    {
        //More code here later

        return base.Run(node); //Placeholder. Does nothing.
    }

    //Called on the continue run screen. Returning true makes the run unable to continue.
    public override bool HasMissingData(CampaignNode node)
    {
       //More code here later
            
        return base.HasMissingData(node); //always returns false
    }
}
```

## CampaignNodeTypeBuilder Methods
Most of the useful methods for this builder are the ones that take bool arguments. They fall along the lines
- Is this map node interactable? (if yes, set `canEnter` and `interactable` to true)
- If interactable, can it be skipped? (if yes, set `canSkip` to true and keep `mustClear` to false)
- If non-skippable, is it a battle/boss (if yes, set `isBattle` and `isBoss` accordingly)

For the portal, it is definitely interactable and skippable (that is, the player can skip remaining uses of the portal). The  

```C#
//Inside CreateModAssets
//Put builder code here
assets.Add(new CampaignNodeTypeBuilder(this)
    .Create<CampaignNodeTypePortal>("PortalNode")
    .WithZoneName("Portal") //The name of the CampaignNode associated to the map node. Used for special event replacement.
    .WithCanEnter(true)     //Needs to be true to be interactable
    .WithInteractable(true) //Needs to be true to be interactable
    .WithCanSkip(true)      //If you want this node unskippable, replace this line with .WithMustClear(true)
    .WithCanLink(true)      //See below.
    .WithLetter("p")        //See below.
    .SubscribeToAfterAllBuildEvent(
    (data) =>
    {
        //MapNode stuff
    })
);
```

### Linking
Linking occurs when there are two map nodes of the same type and on different paths. if the node type allows linking, then one map node will clone the data of the other. This is presumably used to make seeded (ie, daily voyages) runs feel more similar between different path choices. For a single run in a seed, the choice is meaningless <sub>until someone mods in wing boots or something.</sub>

### Letters
Each `CampaignNodeType` is uniquely identified by a letter. If your node type wants to be a mandatory event (see the Preset section), make sure this letter is **one character long**. If you do not care, then make it two or more characters long to ensure any conflicts are meaningless.

## MapNode

The visual elements of our map node are still missing, which is governed by the `MapNode`.
Making one from scratch is quite an ordeal, but most of the work can be done by cloning an existing MapNodePrefab.
There is some differences between the prefabs of the base game.
For the one that we will clone (Blingsnail Cave), the important points are
 - The ribbon title (handled through a LocalizeStringEvent)
 - The initial sprite(s) (handled by the `spriteOptions` array)
 - The cleared sprite(s) (handled by the `clearedSpriteOptions` array)
There is the issue of where to store this prefab, but we made the `PrefabHolder` precisely for this reason.
Due to the amount of lines this would take, we will opt to do it in a `SubscribeToAfterAllBuildEvent` instead of the `WithMapNodePrefab`.

```C#
//Inside the SubscribeToAfterAllBuildEvent
//Some MapNode stuff
MapNode mapNode = TryGet<CampaignNodeType>("CampaignNodeGold").mapNodePrefab.InstantiateKeepName(); //There's a lot of things in one of these prefabs
mapNode.name = GUID + ".Portal";               //Changing the name                                                   
data.mapNodePrefab = mapNode;                  //And assign it to our node type before we forget.

StringTable uiText = LocalizationHelper.GetCollection("UI Text", SystemLanguage.English);
string key = mapNode.name + "Ribbon";
uiText.SetString(key, "Mysterious Portal");    //Define the Localized string for our ribbon title.
mapNode.label.GetComponentInChildren<LocalizeStringEvent>().StringReference = uiText.GetString(key); 
//Find the LocalizeStringEvent and set it to our own.

//The game will randomly pick between the options available. They will also pick the same index for both sprites and cleared sprites, if possible.
mapNode.spriteOptions = new Sprite[2] { ScaledSprite("MapPortalOpen1.png",200), ScaledSprite("MapPortalOpen2.png",200) };
mapNode.clearedSpriteOptions = new Sprite[2] { ScaledSprite("MapPortalClosed1.png", 200), ScaledSprite("MapPortalClosed2.png", 200) };
//I am using 360x274px images, but setting pixelsPerUnit to 200 scales it down to 180x137px.

GameObject nodeObject = mapNode.gameObject;             //MapNode is a MonoBehaviour, so there is an underlying GameObject.
nodeObject.transform.SetParent(PrefabHolder.transform); //Ensures your reference doesn't poof out of existence.
```
With that, all the builder code for this tutorial is complete! Time to turn our attention on how to insert these nodes into a run.

# Map Node Generation

The base game generates all of the map nodes once you start a run via the `Start` method of the `Campaign` class. An outline of the generation is as follow:

- [Mandatory Nodes] The campaign grabs one of the two possible presets. These presets have general blueprint of the run: the battles, the start and end of each area/tier, some fixed shop locations, and where path split and converge. Presets are stored as an array of four strings, and the letter "r" is used to denote placeholders to be replaced later.

- [Rare Nodes] The `SpecialEventSystem` class looks through all of the r's and picks a few to convert into special events: charm merchant, shade sculptor, and gnome traveler. Each special event has their own criteria and frequency on which r's to replace.

- [Common Nodes] The remaining r's are replaced with the more common map nodes: companions, items, shops, charms, caves. The frequency of each map node is determined by the *tier* (the region between each battle is a tier. There are effectively 7 tiers).

Each step places a unique variety of map nodes with a different purpose. We will discuss how to do all three in order of decreasing frequency. These three approaches are different ways of solving the same problem. They are not (usually) meant to be used together.

## Mandatory Nodes (Preset Editing) 

If we are able to access the preset before it is read, then we could insert our own nodes directly on the blueprint. Fortunately, the `Events.OnCampaignLoadPreset` exists. Not only is this called right before the preset is used, but it also passes the preset as a *ref* argument too. This event makes sense because both the injured companion event and the journal pages both insert themselves in an otherwise complete preset. See the [References](https://docs.google.com/spreadsheets/d/1YGf_4x-XcwxzF31fXmWUjwjb-sCV7G5s_ues02ruWo0/edit?gid=1435044081#gid=1435044081) for the exact presets.

The presets have a fixed structure. Each character in the first line represent a map node along the path. If the path splits, then the second line is used to store the other path of nodes. The 3rd (2nd bottommost) line represents what tier the node belongs. This determines the battles as well as the nodes to pull. The final line represents the area, which changes the background, music, and affects some are-related storm bells.

For the initial test, we will place the portal right after the Snowdwell node. The position could be hardcoded, but the code will be written in a way so that it can generalized to after specific battles. In the `Load` method, add the line `Events.OnCampaignLoadPreset += InsetPortalViaPrefix;`. In the `Unload`, add a similar line but with `-=` instead.

```C#
//Be sure to hook and unhook to Events.OnCampaignLoadPreset in the Load and Unload methods respectively
private void InsertPortalViaPrefix(ref string[] preset)
{
    //See References for the two possible presets.
    //Lines 0 + 1: Node types
    //Line 2: Battle Tier (fight 1, fight 2, etc)
    //Line 3: Zone (Snow Tundra, Ice Caves, Frostlands)
    char letter = 'S';    //S is for Snowdwell, b is for non-boss, B is for boss.
    int targetAmount = 1; //Stop after the 1st S.

    for(int i=0; i < preset[0].Length; i++)
    {
        if (preset[0][i] == letter)
        {
            targetAmount--;
            if (targetAmount == 0)
            {
                preset[0] = preset[0].Insert(i + 1, "p");//"p" for portal
                for(int j=1; j < preset.Length; j++)
                {
                    preset[j] = preset[j].Insert(i + 1, preset[j][i].ToString()); //Whatever the ref node used
                }
                break; //Once the portal is placed, no need for other portals.
            }
        }
    }
}
``` 
### Preset Modification Test
After all of this, we are ready to test. Build the solution, move the dll to the right place if you have not automated that already, and run the game. You should see the portal immediately. In fact, you might even see the injured companion event *before* the first fight (this is because the injured companion event does hardcode its insertion position). All the node should do is immediately close and allow you to move on to the first fight.

---
<a href="url"><img src=https://github.com/user-attachments/assets/307339f3-7215-48de-ac9c-4ea73e9146ed height="300" width="550"></a>
<a href="url"><img src=https://github.com/user-attachments/assets/6424dd56-6dad-44c4-89c4-dca94adec8bb height="300" width="550"></a>

Showcase of the alternate portal sprites before the first fight.

---

> [!Caution]
> This method requires that the letter of the CampaignNodeType be unique, single letter. This condition may cause incompatibly with other mods that also add new events. You have been warned.

> [!Note]
> <details><summary>Troubleshooting and Possible Errors</summary>
> 
> </details>

## Common Nodes (Populator Editing)

The process of replacing the remaining CampaignNodeRewards (marked as 'r' in the preset) with common nodes is done in the `campaignPopulator` of the gameMode, usually "GameModeNormal". Whenever the populator sees a CampaignNodeReward, it select an node type from a set of choices to replace it. The selection is done without replacement until it runs out. Then the populator would reset its choices and continue. Map nodes after the same fight are in the same tier, and every tier has its own set of node type choices, see the [References](https://docs.google.com/spreadsheets/d/1YGf_4x-XcwxzF31fXmWUjwjb-sCV7G5s_ues02ruWo0/edit?gid=1435044081#gid=1435044081) for these tiers. In general, the bulk of the reward nodes seen in a run will be made with the populator. 

Adding our portal nodes to one or more tiers is as easy as TryGet-ting the standard game mode and modifying its `campaignPopulator`. In particular, the `tiers` variable is the array of the possible tiers, and each one holds an array of node types named `rewardPool` (not to be confused with the `RewardPool` class). **Remember to undo the changes on `Unload`.**

The code below will method to insert two of these node types into every tier in the before the second boss. This will be done by calling the `AddToPopulator` method on `Load`. On `Unload`, we will define a couterpart method `RemoveFromPopulator` that removes them. The actual arguments of these methods will float around as class variables for the main mod class so that making a change to the "input" of one method will change the "input" of the other.

```C#
//Floating class fields. Place them inside the main mod class but outside of any methods.
public int[] addToTiers = new int[] { 0, 1, 2, 3, 4 };//First two Acts
public int amountToAdd = 2;

//Load should call this method. If you did the preset manipulation already, feel free to comment out the event hook for that.
public void AddToPopulator()
{
    CampaignPopulator populator = TryGet<GameMode>("GameModeNormal").populator; //Find the populator
    foreach(int i in addToTiers)                                 //Iterate through the desired tiers
    {
        CampaignTier tier = populator.tiers[i];
        List<CampaignNodeType> list = tier.rewardPool.ToList();  //Convert the array to a list to easier adding
        for (int j=0; j<amountToAdd; j++)
        {
            list.Add(TryGet<CampaignNodeType>("PortalNode"));    //Add as much times as desired             
        }

        tier.rewardPool = list.ToArray();                        //Replace the old array 
    }
}

//Unoad should call this method. If you did the preset manipulation already, feel free to comment out the event unhook for that.
public void RemoveFromPopulator()
{
    CampaignPopulator populator = TryGet<GameMode>("GameModeNormal").populator; //Find the populator
    foreach (int i in addToTiers)                                 //Iterate through the desired tiers
    {
        CampaignTier tier = populator.tiers[i];
        List<CampaignNodeType> list = tier.rewardPool.ToList();
        list.RemoveAll(x => x == null || x.ModAdded == this);     //Remove everything that needs to be removed
        tier.rewardPool = list.ToArray();
    }
}
```

### Populator Modification Test

Update your mod and test it. You do need to start a new run again to see the changes. Note that although two portals were put in the desired tiers, those tiers may have less since they choose from a pool larger than the CampaignNodeRewards available.

---

<a href="url"><img src=https://github.com/user-attachments/assets/6d3aac62-1812-4650-9b99-d49ac2664214 height="300" width="550"></a>

Two portals (with different sprites) in the same tier. This picture took two runs to generate.

---

> [!Note]
> <details><summary>Troubleshooting and Possible Errors</summary>
> <u>Error: Immediately after starting a run, there was a null error involving a clone method</u>
> <br>
> This could be caused by two portals linking their data; however, we did not give it any data. In the CampaignNodeTypePortal class, there should be a line in the Setup method that declares data as an empty dictionary. Make sure you have this line.
> </details>

## Rare Nodes (Special Event System)

All of the unlockable map nodes are considered "special nodes". They do not show up in any of the pools of the campaign populator. Instead, the "Systems" object in the Campaign scene comes equipped with the `SpecialEventSystem` component. Before the populator runs, that system component replaces a few of the CampaignNodeRewards with the unlockable map nodes. Special events are usually rarer than the normal nodes, and the `SpeicalEventSystem` is tuned for that.

Inserting your own node types into the `SpecialEventSystem` is not obvious from Visual Studios alone, but this is where exploring the game comes in handy (at worst, we could've also patched). The fact that we know the location of the system (in the Campaign scene) means that we can hook a method onto `Events.OnSceneLoaded` to find and modify it. This is done before `SpecialEventSystem` runs, which is great. As for how the system handles the node types, it wraps the class in an aptly named `Events` class that holds some extra info to determine where to place the node.

> [!Tip]
> If a class ends with the word System, there is a good chance it is on the "Systems" in the Campaign scene.
> One exception is if you acquire a modifier from a boss reward. That will be attached to the "Campaign" object in the same scene.

The code below works by hooking the method `InsertPortalViaSpecialEvent` is meant to hook onto the `Events.OnSceneLoaded` event somewhere in `Load`. As before, unhook this method during `Unload`. All it does is wrap the node type in an `Event` class and provide it reasonable conditions. Namely, we will make it appear between 2 to 4 times, and at most twice per tier. The portal will only be available after the first boss.

```C#
//Hook this method onto Events.OnSceneLoaded somewhere in your Load method. Also, remember to unhook in Unload.
//Remember to comment out the other two approaches.
public void InsertPortalViaSpecialEvent(Scene scene)//The Scene class is from the UnityEngine.SceneManagement namespace
{
    if (scene.name == "Campaign")
    {
        SpecialEventsSystem specialEvents = GameObject.FindObjectOfType<SpecialEventsSystem>(); //Only 1 of these exists
        SpecialEventsSystem.Event eve = new SpecialEventsSystem.Event() 
        {
            requiresUnlock = null,                                    //Unnecessary, but really just showing that it exists
            nodeType = TryGet<CampaignNodeType>("PortalNode"),        //Our portal
            replaceNodeTypes = new string[] { "CampaignNodeReward" }, //If you spell this string wrong, the game will loop endlessly
            minTier = 2,                                              //After the first boss
            perTier = new Vector2Int(0,2),                            //Maximum of 2 per tier
            perRun = new Vector2Int(2,4)                              //Between 2 and 4 portals per run
        };
        specialEvents.events = specialEvents.events.AddItem(eve).ToArray();
    }
}
```

### Special Event System Test

This test will be like the others; remember to start a new run. The only meaningful difference is that no portal spawns before Infernoko/Bamboozle (unless the other approaches were not commented out).

> [!Note]
> <details><summary>Troubleshooting and Possible Errors</summary>
> <u>After starting a new run, the game gets stuck on a white screen</u>
> <br>
> The SpeicalEventSystem has no safeguards from an infinite loop. So, check your spelling of "CampaignNodeRewards" for replaceNodeTypes, and make sure that the other conditions provided are not too severe. Remember that other special events are replacing these reward nodes just like yours.
> </details>

# CampaignNodeType Class Creation

## Setup

## Run

## HasMissingData

# Final Comments: Event Routines