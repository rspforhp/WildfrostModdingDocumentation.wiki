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

This tribe will be a mix of the mechanics from the base tribes. 
There will be a focus on drawing cards and aggression. 
To make things more interesting, the tribe will have a hand size of 3 cards, but start with both the bell of charge and bell of infinity.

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

## Helper Methods I
The helper methods from [Tutorial 2](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-2:-Making-Cards-and-Status-Effects) will be used again (`SStack` and `StatusCopy`).
To keep this tutorial from taking *ages* to make, we will define a copy method for cards and tribes, shown below.

```C#
private CardDataBuilder CardCopy(string oldName, string newName)
{
    CardData data = Get<CardData>(oldName).InstantiateKeepName();
    data.name = newName;
    CardDataBuilder builder = data.Edit<CardData, CardDataBuilder>();
    builder.Mod = this;
    return builder;
}

private ClassDataBuilder TribeCopy(string oldName, string newName)
{
    ClassData data = Get<ClassData>(oldName).InstantiateKeepName();
    data.name = newName;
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

## Minimal Tribe Test

Since we have `TribeCopy`, we can make a barebones tribe very quickly.
Something like this will give us a clunkmaster tribe with a unique flag.

```C#
//cards, cardUpgrades, statusEffects, bells, and tribes are initialized and declared somewhere outside of this method.
private void CreateModAssets()
{
    tribes.Add(TribeCopy("Clunk", "Draw")               //Snowdweller = "Basic", Shadmancer = "Magic"
        .WithFlag(ImagePath("DrawFlag.png").ToSprite()) //Loads your DrawFlag.png in your Images subfolder of your mod folder
        );

    preLoaded = true; //preLoaded is used to prevent reconstruction of the same builders on multiple load/unloads
}
```

**Sprite Info:** Flag sprites in the base game are 1115x1470. The game scales the flags automatically, so the dimension ratio is what's important. Tribe flag sprites are available on the [Wildfrost Wiki](https://wildfrostwiki.com/Tribes)
  
`WithFlag` will be the only method specific to `ClassDataBuilder` that we will use.
This is because most of the content of a tribe has to be built or takes several lines to construct.
So, most of the tribe code will happen in a `SubscribeAfterAllBuildEvent`.
`WithSelectSfxEvent` is another `ClassDataBuilder` method that could see use, but it only affects the sound effect when selecting the flag.
So, we will leave it as whatever the clunkmasters use.

Although the `ClassDataBuilder` builds our tribe and `AddAssets` loads it into the game, nothing in the game would bother finding it.
This is why we need to manually add (and remove) our tribe to tribe selection. 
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
![Screenshot 2024-08-05 231910](https://github.com/user-attachments/assets/d17154c3-168f-43cc-bad0-fa974078c3ee)
---