<sub>By Michael Coopman</sub>

# Contents
<details><summary>Click here to toggle</summary>

- [Overview: The Draw Tribe](#overview-the-draw-tribe)
- [Setup](#setup)
  - [Helper Methods I](#helper-methods-i)
- [Creating a Tribe](#creating-a-tribe)
  - [Adding Tribes to Tribe Selection](#ading-tribes-to-tribe-selection)
  - [Initial Test](#initial-test)
  - [Character Prefab](#character-prefab)
  - [Leaders](#leaders)
  - [Helper Methods II](#helper-methods-ii)
  - [Inspect Flags](#inspect-flags)
  - [2nd Practice Test](#2nd-practice-test)
  - [Creating Tribe-specific Cards and Charms](#creating-tribe-specific-cards-and-charms)
  - [Starting Inventory](#starting-inventory)
  - [Reward Pools](#reward-pools)
- [Extras: Tribe Hut Display](#extras-tribe-hut-display)
  - [Adding Flags to the Tribe Hut Interior](#adding-flags-to-the-tribe-hut-interior)
  - [Creating a Tribe Hut Display](#creating-a-tribe-hut-display)
- [Conclusion](#conclusion)

</details>

# Overview: The Draw Tribe

Welcome welcome! This tutorial will teach you how to create a custom tribe in the game.
Making a custom tribe is a large undertaking, typically involving ~12 companions, ~20 items/clunkers, ~6 charms.
This tutorial will not go into detail about creating such objects, so it is recommended to have a good grasp on Tutorials 0-3.
There are also some patching class used here so reading Tutorial 4 would be nice.
In addition, **we will assume you have publicized the assembly by now**.
There are some parts about cards and card upgrades that will be covered here as it pertains to tribes (i.e. leaders and reward pools).
In general, the hardest part of creating a tribe is the card design and the status effects.
So, the goal for this tutorial is to have a more comprehensive overview of `ClassData` and `ClassDataBuilder`.
As always, the full code can be found [here](https://github.com/mhcdc9/WildfrostModTutorials/tree/master).
Well, let's get started!

This tribe will be a mix of the "best parts" of the other three base tribes. 
There will be a focus on drawing cards.

---
<a href="url"><img src=https://github.com/user-attachments/assets/0092f239-a5c8-48d5-a996-de6e910b9dd2 height = "400" width = "300"></a>

---

# Setup

We will follow a setup similar to Tutorials [2](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-2:-Making-Cards-and-Status-Effects) and [3](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-3:-Making-Charms-and-Keywords).
The `Load` method will call the `CreateModAssets` method for each unique asset type.
This tutorial will only use three of them: `CardData`, `CardUpgradeData`, and `ClassData`.
Assuming you have publicized your assembly, a better version of `AddAssets` is provided below.

```C#
//Credits to Hopeful for this method
public override List<T> AddAssets<T, Y>()
{
    if (assets.OfType<T>().Any())
        Debug.LogWarning($"[{Title}] adding {typeof(Y).Name}s: {assets.OfType<T>().Select(a => a._data.name).Join()}");
    return assets.OfType<T>().ToList();
}
```
This version of `AddAssets` prints the card/charm/tribe name into the debug log rather than the count, providing more detailed information than the prior one.


## Helper Methods I
The helper methods from [Tutorial 2](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-2:-Making-Cards-and-Status-Effects) will be used again (`TryGet`, `TStack`, `SStack` and `StatusCopy`).
To keep this tutorial from taking *ages* to make, we will define a copy method for cards and tribes, shown below.
`TribeCopy` is used to quickly get to a workable tribe, but by the end of this tutorial, we will replace almost all of the assets from our copied tribe.

```C#
private CardDataBuilder CardCopy(string oldName, string newName) => DataCopy<CardData, CardDataBuilder>(oldName, newName);
private ClassDataBuilder TribeCopy(string oldName, string newName) => DataCopy<ClassData,ClassDataBuilder>(oldName, newName);

private T DataCopy<Y, T>(string oldName, string newName) where Y : DataFile where T : DataFileBuilder<Y, T>, new()
{
    Y data = Get<Y>(oldName).InstantiateKeepName();
    data.name = GUID + "." + newName;
    T builder = data.Edit<Y, T>();
    builder.Mod = this;
    return builder;
}
```

The method `DataCopy<T,Y>` is a generic method to make a copy of all `DataFile`-derived classes: status effects, cards, tribes, charms, etc.
Even still, writing `DataCopy<CardData, CardDataBuilder>` for a single copy job is still somewhat tedious, so we will make the methods `CardCopy` and `TribeCopy` to further reduce the amount of mindless typing.
Since we are making only one tribe, the method `TribeCopy` is a bit overkill, but it is not harmful.

The next method is one used for unloading.
Whenever a mod unloads, all `DataFile` instances are erased from the game; however, their spot in arrays and lists are never scrubbed.
This leaves many `null` references in a couple places.
For reward pools, we have `UnloadFromClasses` from prior tutorials.
For more specific spots, we can use `RemoveNulls` to clean arrays whenever we unload.
Use `UnloadFromClasses` to remove `null`s from all the reward pools, and `RemoveNulls` for things like trait overrides and the tribe list for the standard game mode.

```C#
internal T[] RemoveNulls<T>(T[] data) where T : DataFile
{
    List<T> list = data.ToList();
    list.RemoveAll(x => x == null || x.ModAdded == this);
    return list.ToArray();
}
```

Finally, a tribe involves making many lists of `DataFile`'s with each one using `TryGet` multiple times.
So, `DataList` is made to make the code look as clean and readable as possible.

```C#
private T[] DataList<T>(params string[] names) where T : DataFile => names.Select((s) => TryGet<T>(s)).ToArray();
```

# Creating a Tribe

Since we have `TribeCopy`, we can make a barebones tribe very quickly.
Something like this will give us a snowdweller tribe with a unique flag.
> [!Warning]
> Use `TribeCopy` on the tribes you want the player to unlock **before** being able to play your tribe! If your tribe should always be playable, you should copy Snowdwellers <sub><sub><img width="20" alt="Fury" vertical-align: bottom src="https://github.com/user-attachments/assets/3834682d-31f4-47ea-9dce-6cb0b539f54b"></sub></sub>

```C#
private void CreateModAssets()
{
    assets.Add(TribeCopy("Basic", "Draw")                   //Snowdweller = "Basic", Shademancer = "Magic", Clunkmaster = "Clunk"
        .WithFlag("Images/DrawFlag.png")                    //Loads your DrawFlag.png in your Images subfolder of your mod folder
        .WithSelectSfxEvent(FMODUnity.RuntimeManager.PathToEventReference("event:/sfx/card/draw_multi"))    //Shuffling sound
                                                            //The above line may need one of the FMOD references
        );

    preLoaded = true; //preLoaded is used to prevent reconstruction of the same builders on multiple load/unloads
}
```

**Sprite Info:** Flag sprites in the base game are 1115x1470. The game scales the flags automatically, so the dimension ratio is what's important. Tribe flag sprites are available on the [Wildfrost Wiki](https://wildfrostwiki.com/Tribes).
  
`WithFlag` and `WithSelectSfxEvent` will be the only methods specific to `ClassDataBuilder` that we will use.
This is because most of the content of a tribe has to be built in `AddAssets` or takes several lines to construct.
So, most of the tribe code will happen in a `SubscribeAfterAllBuildEvent`.
`WithFlag` determines the flag of the tribe.
Unlike the similar sprite methods in `CardDataBuilder` and `CardUpgradeDataBuilder`, `WithFlag` does not start in the Images subfolder, which is why the string argument includes it.
`WithSelectSfxEvent` determines the sound made when selecting the tribe. 
A list of the possible sfx options can be found in the [references](https://wildfrost.jakobt.dev/#sfx).

## Adding Tribes to Tribe Selection

Although the `ClassDataBuilder` builds our tribe and `AddAssets` loads it into the game, nothing in the game would bother finding it.
This is why we need to manually add (and remove) our tribe to the tribe selection. 
In addition, create a static class field named `instance` that tracks of the instance of your mod (this will be useful for calling `TryGet` or finding the `ModDirectory` in other classes you make).
The code will be a part of the `Load` and `Unload` methods, shown below.

```C#
public static Tutorial5 instance; //Instead of Tutorial5, you should put the name of your main class.

public override void Load()
{
        instance = this;
        if (!preLoaded) { CreateModAssets(); }
        base.Load();
        GameMode gameMode = TryGet<GameMode>("GameModeNormal"); //GameModeNormal is the standard game mode. 
        gameMode.classes = gameMode.classes.Append(TryGet<ClassData>("Draw")).ToArray();
}

public override void Unload()
{
        base.Unload();

        GameMode gameMode = TryGet<GameMode>("GameModeNormal");
        gameMode.classes = RemoveNulls(gameMode.classes); //Without this, a non-restarted game would crash on tribe selection
        UnloadFromClasses();                               //This tutorial doesn't need it, but it doesn't hurt to clean the pools
}
```

## Initial Test
Build your solution and run the game.
You should be able to see a 4th flag on the tribe selection scene.
The class currently acts like snowdwellers, so there is no point trying a run yet.

---
<a href="url"><img src=https://github.com/user-attachments/assets/d17154c3-168f-43cc-bad0-fa974078c3ee width = "600" height = "300"></a>

---

## Character Prefab

Now that we managed to get the tribe displayed in the game, the next order of business is distinguishing it from the other tribes.
The first way is to change its character name.
~~The CharacterPrefab is a template that holds all of the non-inventory data for the tribe.
This ends up being `References.Player` when the game begins.
There are things that could be changed here, such as hand size and companion limit, but we will settle on just changing the name.~~ 
The `characterPrefab` also holds many fields that look important but are never read, so we will ignore them.

```C#
assets.Add(TribeCopy("Basic", "Draw")
    .WithFlag("Images/DrawFlag.png")
    .WithSelectSfxEvent(FMODUnity.RuntimeManager.PathToEventReference("event:/sfx/card/draw_multi"))
    .SubscribeToAfterAllBuildEvent(   //New lines start here
    (data) =>                         //Other tutorials typically write out delegate here, this is the condensed notation (data is assumed to be ClassData)
    {
        GameObject gameObject = data.characterPrefab.gameObject.InstantiateKeepName();   //Copy the previous prefab
        UnityEngine.Object.DontDestroyOnLoad(gameObject);                                //GameObject may be destroyed if their scene is unloaded. This ensures that will never happen to our gameObject
        gameObject.name = "Player (Tutorial.Draw)";                                      //For comparison, the snowdweller character is named "Player (Basic)"
        data.characterPrefab = gameObject.GetComponent<Character>();                     //Set the characterPrefab to our new prefab
        data.id = "Tutorial.Draw";                                                       //Used to track win/loss statistics for the tribe. Not displayed anywhere though :/
    })
);
```

An important note is that `Character` extends the `MonoBehaviour` class.
This means that `Character` is a component and cannot exist without being attached to a Unity game object.
So, if you plan on making a `Character` from scratch, make sure you make a gameObject first and attach a `Character` component with `AddComponent<Character>()`.

## Leaders

Making leaders for a tribe works similarly with other cards: use `CardDataBuilder` and set the card type to "Leader".
They do come with slight nuances: 
- leaders come with slightly randomized stats (createScripts)
- leaders are assumed to have randomized appearances (ScriptableCardImages)

The first is just a matter of figuring out what are the usual scripts found on leader and mimicking them.
Inspecting their data with Another Console Mod / Unity Explorer Mod (use the command `inspect ClassData Basic`), we can get an idea of what is required.
All leaders have a script that gives a crown, a script to determine their appearance, and three other scripts affecting stat randomization.
This tutorial will not delve into randomized appearances and presets, so we want the four other scripts.
As these will be placed on every leader we make, we will save  lines by making them helper methods.

## Helper Methods II
```C#
internal CardScript GiveUpgrade(string name = "Crown") //Give a crown
{
    CardScriptGiveUpgrade script = ScriptableObject.CreateInstance<CardScriptGiveUpgrade>(); //This is the standard way of creating a ScriptableObject
    script.name = $"Give {name}";                               //Name only appears in the Unity Inspector. It has no other relevance beyond that.
    script.upgradeData = TryGet<CardUpgradeData>(name);
    return script;
}

internal CardScript AddRandomHealth(int min, int max) //Boost health by a random amount
{
    CardScriptAddRandomHealth health = ScriptableObject.CreateInstance<CardScriptAddRandomHealth>();
    health.name = "Random Health";
    health.healthRange = new Vector2Int(min,max);
    return health;
}

internal CardScript AddRandomDamage(int min, int max) //Boost damage by a ranom amount
{
    CardScriptAddRandomDamage damage = ScriptableObject.CreateInstance<CardScriptAddRandomDamage>();
    damage.name = "Give Damage";
    damage.damageRange = new Vector2Int(min, max);
    return damage;
}

internal CardScript AddRandomCounter(int min, int max) //Increase counter by a random amount
{
    CardScriptAddRandomCounter counter = ScriptableObject.CreateInstance<CardScriptAddRandomCounter>();
    counter.name = "Give Counter";
    counter.counterRange = new Vector2Int(min, max);
    return counter;
}
``` 

With all of this in mind, we will clone Needle and the Frost Muncher and edit their copies into leaders. The code should be short work given knowledge above and from past tutorials.

```C#
assets.Add(CardCopy("Ruckus", "needleLeader")
    .WithCardType("Leader")
    .FreeModify(                               //Depending on what you are making, FreeModify might be replaced with SubscribeToAfterAllBuildEvent
    (data) =>                                  //data is assumed to be CardData
    {
        data.createScripts = new CardScript[]  //These scripts run when right before Events.OnCardDataCreated
        { 
            GiveUpgrade(),                     //By our definition, no argument will give a crown
            AddRandomHealth(-2,2),
            AddRandomDamage(-1,1),
            AddRandomCounter(-1,1)
        };
    })
);

assets.Add(CardCopy("TrueFinalBoss6", "muncherLeader")
    .WithCardType("Leader")
    .SetStats(8,5,5)
    .FreeModify(
    (data) =>
    {
        data.traits.Add(TStack("Draw", 1)); //Took a creative liberty here and made Frost Muncher draw a card on attack.

        data.createScripts = new CardScript[] 
        {
            GiveUpgrade(),
            AddRandomHealth(-1,3),
            AddRandomDamage(0,2),
            AddRandomCounter(-1,1)
        };
    })
);
```

The next issue is that our newly created leaders lack a `ScriptableCardImage`. 
This is usually not a problem as most cards do not have this (only leaders, Yuki, Bolgo, and Lil' Berry use this feature).
The issue is that the first three cards made have their scriptable image visible and their static image invisible.
This results in the picture below on tribe selection (Why the rightmost Needle has its main image is somewhat of a mystery).

---
<a href="url"><img src=https://github.com/user-attachments/assets/57360f00-87a7-4ebf-b1c4-2a8ac24a32c8 width="600" height="300"></a>

---

This is not a major issue, and the problem is resolved once you start the run.
The lack of card images is definitely unideal, so we will fix that.
Define the `FixImage` method as shown below.
Then, add the line `Events.OnEntityCreated += FixImage;` to your `Load` method and the line `Events.OnEntityCreated -= FixImage;` to your `Unload`. 

```C#
//Remember to hook this method onto Events.OnEntityCreated in the Load/Unload (see Tutorial 1 or the full code for more details).
private void FixImage(Entity entity)
{
    if (entity.display is Card card && !card.hasScriptableImage) //These cards should use the static image
    {
        card.mainImage.gameObject.SetActive(true);               //And this line turns them on
    }
}
```

## Inspect Flags

Another nice thing to give the class its identity is to mark inspected cards with their flag.
Oddly enough, the code to detect the tribe uses `References.classes` (which is not normally changed from mods) instead of the `AddressableLoader` (which holds the master copy of all data files).
The fix is simply patch `References.Classes` (note the uppercase) to use the AddressableLoader list instead (credits to Hopeful):

```C#
[HarmonyPatch(typeof(References), nameof(References.Classes), MethodType.Getter)]
static class FixClassesGetter
{
    static void Postfix(ref ClassData[] __result) => __result = AddressableLoader.GetGroup<ClassData>("ClassData").ToArray();
}
```

See [Tutorial 4](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-4:-Patching-Methods) for more information on patching.

## 2nd Practice Test

Now to set the draw tribe's leaders to the cards we just created.
Since we only have two leaders, we will add a random 3rd leader in order to not see duplicates.
Somewhere in the `SubscribeToAfterAllBuilder` of the `ClassDataBuilder`, add the following line

```C#
data.leaders = DataList<CardData>("needleLeader", "muncherLeader", "Leader1_heal_on_kill");
```

And with that, it is time to rebuild the solution and test the mod out.
Clicking the draw flag should give us our three leaders with slightly randomized stats.
Inspecting Needle and Frost Muncher will show the draw flag in the top-left corner.
Inspecting the Snowdweller leader will show the Snowdweller flag instead because tribes-specific cards in two or more tribes will default to the first tribe found (in this case, Snowdwellers).

---
> [!NOTE]
> <details><summary>Troubleshooting & Possible Errors</summary>
>
> <u>Crashes when clicking on the flag. Null reference error.</u><br>
> Check the usual cases of null errors when creating a card. 
> If you copied a vanilla leader to make your own, it will come with a ScriptableCardImage.
> Since we overridden the `createScripts`, the leader no longer runs the script necessary for its ScriptableCardImage.
> The fix is either to set the card's `scriptableImagePrefab` to `null` or rewrite the code so that we add to `createScripts` instead of replacing them.
> 
> </details>

---
<a href="url"><img src=https://github.com/user-attachments/assets/e5217768-7bec-4e6f-8e61-d0a6e08c1a2f width="600" height="300"></a>

---

## Creating Tribe-specific Cards and Charms

Not much needs to be said here; the procedure is very similar to that in Tutorials [2](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-2:-Making-Cards-and-Status-Effects) and [3](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-3:-Making-Charms-and-Keywords).
The only change is that you should not put tribe-specific cards and charms in other pools.
For cards, this is as easy as excluding the usual `AddPool` method. 
For charms, this requires excluding `AddPool` and `CreateCharm` methods because `CreateCharm` automatically adds the charm to the general charm pool.
Example code is listed in the drop-down below.

> [!NOTE]
> <details> <summary> <b> Example code for cards and charms </b> </summary>
>
> ```C#
> //In the CreateModAssets method
> assets.Add(CardCopy("Wrenchy", "superMuncher")
>     .WithTitle("Super Muncher")
>     .FreeModify(
>     (data) =>
>     {
>         data.traits.Add(TStack("Draw", 2));                 //WithTraits is not being used here because it would overwrite the other traits.
>     })
> );
> 
> assets.Add(new CardUpgradeDataBuilder(this)
>     .Create("CardUpgradeSuperDraw")                          //CreateCharm adds the charm to the general charm pool.
>     .WithType(CardUpgradeData.Type.Charm)                    //These two lines are used instead of CreateCharm.
>     .WithTitle("Quickdraw Charm")                            
>     .WithText($"Gain <keyword=draw> <2> and <keyword=zoomlin>") 
>     .WithImage("blueDraw.png")
>     .SetTraits(TStack("Draw",2), TStack("Consume",1))
>     .FreeModify(
>     (data) =>
>     {
>         TargetConstraintIsItem item = ScriptableObject.CreateInstance<TargetConstraintIsItem>();
>         item.name = "Is Item";
>         TargetConstraintHasTrait consume = ScriptableObject.CreateInstance<TargetConstraintHasTrait>();
>         consume.name = "Does Not Have Consume";
>         consume.trait = Get<TraitData>("Consume");
>         consume.not = true;
>         data.targetConstraints = new TargetConstraint[] {item, consume};
>     })
> );
> ```
>
> </details>

## Starting Inventory

Each tribe has a unique starting deck.
Ideally, that should be handled by `WithStartingInventory`, but when dealing with custom cards, you will have to use `SubscribeToAfterAllBuildEvent` instead.
To accomplish this, we require making an instance of the `Inventory` class first.
`Inventory` does derive from the `ScriptableObject` class, so we should use `ScriptableObject.CreateInstance` (else we bloat the debug log).
This class also contains a (usually empty) list of starting charms and a starting gold amount.
Just to test this functionality, we will add a critical charm to this list.

```C#
//Place inside of the SubscribeToAfterAllEvent for you tribe.
Inventory inventory = ScriptableObject.CreateInstance<Inventory>();
inventory.deck.list = DataList<CardData>("superMuncher", "SnowGlobe", "Sword", "Gearhammer", "Dart", "EnergyDart", "SunlightDrum", "Junkhead", "IceDice").ToList(); //Some odds and ends
inventory.upgrades.Add(TryGet<CardUpgradeData>("CardUpgradeCritical"));
data.startingInventory = inventory;
```
 
---
<a href="url"><img src=https://github.com/user-attachments/assets/d31727ce-ddc7-4841-9340-0d90c9a81fd3 width="600" height="300"></a>
---

## Reward Pools
It is time to add our own reward pools. 
Opening the `RewardPool` class, we see that there is not too much things here.
The `list` field is the cards/charms/modifiers that are in the pool, `copies` denote how many of each card is in the pool, and `type` tells the game what type of pool this is (so that events take from the correct pool).
There is a strange `enum` here that is never used anywhere (possibly a early implementation idea), so we will ignore it.
We also see that `RewardPool` derives from `ScriptableObject`, just like scripts and inventories.
Since we will make three reward pools, we will make a helper method to save some lines.

<a href="url"><img src=https://github.com/user-attachments/assets/4398b21b-afcd-44a1-a5e3-fa5d5cc694cf  width="600" height="300"></a>

```C#
//Helper Method
private RewardPool CreateRewardPool(string name, string type, DataFile[] list)
{
    RewardPool pool = ScriptableObject.CreateInstance<RewardPool>();
    pool.name = name;
    pool.type = type;            //The usual types are Units, Items, Charms, and Modifiers.
    pool.list = list.ToList();
    return pool;
}
```

```C#
//Place inside of the SubscribeToAfterAllEvent for you tribe.
RewardPool unitPool = CreateRewardPool("DrawUnitPool", "Units", DataList<CardData>( 
    "NakedGnome", "GuardianGnome", "Havok",
    "Gearhead", "Bear", "TheBaker",
    "Pimento", "Pootie", "Tusk",
    "Ditto", "Flash", "TinyTyko"));

RewardPool itemPool = CreateRewardPool("DrawItemPool", "Items", DataList<CardData>(
    "ShellShield", "StormbearSpirit", "PepperFlag", "SporePack", "Woodhead",
    "BeepopMask", "Dittostone", "Putty", "Dart", "SharkTooth",
    "Bumblebee", "Badoo", "Juicepot", "PomDispenser", "LuminShard",
    "Wrenchy", "Vimifier", "OhNo", "Madness", "Joob"));

RewardPool charmPool = CreateRewardPool("DrawCharmPool", "Charms", DataList<CardUpgradeData>(
    "CardUpgradeSuperDraw", "CardUpgradeTrash",
    "CardUpgradeInk", "CardUpgradeOverload",
    "CardUpgradeMime", "CardUpgradeShellBecomesSpice",
    "CardUpgradeAimless"));

data.rewardPools = new RewardPool[]
{
    unitPool,
    itemPool,
    charmPool,
    Extensions.GetRewardPool("GeneralUnitPool"),
    Extensions.GetRewardPool("GeneralItemPool"),
    Extensions.GetRewardPool("GeneralCharmPool"),
    Extensions.GetRewardPool("GeneralModifierPool"),
    Extensions.GetRewardPool("SnowUnitPool"),         //
    Extensions.GetRewardPool("SnowItemPool"),         //The snow pools are not Snowdwellers, there are general snow units/cards/charms.
    Extensions.GetRewardPool("SnowCharmPool"),        //
};
```

> [!NOTE]
> Forgetting the "GeneralModifierPool" will usually cause a crash at the creation of a new run due to a lack of sun bells to place at boss sites (unless you have your own custom modifier reward pool.

# Extras: Tribe Hut Display

## Adding Flags to the Tribe Hut Interior

The tribe hut is not a place that people frequent too much, but it does have the functionality to hold other class flags and descriptions.
Looking through the object browser suggests that the `TribeHutSequence` class is the function we want to modify.
It contains a list of flags that the seuqence tries to unlock in `SetupFlags()`.
We just want to apply a simple patch to the method that adds our tribe flag inside the hut.

```C#
//Tribe Hut Patch Part 1
[HarmonyPatch(typeof(TribeHutSequence), "SetupFlags")]
class PatchTribeHut
{
    static string TribeName = "Draw";
    static void Postfix(TribeHutSequence __instance)                                            //After it unlocks the base mods, it'll move on to ours.
    {
        GameObject gameObject = GameObject.Instantiate(__instance.flags[0].gameObject);         //Clone the Snowdweller flag
        gameObject.transform.SetParent(__instance.flags[0].gameObject.transform.parent, false); //Place it in the same group as the others
        TribeFlagDisplay flagDisplay = gameObject.GetComponent<TribeFlagDisplay>();       
        ClassData tribe = Tutorial5.instance.TryGet<ClassData>(TribeName);                      
        flagDisplay.flagSprite = tribe.flag;                                                    //Replace the flag with our tribe flag
        __instance.flags = __instance.flags.Append(flagDisplay).ToArray();                      //Add it the flag to the list to check
        flagDisplay.SetAvailable();                                                             //Set it available
        flagDisplay.SetUnlocked();                                                              //And unlocked

//See a future code block for the rest of the code...
```

So far, this code will make a clone of the Snowdweller flag, replace it with our tribe flag, then place it in the right spot.
However, there is still the issue that it will open up the Snowdweller display when we click on it.
This will be solved by disabling the listener method attached to our flag's button component, and adding our own that shows our tribe display.

## Creating a Tribe Hut Display

To make a new display, we need to first understand how one of these is set up.
Using the Unity Explorer, we can see how the GameObjects are organized.

---
<a href="url"><img src=https://github.com/user-attachments/assets/bc05f9b3-a1c2-4109-86aa-27e7d627ec1c width="500" height="400"></a>
<a href="url"><img src=https://github.com/user-attachments/assets/0ee07779-faf9-4fd8-a481-aca4bef29777  width="500" height="400"></a>

---

What to gather from the Unity Explorer is that
- The `TribeDisplaySequence` holds a reference to each tribe display, which it enables using its `Run` method.
- A display is composed of several images, handled separately by the child objects: Flag, Left, Right, Textbox, and Title Ribbon.
- Each object has a Unity component that we want to edit
  - SfxOneShot for the main object.
  - ImageSprite for the Flag, Left, and Right child object.
  - Image for the Textbox child object, and LocalizeStringEvent* for its Text (TMP) child.
  - Image for the Title Ribbon child object, and LocalizeStringEvent* for its Text (TMP) child.

(*) Most of the text in wildfrost uses localized strings. 
This allows the game to seamlessly change between languages with a few clicks in the settings.
To help ease the process of translations, these localized strings should be made during Load and not in a patch.
So, make the following method to hold any localized strings you may have.

```C#
public static string TribeTitleKey => GUID + ".TribeTitle";
public static string TribeDescKey => GUID + ".TribeDesc";

//Call this method in Load(). No event hooking needed.
private void CreateLocalizedStrings()
{
    StringTable uiText = LocalizationHelper.GetCollection("UI Text", SystemLanguage.English);
    uiText.SetString(TribeTitleKey, "The Collectors");                                       //Create the title
    uiText.SetString(TribeDescKey, "Needle and the Frost Muncher realized they both held a strong desire of consuming cards. " +
        "They banded together to form a new clan over this hobby. " +
        "\n\n" +
        "The tribe is an assortment of odds and ends that Needle found \"useful\". " +
        "There is a strange fixation with drawing cards.");                                         //Create the description.

}
```

This next code block will be long, but each individual line is simple.
Each line either tries to find an object we want to edit/clone or edits a field.

```C#
//Tribe Hut Patch Part 2

        TribeDisplaySequence sequence2 = GameObject.FindObjectOfType<TribeDisplaySequence>(true);   //TribeDisplaySequence sequence should be unique, so Find should find the right one.
        GameObject gameObject2 = GameObject.Instantiate(sequence2.displays[1].gameObject);          //Copy one of them (Shademancers)
        gameObject2.transform.SetParent(sequence2.displays[2].gameObject.transform.parent, false);  //Place the copy in the right place in the hieracrhy
        sequence2.tribeNames = sequence2.tribeNames.Append(TribeName).ToArray();                    //Add the name to the list
        sequence2.displays = sequence2.displays.Append(gameObject2).ToArray();                      //Add the display itself to the list

        //In case VS isn't recognizing Button, the class is from UnityEngine.UI.
        Button button = flagDisplay.GetComponentInChildren<Button>();                               //Find the button component on our flagDisplay
        button.onClick.SetPersistentListenerState(0, UnityEngine.Events.UnityEventCallState.Off);   //Deactivate the cloned listener (which opens the Snowdweller display)
        button.onClick.AddListener(() => { sequence2.Run(TribeName); });                            //Add our own listener that opens our display

        //(SfxOneShot)
        gameObject2.GetComponent<SfxOneshot>().eventRef = FMODUnity.RuntimeManager.PathToEventReference("event:/sfx/card/draw_multi"); //Shuffling noises

        //0: Flag (ImageSprite)
        gameObject2.transform.GetChild(0).GetComponent<ImageSprite>().SetSprite(tribe.flag);        //Set the sprite of the ImageSprite component to our tribe flag

        //1: Left (ImageSprite)
        Sprite needle = Tutorial5.instance.TryGet<CardData>("needleLeader").mainSprite;             //Find needle's sprite
        gameObject2.transform.GetChild(1).GetComponent<ImageSprite>().SetSprite(needle);            //and set it as the left image

        //2: Right (ImageSprite)
        Sprite muncher = Tutorial5.instance.TryGet<CardData>("muncherLeader").mainSprite;           //Find Frost Muncher's sprite
        gameObject2.transform.GetChild(2).GetComponent<ImageSprite>().SetSprite(muncher);           //and set it as the right image
        gameObject2.transform.GetChild(2).localScale *= 1.2f;                                       //and make it 20% bigger

        //3: Textbox (Image)
        gameObject2.transform.GetChild(3).GetComponent<Image>().color = new Color(0.12f, 0.47f, 0.57f); //Change the color of the textbox background

        //3-0: Text (LocalizeStringEvent)
        StringTable collection = LocalizationHelper.GetCollection("UI Text", SystemLanguage.English);   //Find a string table (in the desired language)
        gameObject2.transform.GetChild(3).GetChild(0).GetComponent<LocalizeStringEvent>().StringReference = collection.GetString(Tutorial5.TribeDescKey);
                                                                                                        //Set the string in the LocaliseStringEvent

        //4:Title Ribbon (Image)
        //4-0: Text (LocalizeStringEvent)
        gameObject2.transform.GetChild(4).GetChild(0).GetComponent<LocalizeStringEvent>().StringReference = collection.GetString(Tutorial5.TribeTitleKey);
                                                                                                        //Set the string in the LocaliseStringEvent

    }
}
```

And with that, we have a display!

---
<a href="url"><img src=https://github.com/user-attachments/assets/17b53d02-ed03-48b1-960d-c971dae8da8f width=600 height=500></a>

---

# Conclusion
We have gone through a detailed outline of how to make a tribe.
Though the process of making a tribe is long, everything should seem familiar by now, with the exception of the last two code blocks.
A thing to remember is that the builders do not define everything that you can do in modding; they are simply a starting point.
There are definitely gaps in the ClassDataBuilder that were not properly addressed (`ScriptableCardImages`, sprite randomization, `Character`).
These topics start to leave the scope of the builders and enter the world of Unity (from the wrong direction).
Feel free to tackle these topics on your own, but don't feel disheartened if they pose a challenge (they are left out for a reason).
The most important thing is that you feel that modding is a fun/rewarding experience!