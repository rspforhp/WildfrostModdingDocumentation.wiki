Hello modders! In this tutorial, we will finally make a card. Actually, we will make two (shown below). We will make a Companion that summons a card on deploy, and a card that triggers whenever its summoner attacks. Note that the two status effects do not quite exist in the game, so we will have to improvise. Like last time, the complete code can be found [here](https://github.com/mhcdc9/WildfrostModTutorials/tree/master) So, let's get started.

***
![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/a6aab89e-a499-42f0-93d1-31f6a4ba4350)
![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/239117eb-cf58-4831-8777-5b99ce4fffca)
***

# Initial Setup

Instead of continuing from the previous tutorial, I will start with a project similar to the end of the [basic project setup](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Basic-project-setup). Then, add the following lines:

```C#
private List<CardDataBuilder> cards;
private List<StatusEffectDataBuilder> statusEffects;
private bool preLoaded = false;

private void CreateModAssets()
{
    statusEffects = new List<StatusEffectDataBuilder>();

    //Code for status effects

    cards = new List<CardDataBuilder>();

    //Code for cards

    preLoaded = true;
}
protected override void Load()
{
    if(!preLoaded) { CreateModAssets(); } //The if statement is a flourish really. It makes the 2nd load of Load-Unload-Load faster.
    base.Load();
}

protected override void Unload()
{
    base.Unload();
}

public override List<T> AddAssets<T, Y>() //This method is called 6-7 times in base.Load() for each Builder. Can you name them all?
{
    var typeName = typeof(Y).Name;
    switch(typeName)
    {
        case nameof(CardData):
            return cards.Cast<T>().ToList();
        case nameof(StatusEffectData):
            return statusEffects.Cast<T>().ToList();
        default:
            return null;
    }
}
```

These lines will not change too much from mod to mod, so it's a good template. You may ask why I am using this `preLoaded` nonsense when I could just put all of the code of `CreateModAssets()` into the constructor. Well, an instance of the class is created when the game boots up, regardless of whether the mod is turned on or not. For a large mod, it would be rather rude to initialize a large amount of data that goes unused for the current session. (Also, errors in the constructor turns off all other mods).

Anyway, we will use the CardDataBuilder and the StatusEffectBuilder in this tutorial. The [Builder](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Builders) page contains info on them if you want to familiarize yourself with their methods.

# CardData and CardDataBuilder

We will ignore the fact that these two cards have status effects. For now, we want to just input everything but that. It should look like this:

```C#
//Code for cards
cards.Add(
    new CardDataBuilder(this).CreateUnit("shadeSerpent", "Shade Serpent")
    .SetSprites("ShadeSerpent.png", "ShadeSerpent BG.png")
    .SetStats(8,1,3)
    .WithCardType("Friendly")
    .WithFlavour("I don't have an ability yet :/")
    .AddPool("MagicUnitPool")
    );

cards.Add(
    new CardDataBuilder(this).CreateUnit("shadeSnake", "Shade Snake")
    .SetSprites("ShadeSnake.png", "ShadeSnake BG.png")
    .SetStats(4, 3, 0)
    .WithCardType("Summoned")
    .WithFlavour("Hissssssssss")
    );
```

## Sprite Stuff

Every card has a background image and a main sprite in front of that. The card frame is determined by the `CardType`, so do not worry about that. To get the offset on the main sprite just right, pad the image dimensions so that it is 641x1072 pixels. That is the dimension of the card frame. Background images have dimensions 579x987 pixels. Include all images in an "Images" folder located in the same folder as your .dll file, like so (config.cfg appears if you ran your mod once before).

***

![Tutorial2-2](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/51a68750-ce3b-4c9e-954d-e0222511d542)

*** 

## Card Test
Let's see if the cards work as is. Build your project, place the .dll and the images (check spelling!) in the right places, and run the game. With your mod loaded, you should see an undiscovered Shade Serpent at the bottom of your journal. (At the time of writing this, shades do not appear in the journal. Poor Shade Snake.) Go into a battle and use the command prompt (another console mod) to gain your cards immediately to see them.

***

![Tutorial2-4 Command Prompt](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/9935aa92-67c8-4d17-994c-9cde0a111ca6)
![Tutorial2-5 Snek](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/e6e111e5-a91c-48d8-89bb-8a5e4504f6b4)

***

Notice that the `GUID` has been prefixed on both names. So, internally Shade Serpent is `mhcdc9.wildfrost.tutorial.shadeSerpent` instead of `shadeSerpent`. Not remembering this may cause null reference errors down the line.

Once you had your fun, close the game and return to Visual Studio. It's time to make status effects.

# StatusEffectData and StatusEffectDataBuilder

Status effects can be placed on cards in two ways: `attackEffects` (the status effect will be applied to the target) or `startWithEffects` (the status effect is on your card already). For units, the overwhelming majority of unit effects are `startWithEffects`, even ones that clearly apply status effects to targets (e.g. Snobble uses a `startWithEffect`). `attackEffects` are commonly used for item cards or for applying simple statuses like snow, shroom, etc. For our purposes, both of our cards clearly have a `startWithEffect`, so that's what we will be focusing on. The act of creating status effects changes based on what is available in the vanilla game. 

## Helper Methods
Before we make the effects, we should make useful helper methods. The following lines are useful for shortening the code and making it look nice. `SStack` makes a `StatusEffectStack` with significantly less characters. The `StatusCopy` does all the set-up for a `StatusEffectBuilder` of an existing class. These two functions are unrelated to each other.

```C#
 private CardData.StatusEffectStacks SStack(string name, int amount) => new CardData.StatusEffectStacks(Get<StatusEffectData>(name), amount);

 private StatusEffectDataBuilder StatusCopy(string oldName, string newName)
 {
     StatusEffectData data = Get<StatusEffectData>(oldName).InstantiateKeepName();
     data.name = newName;
     StatusEffectDataBuilder builder = data.Edit<StatusEffectData,StatusEffectDataBuilder>();
     builder.Mod = this;
     return builder;
 }
```

## Existing Status Effects

Use `SStack` directly. As an example, let's temporarily add Mimik's effect to Shade Snake:

```C#
new CardDataBuilder(this).CreateUnit("shadeSnake", "Shade Snake")
.SetSprites("ShadeSnake.png", "ShadeSnake BG.png")
.SetStats(4, 3, 0)
.WithCardType("Summoned")
.WithFlavour("Hissssssssss") //Should not show up anymore.
.SetStartWithEffect(SStack("Trigger When Ally In Row Attacks",1)) //New line
```

## Status Effect Similar to an Existing One

Don't reinvent the wheel. If there is a similar enough effect, we can copy and modify it. Our Shade Serpent's effect is very similar to a Shademancer leader's: "When deployed, summon Fallow". Looking at the Unity explorer/[references](https://wildfrost.jakobt.dev/#effects), we see that the effect is named "When Deployed Summon Fallow", and it has the internal effect "Instant Summon Fallow". This internal effect then has an internal effect called "Summon Fallow". Sigh. So, we are actually modifying three status effects here. The good new is we only have to change one variable for each of these effects.
Starting with "Summon Fallow", we create "Summon Shade Snake":

```C#
//Status 0: Summon Shade Snake
statusEffects.Add(
    StatusCopy("Summon Fallow", "Summon Shade Snake")
    .SubscribeToAfterAllBuildEvent(delegate (StatusEffectData data)
    {
        ((StatusEffectSummon)data).summonCard = Get<CardData>("shadeSnake"); //If you peek at how Get is implemented, you will see that Get prefixes the input string with the GUID. 
            //If that fails, then it uses no GUID-prefixing.
            //Alternatively, I could've put Get<CardData>("mhcdc9.wildfrost.tutorial.shadeSnake") or Get<CardData>(Extensions.PrefixGUID("shadeSnake",this))
    })
    );
Debug.Log("[Tutorial] Summon Shade Snake Added.");
```

Interestingly, the two cards and four effects each reference each other, which makes fully defining cards/effects one at a time difficult. The `SubscribeToAfterAllBuildEvent` is for situations like this. The event occurs after all of your mod assets are loaded in, so it would be the best time to perform references of other modded pieces. We do the same with the next two effects.

```C#
//Status 1: Instant Summon Shade Snake
statusEffects.Add(
    StatusCopy("Instant Summon Fallow", "Instant Summon Shade Snake")
    .SubscribeToAfterAllBuildEvent(delegate (StatusEffectData data)
    {
        ((StatusEffectInstantSummon)data).targetSummon = Get<StatusEffectData>("Summon Shade Snake") as StatusEffectSummon;
    })
    );
Debug.Log("[Tutorial] Instant Summon Shade Snake Added.");

//Status 2: Summon Snake On Deploy
statusEffects.Add(
    StatusCopy("When Deployed Summon Wowee", "When Deployed Summon Shade Snake")
    .WithText("When deployed, summon {0}")
    .WithTextInsert("<card=mhcdc9.wildfrost.tutorial.shadeSnake>")
    .SubscribeToAfterAllBuildEvent(delegate (StatusEffectData data)
    {
        ((StatusEffectApplyXWhenDeployed)data).effectToApply = Get<StatusEffectData>("Instant Summon Shade Snake");
    })
    );
Debug.Log("[Tutorial] Summon Shade Snake When Deployed Added.");
```

Finally, let's update Shade Serpent with its effect. This is effectively replacing `WithFlavor` with the `SubscribeToAfterAllBuildEvent` method. Afterwards, rebuild and run to see what happens. By this point, the Shade Serpent should be fully implemented and you can test its effects in-game (if you are currently in a battle with a Shade Serpent, the change will not affect the current card. So either gain a new serpent or start a new run). We used quite a bit of `Get`'s since our last build, and a misspelling in any of them will cause a null reference error. If there is a null reference error, it is likely due to that. Use `Debug.Log()` and the Unity Explorer from [Tutorial 0](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorials) for debugging.

```C#
new CardDataBuilder(this).CreateUnit("shadeSerpent", "Shade Serpent")
.SetSprites("ShadeSerpent.png", "ShadeSerpent BG.png")
.SetStats(8,1,3)
.WithCardType("Friendly")
.AddPool("MagicUnitPool") //Shademancers
.SubscribeToAfterAllBuildEvent(delegate (CardData data)
{
    data.startWithEffects = new CardData.StatusEffectStacks[1]
    {
        SStack("When Deployed Summon Shade Snake", 1)
    };
})
```

***

<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/4608a1f2-1ac1-4020-a668-8ce6eb06139a" align="center" height="400" width="500" ></a>

***

## New StatusEffect: New Class

Sometimes, it is necessary to make a new `StatusEffect` class. Even in this case, it is useful to know what came before. No doubt you have seen the similarity between Mimik's effect and Shade Snake's. The only differences is that we want our card to ignore the row condition but require a specific ally instead. We should look at what makes Mimik's effect work then.

Through the [references](https://wildfrost.jakobt.dev/#effects), Mimik's effect is an instance of the `StatusEffectTriggerWhenAllyAttacks` class. Peeking at the code in the object browser gives us some understanding of it. Whenever a hit (`RunHitEvent`) is performed, the effect checks if the hit represents an ally attacking. Then, the target (Mimik) triggers during the `OnCardPlayed` event. The bool `allyInRow` adds the condition that the attacking ally is in the row. The bool `againstTarget` makes it so the target attacks whatever the ally attacks (note that Puffball also uses this class). If we make a subclass of this one, all we need to do is change `allyInRow` to `false` and override `HasRunEvent`. Unfortunately, `allyInRow` is a private variable, so, we cannot change it from the outside without doing some assembly stripping (see the advanced part of Basic Project Setup). Though we could make a carbon copy of the entire class but set that variable to public, that generally sounds like bad practice. In order to keep the tutorial basic Shade Snake to only trigger when a Shade Serpent attacks in the row. The code then becomes rather simple:

```C#
public class StatusEffectTriggerWhenCertainAllyAttacks : StatusEffectTriggerWhenAllyAttacks
{
    //Cannot change allyInRow or againstTarget without some publicizing. Shade Snake is sad :(
    //If you have done the assembly stripping part, feel free to change those variables so that ShadeSnake can rise to its true potential.

    public CardData ally;

    public override bool RunHitEvent(Hit hit)
    {
        Debug.Log(hit.attacker?.name);
        if (hit.attacker?.name == ally.name)
        {
            return base.RunHitEvent(hit);
        }
        return false;
    }
}
```

The `Hit` class is used to describe most interactions between units (e.g. healing is a hit) or communication from the game to a unit (e.g. counting down is a hit). So, it is common for hit to have `null` as an attacker. Finally, we make create the last `StatusEffectData`, and attach it to Shade Snake:

```C#
//Status 3: Trigger When Shade Serpent In Row Attacks
statusEffects.Add(
    new StatusEffectDataBuilder(this)
    .Create<StatusEffectTriggerWhenCertainAllyAttacks>("Trigger When Shade Serpent In Row Attacks")
    .WithCanBeBoosted(false)
    .WithText("Trigger when {0} in row attacks")
    .WithTextInsert("<card=mhcdc9.wildfrost.tutorial.shadeSerpent>") //You must put the GUID in some way here. $"<card={Extensions.PrefixGUID("shadeSerpent",this)}>" works as well here.
    .WithType("") //Type is typically used for SFX/VFX when applying the status effect. Some other effects also check type. "" gives no effect. 
    .FreeModify(
        delegate(StatusEffectData data)
        {
            data.isReaction = true;
            data.stackable = false;
        })
    .SubscribeToAfterAllBuildEvent(
        delegate(StatusEffectData data)
        {
            ((StatusEffectTriggerWhenCertainAllyAttacks)data).ally = Get<CardData>("shadeSerpent");
        })
    );
Debug.Log("[Tutorial] Trigger When Shade Serpent In Row Added.");


cards = new List<CardDataBuilder>();

//Card 0: Shade Snake
cards.Add(
    new CardDataBuilder(this).CreateUnit("shadeSnake", "Shade Snake")
    .SetSprites("ShadeSnake.png", "ShadeSnake BG.png")
    .SetStats(4, 3, 0)
    .WithCardType("Summoned")
    .WithFlavour("Hissssssssss") //Should not show up anymore.
    //.SetStartWithEffect(SStack("Trigger When Ally In Row Attacks",1))
    .SubscribeToAfterAllBuildEvent(delegate (CardData data) //New
    {
        data.startWithEffects = new CardData.StatusEffectStacks[1]
        {
            SStack("Trigger When Shade Serpent In Row Attacks",1)
        };
    })
    );
```

Rebuilding and playing should get us the working cards. Errors encountered are typically null references, so double-check spelling and verify that all useful variables are defined. Have fun!

***

![Tutorial2-8 Snakemancer](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/2049847a-24eb-4bb4-8761-1596c089fe0f)

***

Addendum: This tutorial misses a key aspect of modding and coding in general: the joy ~~torture~~ of debugging code. When working on your own mod, you will inevitably encounter errors. They will usually be null reference errors, and they will be as mysterious as possible. Don't fret, look closely at your code, and use the unity explorer if applicable. In a lot of cases, the errors are caused by the dumbest of slip-ups. That's ok, it happens to everyone (for this tutorial, most errors were caused by spelling mistakes or forgetting to define a variable. rather than a logical error or forgetting).