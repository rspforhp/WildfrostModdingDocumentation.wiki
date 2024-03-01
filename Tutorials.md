# Tutorial 0: Inspecting In and Out of the Game

Welcome prospective modders! This first part is intended for those who know the basics of coding and not much else. Ideally, you should have completed the [Basic project setup](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Basic-project-setup). The goal of this tutorial is to highlight ways of understanding the source code of the game. The main way is through the object browser or the Unity explorer.

## Object Browser (Visual Studio)

In the "GameRoot/Modded/Wildfrost_Data/Managed" folder, there is a file named Assembly-CSharp that should have been added to your references. This file contains the bulk of the code intended for Wildfrost. In the solution explorer, right-click Assembly-CSharp (se left picture) and click on "View in Object Browser" to view (see right picture). You should probably pin this Object Browser to make it quickly accessible.

<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/f2a0f2ce-2c6f-4302-a108-2fe6e2b2d761" align="center" height="500" width="350" ></a>
<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/c168992a-0535-4209-a43f-4695290eb376" align="center" height="500" width="500" ></a>

Left-clicking on any class gives a summary of its fields and methods. Double-clicking takes you directly to the code. Most of the intricacies of the game can be found here; however, the code files only give a partial picture of how the game works. You cannot see how these classes work together in a Unity Scene. For example, opening CardData or StatusEffectData gives you what these classes can do, but it does not show you how the game implements them. For this, we move to the Unity explorer mod. Before we move on, here is a *partial* list of some noteworthy classes.

### Events 
Contains all events maintained by the game. For any mod beyond adding new units, charms, items, etc, knowing what events are available is helpful. More on this in the next tutorial.

### References
Contains references to some important singleton objects. For example, getting to the player's deck would `References.PlayerData.inventory.deck`. So, adding a card, say Junk, to your deck would be `References.PlayerData.inventory.deck.Add(Get<CardData>("Junk").Clone())`.
### CampaignNodeX and EventRoutineX
The campaign node is what you see on the map. The EventRoutine is what happens after you click on the node.

### Card, CardData, and Entity
CardData is the raw information, Entity is the logic of CardData, and Card is the appearance. 

### StatusEffectData and its variants
Implementation of status effects. Quite complex and varied. More on this in a future tutorial.

## Unity Explorer Mod (credits to Kopie/Miya)
Go to the workshop and subscribe to the Unity explorer mod. (Note that the home page may not show anything. Go to Browse -> Items to find the mods).

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/653bd036-871f-4f1c-a1dd-4d1e5494fe36)

Once you have subscribed to the mod, simply load up Wildfrost with mods. In the main menu, click the mods button and turn on the Unity explorer mod. After waiting a few moments until the bell is lit, you will see something like this.
![20240224163337_1](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/b0abcecc-ef58-4f32-b689-1385d08cff36)

This explorer allows you to inspect what is currently happening in the game. Some noteworthy places to explore are:

### AddressableLoader
Anytime in the game, you can find an instance of the AddressableLoader class by the following sequence of links
Object Explorer -> Scene: Global -> AssetLoader -> AddressableLoader.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/5d992a2c-3c5e-4c0f-adc5-71919bb1c82b)

The AddressableLoader class deals with loading and unloading assets. In the IDE, you cannot see the assets it deals with. In the Unity Explorer, you can. By clicking the drop-down on "groups" and inspecting one of the groups shows you all the available assets of the category. Inspecting the CardData will give you a list of all the cards in the game.

<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/53d23d5b-8cae-43f6-939c-26d52499d063" align="center" height="500" width="600" ></a>

Note that the list (not shown) is organized by the internal names of cards, which may not follow their displayed title ( Bear = Scaven, BerryPet = Booshu).
If you ever wonder how a card is implemented using the CardData class, simply find its internal name on this list and inspect it. All properties, fields, and methods are there to be seen and changed (changes are not persistent between sessions). Try to do the same thing for StatusEffectData and CardUpgradeData as well. 

### Battles

In the middle of a battle, you can inspect the cards on the field (Scene: Battle) or in your hand (Scene: UI). You *could* go to one of these scenes with the object explorer and navigate a long series of drop-downs until you find the desired cards, or you could use the UI option in the Inspector, click on a card, select NameTag (there are other similar choices), and click "View Parent" until you reach the card itself. Remember that Entity holds the logic while Card holds the graphics.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/f7bcfcf8-7f64-4a22-a604-6f04f085a508)

## Other noteworthy stuff

### Vanilla References

There is a reference spreadsheet with as much data about the base game as can be fit. It can be found [here](https://docs.google.com/spreadsheets/d/1YGf_4x-XcwxzF31fXmWUjwjb-sCV7G5s_ues02ruWo0/edit#gid=0) or on the [Vanilla References](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Vanilla-References) page.

### Console Mod (credits to Kopie/Miya)

The console mod opens the console. Any code along the lines of Debug.Log() will output messages in the console. This is useful for debugging your own mod, but it can also clue you in on what else is happening internally (can you spot when the campaign battles are determined?). Recent logs are saved somewhere in the AppData/LocalLow/Deadpan Games/Wildfrost folder.

### Another Console Mod (credits to Hopeless/Hopeful)

This mod gives you access to the command line by pressing "~". There are various useful commands for testing out mods such as skipping battles, gaining cards, or adding effects. Type help in the command line for more details. **Note:** While the Unity explorer is active, you cannot type in the command line. The solution is to simply close the Unity explorer through the red "F7" box. Turning it back on requires clicking the F7 key (ignore the error message; it is harmless).

# Tutorial 1: Making a Simple Mod (Gamplay Modifier)

This tutorial will show how to make a mod, test it, and publish it. The example mod will be a modifier system. You may ask, "Why not start with a mod for a unit, item, or a charm?" Well, that is because (1) modifier systems are easier to code, (2) it may not be obvious that these is easier to code, and (3) the effects of these systems are more apparent than a single unit, item, or mod can be. In effect, I want this tutorial to show how much power your mod has over the gameplay experience. If you just want the example code, the complete tutorial mod code will be available [here](https://github.com/mhcdc9/WildfrostModTutorials/tree/master). Well, let's get started.

From the [basic project setup](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Basic-project-setup), your code should look like this, with minor variations:

```C#
public Tutorial1(string modDirectory) : base(modDirectory)
{
}

public override string GUID => "mhcdc9.wildfrost.tutorial";

public override string[] Depends => new string[0];

public override string Title => "The 1st Tutorial of Many (or a Few)";

public override string Description => "The goal of this tutorial is to create a modifier system (think daily voyage bell) and make it a mod.";
```

## Card Data Editing
First, let's see if we can do something simple: **can we set Booshu's hp and attack to 99**? There's an easy way to do this with Get\<CardData\>(string name), but this will change the master copy of Booshu which is bad practice due to unloading, compatibility, etc. Instead, we will try a more delicate and general approach. The master copy of any card is never used directly; only its clones are used. So, whenever a clone of Booshu is created, we set the clone's hp and attack to 99. How do we do this? Cue the Events class.

### Events
As mentioned in Tutorial 0, the Events class holds all the general events that are tracked during the game. Any class or object may attach their own event handler method to this event. There are 174 events, and some of them will be mentioned at the end. The event for this tutorial is OnCardDataCreated, which is invoked whenever a master copy card is cloned (convenient, isn't it?). We want to hook our method on Load() and unhook on Unload(). Add the following lines to the class:

```C#
protected override void Load()
{
    base.Load();
    Events.OnCardDataCreated += BigBooshu;
}

protected override void Unload()
{
    base.Unload();
    Events.OnCardDataCreated -= BigBooshu;
}
```

Now, to make the method BigBooshu. Usually, I hover over the word BigBooshu, see the potential fixes, and choose the first option. This gets the return type and parameters types without needing to look it up. The proper way would be to go to the Events class, find the OnCardDataCreated event and record the parameter and return type. In this case, the return type is void and the parameter type is CardData. The cloned object is sent as the parameter, so we just check if its name is BerryPet (this is Booshu's internal name) and change its stats accordingly.

```C#
private void BigBooshu(CardData cardData)
{
    UnityEngine.Debug.Log("[Tutorial1] New CardData Created: " + cardData.name);
    if (cardData.name == "BerryPet")
    {
        cardData.hp = 99;
        cardData.damage = 99;
        UnityEngine.Debug.Log("[Tutorial1] Booshu!");
    }
}
```

## Building/Testing the Mod

Now, it's time to see if it works. Press Ctrl+B to build the project. This creates a .dll in [wherever the code is stored]/obj/debug. The output window in Visual Studio should show the file location. Make a new folder in [GameRoot]/Modded/Wildfrost_Data/StreamingAssets/Mods and place the .dll file there. To find [GameRoot], right-click  Wildfrost on steam, go to properties, and browse installed files. Additionally, you can also place an "icon.png" in the newly made folder to give your mod an icon. Now, let's run the game and see.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/e2be3a31-42ec-4272-a438-66495cf62781)

![Tutorial1-4 BooshuMod](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/20756af2-34d9-4a94-b791-48245abfbbcd)

Yay! Let's turn it on and see if Booshu is big. If you go to the Pet House, we see its stats are unchanged. Looking at the log (Console mod), this is because the OnCardDataCreated was never called, otherwise you would see your debug statements. These card copies are never used in the game, so no one bothered to invoke OnCardDataCreated here.

If you try to start a new run, you can see the result:

![Tutorial1-5 BigBooshu](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/cfa99b6a-fdf3-4c97-93cb-bade82cd2dca)

![Tutorial 1-6 BooshuDebug](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/17c40ba5-4143-485d-9894-449628bf2661)

### Give All Enemies "Apply Haze"

Well, you can choose BigBooshu and win a run, but maybe we should make the enemeies harder first. Let's make them act like Bursters! Back to Visual Studio, we will hook on a ScaryEnemies method to OnCardDataCreated just like we did with BigBooshu. It will look something like this:

```C#
//Don't forget to hook this method onto OnCardDataCreated in the Load and Unload methods. 
private void ScaryEnemies(CardData cardData)
{
    switch (cardData.cardType.name)
    {
        case "Miniboss":
        case "Boss":
        case "BossSmall":
        case "Enemy":
            cardData.attackEffects = CardData.StatusEffectStacks.Stack(cardData.attackEffects, new CardData.StatusEffectStacks[1]
            {
                new CardData.StatusEffectStacks( Get<StatusEffectData>("Haze"), 1)
            });
        break;
    }
}
```

Run the game to see the nightmare we have created.

![Tutorial1-8ThisIsFine](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/4ba1f402-277e-4861-9ade-378aef52fa10)

## Publishing your mod

On your mod in the mod page, there is a Steam button to the right, that button will publish the game (after a confirmation). Do that only when you're ready. _It probably won't be this mod._ Clicking the button also allows you to update your mod.

## Other Notable Stuff

### Some Other Events

**OnCardDataCreated**: invoked when the master copy of a card is cloned. The parameter is the cloned CardData. This is called before the Card or Entity are created. Most vanilla modifier systems use this.

**OnEntityCreated**: invoked when an entity of a CardData is created. The parameter is the Entity. 

**OnSceneLoaded**: invoked when a scene is loaded and its parameter is the scene. The parameter is the loaded scene. This is a useful indication of whether you are in Snowdwell, a battle, or the campaign map.

**OnEntityOffered**: invoked when a card is presented to you as a choice (treasure, companion ice).

**OnEntityChosen**: invoked when a card is chosen among the choices offered.

**OnBattleEnd**: invoked when the battle is over and the sun bear thing is greeting you.

**PostBattle**: invoked when you return to the campaign map after a battle.

**OnCampaignEnd**: invoked when the run is over, however that may occur.

### Vanilla ModifierSystem Classes

Simply search "ModifierSystem" in the object browser to find them. Notable ones are: 

**AddFrenzyToBossesModifierSystem**: Daily Voyage Bell

**BombskullClunkersModifierSystem**: Daily Voyage Bell

**BoostAllEffectsModifierSystem**: Daily Voyage Bell 

**BoostArea2EnemyDamageModifierSystem**: Old Design

**DeadweightAfterBossModifierSystem**: Gunk Fruit

**DoubleGoblingGoldModifierSystem**: Daily Voyage

**PermadeathModifierSystem**: Daily Voyage Bell (Fun)

**MoreCardRewardsModifierSystem**: ???

**RecallChargeRedrawBellModifierSystem**: Bell of Recall

**RecallBellStartChargedModifierSystem**: Bell of Recharge

# Tutorial 2: Making Cards and Status Effects

Hello modders! In this tutorial, we will finally make a card. Actually, we will make two (shown below). We will make a Companion that summons a card on deploy, and a card that triggers whenever its summoner attacks. Note that the two status effects do not quite exist in the game, so we will have to improvise. Like last time, the complete code can be found [here](https://github.com/mhcdc9/WildfrostModTutorials/tree/master) So, let's get started.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/a6aab89e-a499-42f0-93d1-31f6a4ba4350)
![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/239117eb-cf58-4831-8777-5b99ce4fffca)

## Initial Setup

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

These lines will not change too much from mod to mod, so it's a good template. You may ask why I am using this `preLoaded` nonsense when I could just put all of the code of `CreateModAssets()` into the constructor. Well, an instance of the class is created when the game boots up, regardless of whether the mod is turned on or not. That sounds rather rude to have the mod load when the user may not want to load it in the current session.

Anyway, we will use the CardDataBuilder and the StatusEffectBuilder in this tutorial. The [Builder](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Builders) page contains info on them if you want to familiarize yourself with its methods.

## CardData and CardDataBuilder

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

### Sprite Stuff

Every card has a background image and a main sprite in front of that. The card frame is determined by the `CardType`, so do not worry about that. To get the offset on the main sprite just right, pad the image dimensions so that it is 641x1072 pixels. That is the dimension of the card frame. Background images have dimensions 579x987 pixels. Include all images in an "Images" folder located in the same folder as your .dll file, like so (config.cfg appears if you ran your mod once before).

![Tutorial2-2](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/51a68750-ce3b-4c9e-954d-e0222511d542)

### Card Test
Let's see if the cards work as is. Build your project, place the .dll and the images (check spelling!) in the right places, and run the game. With your mod loaded, you should see an undiscovered Shade Serpent at the bottom of your journal. (At the time of writing this, shades do not appear in the journal. Poor Shade Snake.) Go into a battle and use the command prompt (another console mod) to gain your cards immediately to see them.

![Tutorial2-4 Command Prompt](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/9935aa92-67c8-4d17-994c-9cde0a111ca6)
![Tutorial2-5 Snek](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/e6e111e5-a91c-48d8-89bb-8a5e4504f6b4)

Once you had your fun, close the game and return to Visual Studio. It's time to make status effects.

## StatusEffectData and StatusEffectDataBuilder

Status effects can be placed on Cards in two ways: `attackEffects` (the status effect will be applied to the target) or `startWithEffects` (the status effect is on your card already). For units, the overwhelming majority of unit effects are `startWithEffects`, even ones that clearly apply status effects to targets (e.g. Snobble uses a `startWithEffect`). `attackEffects` are commonly used for item cards or for applying simple statuses like snow, shroom, etc. For our purposes, both of our cards clearly have a `startWithEffect`, so that's what we will be focusing on. How we approach creating status effects changes based on what is available in the vanilla game. 

### Helper Methods
Before we make the effects, we should make useful helper methods. The following lines are useful for shortening the code and making it look nice. `SStack` makes a `StatusEffectStack` with significantly less characters. The `StatusCopy` does all the set-up for a `StatusEffectBuilder` of an existing class. 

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

### Existing Status Effects

Use `SStack` directly. As an example, let's temporarily add Mimik's effect to Shade Snake:

```C#
new CardDataBuilder(this).CreateUnit("shadeSnake", "Shade Snake")
.SetSprites("ShadeSnake.png", "ShadeSnake BG.png")
.SetStats(4, 3, 0)
.WithCardType("Summoned")
.WithFlavour("Hissssssssss") //Should not show up anymore.
.SetStartWithEffect(SStack("Trigger When Ally In Row Attacks",1)) //New line
```

### Status Effect Similar to an Existing One

Don't reinvent the wheel. If there is a similar enough effect, we can copy and modify it. Our Shade Serpent's effect is very similar to a Shademancer leader's: "When deployed, summon Fallow". Looking at the Unity explorer/[references](https://wildfrost.jakobt.dev/#effects), we see that the effect is named "When Deployed Summon Fallow", and it has the internal effect "Instant Summon Fallow". This internal effect then has an internal effect called "Summon Fallow". Sigh. So, we are actually modifying three status effects here. The good new is we only have to change effectively one variable for each of these effects.
Starting with "Summon Fallow", we create "Summon Shade Snake":

```C#
//Status 0: Summon Shade Snake
statusEffects.Add(
    StatusCopy("Summon Fallow", "Summon Shade Snake")
    .SubscribeToAfterAllBuildEvent(delegate (StatusEffectData data)
    {
        ((StatusEffectSummon)data).summonCard = Get<CardData>("shadeSnake"); //Alternatively, I could've put mhcdc9.wildfrost.tutorial.shadeSnake
    })
    );
Debug.Log("[Tutorial] Summon Shade Snake Added.");
```

Interestingly, the two cards and four effects each reference each other, which makes fully defining an individual card/effect difficult. The `SubscribeToAfterAllBuildEvent` is for situations like this. The event occurs after all of your mod assets are loaded in, so it would be the best time to perform references of other modded pieces. We do the same with the next two effects.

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

Finally, let's update Shade Serpent with its effect. This is effectively replacing `WithFlavor` with the `SubscribeToAfterAllBuildEvent` method. Afterwards, rebuild and run to see what happens. By this point, the Shade Serpent should be fully implemented and you can test its effects in-game (if you are currently in a battle with a Shade Serpent, the change will not affect the current card. So either gain a new serpent or start a new run). We used quite a bit of `Get`'s since our last build, and each one has a potential for a null reference. If there is a null reference error, it is likely due to that. 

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
<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/4608a1f2-1ac1-4020-a668-8ce6eb06139a" align="center" height="400" width="500" ></a>

### New StatusEffect: New Class

Sometimes, it is necessary to make a new `StatusEffect` class. Even in this case, it is useful to know what came before. No doubt you have seen the similarity between Mimik's effect and Shade Snake's. The only differences is that we want our card to ignore the row condition but require a specific ally instead. We should look at what makes Mimik's effect work then.

Through the [references](https://wildfrost.jakobt.dev/#effects), Mimik's effect is an instance of the `StatusEffectTriggerWhenAllyAttacks` class. Peeking at the code in the object browser gives us some understanding of it. Whenever a hit (`RunHitEvent`) is performed, the effect checks if the hit represents an ally attacking. Then, the target (Mimik) triggers during the `OnCardPlayed` event. The bool `allyInRow` adds the condition that the attacking ally is in the row. The bool `againstTarget` makes it so the target attacks whatever the ally attacks (note that Puffball also uses this class). If we make a subclass of this one, all we need to do is change `allyInRow` to `false` and override `HasRunEvent`. Unfortunately, `allyInRow` is a private variable, so, we cannot change it from the outside without doing some assembly publicizing (beyond the scope of this tutorial). Though we could make a carbon copy of the entire class but set that variable to public, that generally sounds like bad practice. We will take this as a sign to rework Shade Snake to only trigger when a Shade Serpent attacks in the row. The code then becomes rather simple:

```C#
public class StatusEffectTriggerWhenCertainAllyAttacks : StatusEffectTriggerWhenAllyAttacks
{
    //Cannot change allyInRow or againstTarget without some publicizing. Shade Snake is sad :(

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
    .WithTextInsert("<card=mhcdc9.wildfrost.tutorial.shadeSerpent>")
    .WithType("")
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

![Tutorial2-8 Snakemancer](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/2049847a-24eb-4bb4-8761-1596c089fe0f)





