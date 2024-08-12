<sup>By Michael Coopman</sup>
# Overview
Hello modders! In this tutorial, we will finally make a card. Actually, we will make two (shown below). We will make a Companion that summons a card on deploy, and a card that triggers whenever its summoner attacks. Note that the two status effects do not quite exist in the game, so we will have to improvise. Like last time, the complete code can be found [here](https://github.com/mhcdc9/WildfrostModTutorials/tree/master) So, let's get started.

***
![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/a6aab89e-a499-42f0-93d1-31f6a4ba4350)
![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/239117eb-cf58-4831-8777-5b99ce4fffca)
***

# Initial Setup

Instead of continuing from the previous tutorial, I will start with a project similar to the end of the [basic project setup](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Basic-project-setup). Then, add the following lines:

```C#
private List<CardDataBuilder> cards;                 //The list of custom CardData(Builder)
private List<StatusEffectDataBuilder> statusEffects; //The list of custom StatusEffectData(Builder)
private bool preLoaded = false;                      //Used to prevent redundantly reconstructing our data. Not truly necessary.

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
    base.Load();                          //Actual loading
}

protected override void Unload()
{
    base.Unload();
}

public override List<T> AddAssets<T, Y>()           //This method is called 6-7 times in base.Load() for each Builder. Can you name them all?
{
    var typeName = typeof(Y).Name;
    switch(typeName)                                //Checks what the current builder is
    {
        case nameof(CardData): 
            return cards.Cast<T>().ToList();         //Loads our cards
        case nameof(StatusEffectData):
            return statusEffects.Cast<T>().ToList(); //Loads our status effects
        default:
            return null;
    }
}
```

These lines will not change too much from mod to mod, so it's a good template. You may ask why I am using this `preLoaded` nonsense when I could just put all of the code of `CreateModAssets()` into the constructor. Well, an instance of the class is created when the game boots up, regardless of whether the mod is turned on or not. For a large mod, it would be rather rude to initialize a large amount of data that goes unused for the current session. (Also, errors in the constructor turn off all other mods).

Anyway, we will use the CardDataBuilder and the StatusEffectBuilder in this tutorial. The [Builder](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Builders) page contains info on them if you want to familiarize yourself with their methods.

# CardData and CardDataBuilder

We will ignore the fact that these two cards have status effects. For now, we want to just input everything but that. It should look like this:

```C#
//Code for cards
cards.Add(
    new CardDataBuilder(this).CreateUnit("shadeSerpent", "Shade Serpent") //Internally the card's name will be "[GUID].shadeSerpent". In-game, it will be "Shade Serpent".
    .SetSprites("ShadeSerpent.png", "ShadeSerpent BG.png")                //See below.
    .SetStats(8,1,3)                                                      //Shade Serpent will have 8 health, 1 attack, and a 3-counter.
    .WithCardType("Friendly")                                             //All companions are "Friendly". Also, this line is not necessary since CreateUnit already sets the cardType to "Friendly".
    .WithFlavour("I don't have an ability yet :/")
    .AddPool("MagicUnitPool")                                             //This puts Shade Serpent in the Shademancer pools. Other choices were "GeneralUnitPool", "SnowUnitPool", "BasicUnitPool", and "ClunkUnitPool".
    );

cards.Add(
    new CardDataBuilder(this).CreateUnit("shadeSnake", "Shade Snake")
    .SetSprites("ShadeSnake.png", "ShadeSnake BG.png")
    .SetStats(4, 3, 0)                                                   //Shade Snake has 4 health, 3 attack, and no timer.
    .WithCardType("Summoned")                                            //All summons are "Summoned". This line is necessary.
    .WithFlavour("Hissssssssss")
    );
```

## Sprite Stuff

Every card has a background image and a main sprite in front of that. The card frame is determined by the `CardType`, so do not worry about that. As far as I am aware, both sprites will scale by width to the correct size. For best results, the main sprite dimensions should be a similar ratio as 641x1072 (this is the dimensions of the card frame). This will usually mean you need to pad the image on the bottom. Background images have dimensions 579x987 pixels or a similar ratio. Include all images in an "Images" folder located in the same folder as your .dll file, like so (config.cfg appears if you ran your mod once before).

***

![Tutorial2-2](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/51a68750-ce3b-4c9e-954d-e0222511d542)

*** 

## Card Test
Let's see if the cards work as is. Build your project, place the .dll and the images (check spelling!) in the right places, and run the game. With your mod loaded, you should see an undiscovered Shade Serpent at the bottom of your journal. (At the time of writing this, shades do not appear in the journal. Poor Shade Snake.) Go into a battle and use the command prompt (another console mod) to gain your cards immediately to see them.

***

<details><summary>Troubleshooting (possible errors)</summary>

<u>The game crashes on load or whenever I load the mod. It is a null reference error</u><br>
If the error message mentions `CreateModAssets()`, check your spelling for the arguments in `WithCardType(string cardType)` and `AddPool(string poolName)`. 

<u>The sprite for the cards do not show up</u><br>
Check your spelling for the arguments in `SetSprites(string mainSprite, string backgroundSprite)` and that the strings include the images' file extension. 
Also make sure that your sprites are located in the correct folder (refer to the Sprite Stuff section above).

<u>The cards do not appear on the console command auto-complete</u><br>
Your cards are not loaded. Check to see if you added your cards to the list of `cards` defined in an earlier code block.


</details>

***

![Tutorial2-4 Command Prompt](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/9935aa92-67c8-4d17-994c-9cde0a111ca6)
![Tutorial2-5 Snek](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/e6e111e5-a91c-48d8-89bb-8a5e4504f6b4)

***

Notice that the `GUID` has been prefixed on both names. So, internally Shade Serpent is `mhcdc9.wildfrost.tutorial.shadeSerpent` instead of `shadeSerpent`. Not remembering this may cause null reference errors down the line.

Once you had your fun, close the game and return to Visual Studio. It's time to make status effects.

# StatusEffectData and StatusEffectDataBuilder

Status effects can be placed on cards in two ways: `attackEffects` (the status effect will be applied to the target) or `startWithEffects` (the status effect is on your card already). For units, the overwhelming majority of unit effects are `startWithEffects`, even ones that clearly apply status effects to targets (e.g. Snobble uses a `startWithEffect`). `attackEffects` are commonly used for item cards or for applying simple statuses like snow, shroom, etc. For our purposes, both of our cards clearly have a `startWithEffect`, so that's what we will be focusing on. The act of creating status effects changes based on what is available in the vanilla game. 

## Helper Methods
Before we make the effects, we should make useful helper methods. The following lines are useful for shortening the code and making it look nice. 
`TryGet<T>` is a more modified version of the `Get<T>`, a method from the modding API that lets you pull cards, status effect, etc. 
There are two major distinction from `Get<T>`.
The first is that any StatusEffectData class can used as `T` and it will work and automatically cast the status effect to that class.
This is a nice quality of life imporvement.
The second distinction is that if you misspell the name in `TryGet<T>`, the game would throw an error that blocks the screen.
This is great for debugging, and in almost all cases, better than simply returning null (there will not be a case in these tutorials where `Get` would be better).
For `Get<T>`, you will run into problems if you place , but for `TryGet<T>` 
`SStack` makes a `StatusEffectStack` with significantly less characters. The `StatusCopy` does all the set-up for a `StatusEffectBuilder` of an existing class. These two functions are unrelated to each other.

```C#
private T TryGet<T>(string name) where T : DataFile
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

private CardData.StatusEffectStacks SStack(string name, int amount) => new CardData.StatusEffectStacks(Get<StatusEffectData>(name), amount);
//See above

//Note: you need to add the reference DeadExtensions.dll in order to use InstantiateKeepName(). 
private StatusEffectDataBuilder StatusCopy(string oldName, string newName)
{
    StatusEffectData data = TryGet<StatusEffectData>(oldName).InstantiateKeepName();        //Copy the old status effect
    data.name = newName;                                                                    //Change the name
    data.ModAdded = this;
    StatusEffectDataBuilder builder = data.Edit<StatusEffectData,StatusEffectDataBuilder>() //Surround the new effect with a builder
        .FreeModify((_data) => { _data.ModAdded = null; });                                
    return builder;                                                                         //Return the builder
}
```

## Existing Status Effects

Use `SStack` directly. As an example, let's temporarily add Mimik's effect to Shade Snake:

```C#
new CardDataBuilder(this).CreateUnit("shadeSnake", "Shade Snake")
.SetSprites("ShadeSnake.png", "ShadeSnake BG.png")
.SetStats(4, 3, 0)
.WithCardType("Summoned")
.WithFlavour("Hissssssssss")                                      //Should not show up anymore.
.SetStartWithEffect(SStack("Trigger When Ally In Row Attacks",1)) //The only new line
```

## Status Effect Similar to an Existing One

Don't reinvent the wheel. If there is a similar enough effect, we can copy and modify it. Our Shade Serpent's effect is very similar to a Shademancer leader's: "When deployed, summon Fallow". Looking at the Unity explorer/[references](https://wildfrost.jakobt.dev/#effects), we see that the effect is named "When Deployed Summon Fallow", and it has the internal effect "Instant Summon Fallow". This internal effect then has an internal effect called "Summon Fallow". Sigh. So, we are actually modifying three status effects here. The good news is we only have to change one variable for each of these effects.
Starting with "Summon Fallow", we create "Summon Shade Snake":

```C#
//Code for status effects
//Status 0: Summon Shade Snake
statusEffects.Add(
    StatusCopy("Summon Fallow", "Summon Shade Snake")                        //Makes a copy of the Summon Fallow effect
    .SubscribeToAfterAllBuildEvent(delegate (StatusEffectData data)          //Changes the summoned card to Shade Snake, but not immediately. Once Shade Snake is properly loaded, the delegate is called.
    {
        ((StatusEffectSummon)data).summonCard = TryGet<CardData>("shadeSnake"); //Alternatively, I could've put TryGet<CardData>("mhcdc9.wildfrost.tutorial.shadeSnake") or TryGet<CardData>(Extensions.PrefixGUID("shadeSnake",this)) or the Get variants too
                                                                             //This is because TryGet will try to prefix the name with your GUID. 
                                                                             //If that fails, then it uses no GUID-prefixing.
    })
    );
Debug.Log("[Tutorial] Summon Shade Snake Added.");
```

Interestingly, the two cards and four effects each reference each other, which makes fully defining cards/effects one at a time difficult. The `SubscribeToAfterAllBuildEvent` is for situations like this. The event occurs after all of your mod assets are loaded in, so it would be the best time to perform references of other modded pieces. We do the same with the next two effects.

---

### Addendum 1: effectToApply and applyToFlags

This above code is not the best example to showcase how to copy and modify status effects as most effects are not summons. In most cases, your effect would be an `StatusEffectApplyX` class. For this, you would modify the variables `effectToApply` and `applyToFlags`. See the drop-down for more details.

<details> <summary> An example of using effectToApply and applyToFlags </summary>

Below is an example of how it would look like coding the "On Kill Apply Attack To Self" effect.

```C#
StatusEffectDataBuilder gainAttackOnKill = new StatusEffectDataBuilder(this)
    .Create<StatusEffectApplyXOnKill>("On Kill Apply Attack To Self")
    .WithText("Gain {0} on kill")
    .WithTextInsert("<+{a}><keyword=attack>") //TextInsert will replace the {0} in the line above. <keyword=blah> gives a keyword pop-up on hover. {a} is the current number of stacks.
    .WithCanBeBoosted(true)
    .WithType("")
    .SubscribeToAfterAllBuildEvent(
        delegate(StatusEffectData data)
        {
            ((StatusEffectApplyX)data).effectToApply = TryGet<StatusEffectData>("Increase Attack");
            ((StatusEffectApplyX)data).applyToFlags = StatusEffectApplyX.ApplyToFlags.Self;
        });
```

The effect is an instance of the class `StatusEffectApplyXOnKill`. The class itself knows that it must apply something on kill, but it does not know "what" effect and to "whom". The variable `effectToApply` tells what effect to apply (Increase Attack). The variable `applyToFlags` tells the target for the effect (Self). Usually, Visual Studio will give you options on what the flag in `StatusEffectApplyX.ApplyToFlags.[flag]` can be. In addition, multiple flags can be used by separating them with a vertical bar "|".

</details>

---
 
```C#
//Status 1: Instant Summon Shade Snake
//This status effect is an instant effect (inherits from StatusEffectInstant). These effects are placed then immediately removed.
statusEffects.Add(
    StatusCopy("Instant Summon Fallow", "Instant Summon Shade Snake") //Copying Instant Summon Fallow and changing the name.
    .SubscribeToAfterAllBuildEvent(delegate (StatusEffectData data)   //Replacing the targetSummon with our StatusEffectSummon, once the time is right. 
    {
        ((StatusEffectInstantSummon)data).targetSummon = TryGet<StatusEffectSummon>("Summon Shade Snake");
    })
    );
Debug.Log("[Tutorial] Instant Summon Shade Snake Added.");

//Status 2: Summon Snake On Deploy
//This status effect is an StatusEffectApplyXWhenDeployed. It applies its effectToApply when something (typically itself) is deployed.
statusEffects.Add(
    StatusCopy("When Deployed Summon Wowee", "When Deployed Summon Shade Snake") //Another copy
    .WithText("When deployed, summon {0}")                                       //Since this effect is on Shade Serpent, we modify the description shown.
    .WithTextInsert("<card=mhcdc9.wildfrost.tutorial.shadeSnake>")               //Any {0} in the line above is replaced with the text insert. The html tag must be of the form <card=[GUID name].[card name]>. No spaces around the equal sign. This creates the card pop-up.
    .SubscribeToAfterAllBuildEvent(delegate (StatusEffectData data)              //Another eventual replacement
    {
        ((StatusEffectApplyXWhenDeployed)data).effectToApply = TryGet<StatusEffectData>("Instant Summon Shade Snake");
    })
    );
Debug.Log("[Tutorial] Summon Shade Snake When Deployed Added.");
```

Finally, let's update Shade Serpent with its effect. This is effectively replacing `WithFlavor` with the `SubscribeToAfterAllBuildEvent` method. Afterwards, rebuild and run to see what happens. By this point, the Shade Serpent should be fully implemented and you can test its effects in-game (if you are currently in a battle with a Shade Serpent, the change will not affect the current card. So either gain a new serpent or start a new run). 

***

```C#
new CardDataBuilder(this).CreateUnit("shadeSerpent", "Shade Serpent")
.SetSprites("ShadeSerpent.png", "ShadeSerpent BG.png")
.SetStats(8,1,3)
.WithCardType("Friendly")
.AddPool("MagicUnitPool")
.SubscribeToAfterAllBuildEvent(delegate (CardData data)        //New lines (replaces flavor text)
{
    data.startWithEffects = new CardData.StatusEffectStacks[1] //Manually set Shade Serpent's effects to the desired effect... when the time is right.
    {
        SStack("When Deployed Summon Shade Snake", 1)          //The effect we just made.
    };
})
```

***

<details> <summary> Troubleshooting (possible errors) </summary>

<u> Null Reference Error </u><br>
~~We used quite a bit of `Get`'s since our last build, and a misspelling in any of them will cause a null reference error. The error is likely a misspelling. Use `Debug.Log()` and the Unity Explorer from [Tutorial 0](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorials) for debugging. If the error does not happen on load, use the methods listed in the error message to help narrow down the possible culprits.~~

If you get a `TryGet` error, check the spelling in the string.

<u>Hovering over Shade Serpent does not give a pop-up of Shade Snake. Instead, the html tag is shown on the card description</u><br>
Check the spelling. `<card=[GUID name].[card name]>` with no spaces around the equal sign.

</details>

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

    public CardData ally;                    //Declared when we make the instance of the class.

    public override bool RunHitEvent(Hit hit)
    {
        Debug.Log(hit.attacker?.name);
        if (hit.attacker?.name == ally.name) //Checks if the ally attacker is Shade Serpent.
        {
            return base.RunHitEvent(hit);    //Most of the actual logic is done through the StatusEffectTriggerWhenAllyAttacks class, which is called here.
        }
        return false;                        //Otherwise, don't attack.
    }
}
```

The `Hit` class is used to describe most interactions between units (e.g. healing is a hit) or communication from the game to a unit (e.g. counting down is a hit). So, it is possible for hit to have `null` as an attacker. (Tangent: the variables of a `Hit` are public and free to change, which is what Demonize, Shell, and Block all do). Finally, we make create the last `StatusEffectData`, and attach it to Shade Snake:

```C#
//Status 3: Trigger When Shade Serpent In Row Attacks
statusEffects.Add(
    new StatusEffectDataBuilder(this)
    .Create<StatusEffectTriggerWhenCertainAllyAttacks>("Trigger When Shade Serpent In Row Attacks")
    .WithCanBeBoosted(false)                                         //Not a Lumin Vase target
    .WithText("Trigger when {0} in row attacks")                     //Changing the text description.
    .WithTextInsert("<card=mhcdc9.wildfrost.tutorial.shadeSerpent>") //You must put the GUID in some way here. $"<card={Extensions.PrefixGUID("shadeSerpent",this)}>" works as well here.
    .WithType("")                                                    //Type is typically used for SFX/VFX when applying the status effect. Not necessary as we are not applying this effect during battle, unless you use the "add effect" command.
    .FreeModify(                                                     //FreeModify allows you to edit variables that the builder does not know about (from classes that extend StatusEffectData).
        delegate(StatusEffectData data)
        {
            data.isReaction = true;                                  //Both of these variables have their own method in StatusEffectData, I just did not see them until now :/
            data.stackable = false;                                  //isReaction gives the reaction symbol at the bottom of the card. stackable allows the effect to stack with others of similar kind.
        })
    .SubscribeToAfterAllBuildEvent(                                  //Finally, declare the ally to be Shade Serpent.
        delegate(StatusEffectData data)
        {
            ((StatusEffectTriggerWhenCertainAllyAttacks)data).ally = TryGet<CardData>("shadeSerpent");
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
    .SubscribeToAfterAllBuildEvent(delegate (CardData data)          //New Line start here (replace the Mimic effect)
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

<details><summary>Troubleshooting (possible errors)</summary>

<u>Null Reference Error </u><br>
Check the spelling for every `Get` method added since the last build.
Use `Debug.Log()` and the Unity Explorer from [Tutorial 0](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorials) for debugging. If the error does not happen on load, use the methods listed in the error message to help narrow down the possible culprits.

<u>Hovering over Shade Snake does not give a pop-up of Shade Serpent. Instead, the html tag is shown on the card description</u><br>
Check the spelling. `<card=[GUID name].[card name]>` with no spaces around the equal sign.

<u>Shade Snake does not attack when a Shade Serpent in row attacks</u><br>
Use the unity explorer to make sure that the `ally` in Shade Snake's effect is set to Shade Serpent.

</details>

***

![Tutorial2-8 Snakemancer](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/2049847a-24eb-4bb4-8761-1596c089fe0f)

***

### Addendum 2: Debugging 

This tutorial misses a key aspect of modding and coding in general: the joy ~~torture~~ of debugging code. When working on your own mod, you will inevitably encounter errors. They will usually be null reference errors, and they will be as mysterious as possible. Don't fret, look closely at your code, and use the unity explorer if applicable. In a lot of cases, the errors are caused by the dumbest of slip-ups. That's ok, it happens to everyone (for this tutorial, most errors were caused by spelling mistakes or forgetting to define a variable. rather than a logical error).