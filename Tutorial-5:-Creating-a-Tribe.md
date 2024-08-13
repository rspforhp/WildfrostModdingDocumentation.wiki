<sub>By Michael Coopman</sub>

## Tutorial Tribe : The Draw Tribe

Welcome welcome! This tutorial will teach you how to create a custom tribe in the game.
Making a custom tribe is a large undertaking, typically involving ~12 companions, ~20 items/clunkers, ~6 charms.
This tutorial will not go into detail about creating such objects, so it is recommended to have a good grasp on tutorials 0-3.
In addition, **we will assume you have publicized the assembly by now**.
There are some parts about cards and card upgrades that will be covered here as it pertains to tribes (i.e. leaders and reward pools).
In general, the hardest part of creating a tribe is the card design and the status effects.
So, the goal for this tutorial is to have a more comprehensive overview of `ClassData` and `ClassDataBuilder`.
Well, let's get started!

This tribe will be a mix of the three base tribes. 
There will be a focus on drawing cards.

---
<a href="url"><img src=https://github.com/user-attachments/assets/0092f239-a5c8-48d5-a996-de6e910b9dd2 height = "400" width = "300"></a>

---

## Setup

We will follow a setup similar to Tutorial 2 and 3.
The `Load` method will call a `CreateModAssets` method to make our builders.
Then, all of the builders will load their respective data into the game using the `AddAssets` method.
Our `AddAssets` method will load in five data files: `CardData`, `CardUpgradeData`, `StatusEffectData`, `GameModifierData`, and of course `ClassData`.
For your convenience, the method is provided below.
```C#
//Don't forget to define cards, cardUpgrades, statusEffects, bells, and tribes as class fields.
public override List<T> AddAssets<T, Y>()
{
    var typeName = typeof(Y).Name;
    switch (typeName)
    {
        case nameof(CardData):
            return cards.Cast<T>().ToList();
        case nameof(CardUpgradeData):
            return cardUpgrades.Cast<T>().ToList();
        case nameof(StatusEffectData):
            return statusEffects.Cast<T>().ToList();
        case nameof(GameModifierData):                //Game Modifiers take the form of bells, both sun and gloom.
            return bells.Cast<T>().ToList();
        case nameof(ClassData):                       //To avoid confusion with C# classes, tribes will be used to talk about an instance of ClassData.
            return tribes.Cast<T>().ToList();
        default:
            return null;
    }
}
```

### Helper Methods I
The helper methods from [Tutorial 2](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-2:-Making-Cards-and-Status-Effects) will be used again (`TryGet`, `TStack`, `SStack` and `StatusCopy`).
To keep this tutorial from taking *ages* to make, we will define a copy method for cards and tribes, shown below.

```C#
private CardDataBuilder CardCopy(string oldName, string newName)
{
    CardData data = TryGet<CardData>(oldName).InstantiateKeepName();
    data.name = GUID + "." + newName;
    CardDataBuilder builder = data.Edit<CardData, CardDataBuilder>();
    builder.Mod = this;
    return builder;
}

private ClassDataBuilder TribeCopy(string oldName, string newName)
{
    ClassData data = TryGet<ClassData>(oldName).InstantiateKeepName();
    data.name = GUID + "." + newName;
    ClassDataBuilder builder = data.Edit<ClassData, ClassDataBuilder>();
    builder.Mod = this;
    return builder;
}
```

Since there are a lot of overlapping lines in these copy methods, you may be wondering why not just make a generic `DataCopy<T,Y>` method.
The answer is that `Edit` is also a generic method, and that will make the compiler confused (at least in my version).
Since we are making only one tribe, the method `TribeCopy` is a bit overkill, but it not harmful.

The next method is one used for unloading.
Whenever a mod unloads, all `DataFile` instances are erased from the game; however, their spot in arrays and lists are never scrubbed.
This leaves many `null` references in a couple places, so we will use `RemoveNulls` to clean arrays whenever we unload.
If we were adding cards/charms to base game reward pools, it is recommended to remove the nulls in those reward pools after unloading.

```C#
internal T[] RemoveNulls<T>(T[] data) where T : DataFile
{
    List<T> list = data.ToList();
    list.RemoveAll(x => x == null || x.ModAdded == this);
    return list.ToArray();
}
```

Finally, a tribe involves making many lists of `DataFile`'s with each one using `Get`/`TryGet` multiple times.
So, `DataList` is made to make the code look as clean and readable as possible.

```C#
private T[] DataList<T>(params string[] names) where T : DataFile => names.Select((s) => TryGet<T>(s)).ToArray();
```

## Minimal Tribe Test

Since we have `TribeCopy`, we can make a barebones tribe very quickly.
Something like this will give us a clunkmaster tribe with a unique flag.

```C#
//cards, cardUpgrades, statusEffects, bells, and tribes are initialized and declared somewhere outside of this method.
private void CreateModAssets()
{
    tribes.Add(TribeCopy("Clunk", "Draw")                   //Snowdweller = "Basic", Shadmancer = "Magic"
        .WithFlag("Images/DrawFlag.png")                    //Loads your DrawFlag.png in your Images subfolder of your mod folder
        .WithSelectSfxEvent(FMODUnity.RuntimeManager.PathToEventReference("event:/sfx/card/draw_multi"))    //Shuffling sound
                                                            //The above line may need one of the FMOD references
        );

    preLoaded = true; //preLoaded is used to prevent reconstruction of the same builders on multiple load/unloads
}
```

**Sprite Info:** Flag sprites in the base game are 1115x1470. The game scales the flags automatically, so the dimension ratio is what's important. Tribe flag sprites are available on the [Wildfrost Wiki](https://wildfrostwiki.com/Tribes)
  
`WithFlag` and `WithSelectSfxEvent` will be the only method specific to `ClassDataBuilder` that we will use.
This is because most of the content of a tribe has to be built or takes several lines to construct.
So, most of the tribe code will happen in a `SubscribeAfterAllBuildEvent`.
`WithFlag` determines the flag of the tribe.
Unlike the similar sprite methods in `CardDataBuilder` and `CardUpgradeDataBuilder`, `WithFlag` does not start in the Images subfolder, which is why the string argument includes it.
`WithSelectSfxEvent` determines the sound made when selecting the tribe. 
A list of the possible sfx options can be found in the [references](https://wildfrost.jakobt.dev/#sfx).

Although the `ClassDataBuilder` builds our tribe and `AddAssets` loads it into the game, nothing in the game would bother finding it.
This is why we need to manually add (and remove) our tribe to the tribe selection. 
The code will be a part of the `Load` and `Unload` methods, shown below.

## Adding Tribes to Tribe Selection

```C#
public override void Load()
{
        if (!preLoaded) { CreateModAssets(); }
        base.Load();
        GameMode gameMode = Get<GameMode>("GameModeNormal"); //GameModeNormal is the standard game mode. 
        gameMode.classes = gameMode.classes.Append(Get<ClassData>("Draw")).ToArray();
}

public override void Unload()
{
        base.Unload();

        GameMode gameMode = Get<GameMode>("GameModeNormal");
        gameMode.classes = RemoveNulls(gameMode.classes); //Without this, a non-restarted game would crash on tribe selection
}
```

## Initial Test
Build your solution and run the game.
You should be able to see a 4th flag on the tribe selection scene.
The class currently acts like clunkmaster, so there is no point trying a run yet.

---
<a href="url"><img src=https://github.com/user-attachments/assets/d17154c3-168f-43cc-bad0-fa974078c3ee width = "600" height = "300"></a>

---

## CharacterPrefabs

Now that we managed to get the tribe displayed in the game, the next order of business is distinguishing it from the other tribes.
The first way is to change its character name.
The CharacterPrefab is a template that holds all of the non-inventory data for the tribe.
This ends up being `References.Player` when the game begins.
There are things that could be changed here, such as hand size and companion limit, but we will settle on just changing the name.

```C#
tribes.Add(TribeCopy("Clunk", "Draw")
    .WithFlag("Images/DrawFlag.png")
    .WithSelectSfxEvent(FMODUnity.RuntimeManager.PathToEventReference("event:/sfx/card/draw_multi"))
    .SubscribeToAfterAllBuildEvent(   //New lines start here
    (data) =>                         //Other tutorials typically write out delegate here, this is the condensed notation (data is assumed to be ClassData)
    {
        GameObject gameObject = data.characterPrefab.gameObject.InstantiateKeepName();   //Copy the previous prefab
        UnityEngine.Object.DontDestroyOnLoad(gameObject);                                //GameObject may be destroyed if their scene is unloaded. This ensures that will never happen to our gameObject
        gameObject.name = "Player (Tutorial.Draw)";                                      //For comparison, the clunkmaster character is named "Player (Clunk)"
        data.characterPrefab = gameObject.GetComponent<Character>();                     //Set the characterPrefab to our new prefab
    })
);
```

An interesting note is that `Character` extends the `MonoBehaviour` class.
This means that `Character` is a component and cannot exist without being attached to a Unity game object.
So, if you plan on making a `Character` from scratch, make sure you make a gameObject first and attach a `Character` component with `AddComponent<Character>()`.

## Leaders

Making leaders for a tribe works similarly with other cards: use `CardDataBuilder` and set the card type to "Leader".
They do have 
- leaders come with slightly randomized stats (createScripts)
- leaders are assumed to have randomized appearances (ScriptableImages)

The first is just a matter of figuring out what are the usual scripts found on leader and mimicking them.
Inspecting their data with Another Console Mod / Unity Explorer Mod, we can get an idea of what is required.
All leaders have a script that gives a crown, a script to determine their appearance, and three other scripts affecting stat randomization.
This tutorial will not delve into randomized appearances and presets, so we are want the four other scripts.
As these will be placed on every leader we make, we should make some helper methods to save some lines

### Helper Methods II
```C#
private CardScript GiveUpgrade(string name = "Crown") //Give a crown
{
    CardScriptGiveUpgrade script = ScriptableObject.CreateInstance<CardScriptGiveUpgrade>(); //This is the standard way of creating a ScriptableObject
    script.name = $"Give {name}";                               //Name only appears in the Unity Inspector. It has no other relevance beyond that.
    script.upgradeData = Get<CardUpgradeData>(name);
    return script;
}

private CardScript AddRandomHealth(int min, int max) //Boost health by a random amount
{
    CardScriptAddRandomHealth health = ScriptableObject.CreateInstance<CardScriptAddRandomHealth>();
    health.name = "Random Health";
    health.healthRange = new Vector2Int(min,max);
    return health;
}

private CardScript AddRandomDamage(int min, int max) //Boost damage by a ranom amount
{
    CardScriptAddRandomDamage damage = ScriptableObject.CreateInstance<CardScriptAddRandomDamage>();
    damage.name = "Give Damage";
    damage.damageRange = new Vector2Int(min, max);
    return damage;
}

private CardScript AddRandomCounter(int min, int max) //Increase counter by a random amount
{
    CardScriptAddRandomCounter counter = ScriptableObject.CreateInstance<CardScriptAddRandomCounter>();
    counter.name = "Give Counter";
    counter.counterRange = new Vector2Int(min, max);
    return counter;
}
``` 

With all of this in mind, we will clone Needle and the Frost Muncher and edit their copies into leaders. The code should be short work given knowledge above and from past tutorials.

```C#
cards.Add(CardCopy("Ruckus", "needleLeader")
    .WithCardType("Leader")
    .FreeModify(                               //Depending on what you are making, FreeModify might be replaced with SubscribeToAfterAllBuildEvent
    (data) =>                                  //data is assumed to be CradData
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

cards.Add(CardCopy("TrueFinalBoss6", "muncherLeader")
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

The next issue is that these leaders do not use a `ScriptableCardImage`. 
This is usually not a problem as most cards do not have this (only leaders, Yuki, Bolgo, and Lil' Berry use this feature).
The issue is that the first three cards made have their scriptable image visible and their static image invisible.
This results in the pictures like the one below on tribe selection (Why the rightmost Needle has its main image is somewhat of a mystery).

---
<a href="url"><img src=https://github.com/user-attachments/assets/57360f00-87a7-4ebf-b1c4-2a8ac24a32c8 width="600" height="300"></a>

---

This is not a major issue and the problem is resolved once you start the run, but it would b best to fix that.
A simple solution is to attach the following method to `Events.OnEntityCreated`.

```C#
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
    static ClassData[] Postfix() => AddressableLoader.GetGroup<ClassData>("ClassData").ToArray();
}
```

See [Tutorial 4](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-4:-Patching-Methods) for more information on patching.

## 2nd Practice Test

Now to set the draw tribe's leaders to the ones we have.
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
<a href="url"><img src=https://github.com/user-attachments/assets/e5217768-7bec-4e6f-8e61-d0a6e08c1a2f width="600" height="300"></a>

---