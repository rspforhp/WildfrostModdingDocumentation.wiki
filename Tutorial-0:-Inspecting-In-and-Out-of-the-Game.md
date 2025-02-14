

<sup>By Michael Coopman</sup>

# Contents
<details><summary>Click here to toggle</summary>

- [Overview](#overview)
- [Object Browser (Visual Studio)](#object-browser-visual-studio)
  - [Notable Classes](#events)
- [Unity Explorer](#unity-explorer-mod-credits-to-kopiemiya-link)
  - [AddressableLoader](#addressableloader)
  - [Battles](#battles)
- [Another Console Mod](#another-console-mod-credits-to-hopelesshopeful-link)
  - [The DataBuilder Command](#the-databuilder-command)
  - [Other Commands](#other-commands)
- [Other Noteworthy Stuff](#other-noteworthy-stuff)

</details>

# Overview

Welcome prospective modders! This first part is intended for those who know the basics of coding and not much else. Ideally, you should have completed the [Basic project setup](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Basic-project-setup). The latter parts require no coding experience and maybe be useful even if you are not planning to mod. The goal of this tutorial is to highlight ways of understanding the source code of the game. In particular, this tutorial will explain the basics of 

- **Object Browser**: Used to read the source code of the game.
- **Unity Explorer Mod**: Used to explore Unity scenes while in-game, including implementation of cards, events, etc.
- **Another Console Mod**: Allows access to the command prompt for quick testing and searching.

**All three are essential to modding the game well**. There are a few others that are important to acquire but not explained in detail. They can be found in this [Steam collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3316481950).

# Object Browser (Visual Studio)

In the "GameRoot/Modded/Wildfrost_Data/Managed" folder, there is a file named Assembly-CSharp that should have been added to your references. This file contains the bulk of the code intended for Wildfrost. In the solution explorer, right-click Assembly-CSharp (se left picture) and click on "View in Object Browser" to view (see right picture). You should probably pin this Object Browser to make it quickly accessible.

<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/f2a0f2ce-2c6f-4302-a108-2fe6e2b2d761" align="center" height="500" width="350" ></a>
<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/c168992a-0535-4209-a43f-4695290eb376" align="center" height="500" width="500" ></a>

Left-clicking on any class gives a summary of its fields and methods. Double-clicking takes you directly to the code. Most of the intricacies of the game can be found here; however, the code files only give a partial picture of how the game works. You cannot see how these classes work together in a Unity Scene. For example, opening CardData or StatusEffectData gives you what these classes can do, but it does not show you how the game implements them. For this, we move to the Unity Explorer mod. Before we move on, here is a *partial* list of some noteworthy classes.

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

# Unity Explorer Mod (credits to Kopie/Miya) [[Link]](https://steamcommunity.com/sharedfiles/filedetails/?id=3145754526&searchtext=unity+explorer)
Go to the workshop and subscribe to the Unity explorer mod. (~~Note that the home page may not show anything.~~ Go to Browse -> Items to find all of the mods).

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/653bd036-871f-4f1c-a1dd-4d1e5494fe36)

Once you have subscribed to the mod, simply load up Wildfrost with mods. In the main menu, click the mods button and turn on the Unity Explorer mod. After waiting a few moments until the bell is lit, you will see something like this.
![20240224163337_1](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/b0abcecc-ef58-4f32-b689-1385d08cff36)

This explorer allows you to inspect what is currently happening in the game. Some noteworthy places to explore are:

## AddressableLoader
Anytime in the game, you can find an instance of the AddressableLoader class by the following sequence of links
Object Explorer -> Scene: Global -> AssetLoader -> AddressableLoader.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/5d992a2c-3c5e-4c0f-adc5-71919bb1c82b)

The AddressableLoader class deals with loading and unloading assets. In the IDE, you cannot see the assets it deals with. In the Unity Explorer, you can. By clicking the drop-down on "groups" and inspecting one of the groups shows you all the available assets of the category. Inspecting the CardData will give you a list of all the cards in the game.

<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/53d23d5b-8cae-43f6-939c-26d52499d063" align="center" height="500" width="600" ></a>

Note that the list (not shown) is organized by the internal names of cards, which may not follow their displayed title ( Bear = Scaven, BerryPet = Booshu).
If you ever wonder how a card is implemented using the CardData class, simply find its internal name on this list and inspect it. All properties, fields, and methods are there to be seen and changed (changes are not persistent between sessions). Try to do the same thing for StatusEffectData and CardUpgradeData as well. 

> [!NOTE]
> The Another Console mod now has a streamlined command for this: `Inspect <DataFile> <name>`. So, for example, reaching the page on Scaven (Bear) requires the command `Inspect CardData Bear`. Note that commands cannot be typed unless the Unity Explorer is hidden. More on this in the Another Console Mod section. Using the command is a much better way; the above section is kept only as an example on how to traverse a Unity Scene.

## Battles

In the middle of a battle, you can inspect the cards on the field (Scene: Battle) or in your hand (Scene: UI). You *could* go to one of these scenes with the object explorer and navigate a long series of drop-downs until you find the desired cards, or you could use the UI option in the Inspector, click on a card, select NameTag (there are other similar choices), and click "View Parent" until you reach the card itself. Remember that Entity holds the logic while Card holds the graphics.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/f7bcfcf8-7f64-4a22-a604-6f04f085a508)

> [!NOTE]
> The Another Console mod also streamlined this action: Simply hover over the card you want to inspect and type the command `Inspect this`. More on this in the next section.

## Another Console Mod (credits to Hopeless/Hopeful) [[Link]](https://steamcommunity.com/sharedfiles/filedetails/?id=3154932293&searchtext=another+console)

If you have not already, go back to the workshop and subscribe to the Another Console mod. It is an invaluable tool for testing stuff in-game.

This mod gives you access to the command line by pressing "~". There are various useful commands for testing out mods such as skipping battles, gaining cards, or adding effects. Type help in the command line for more details. **Note:** While the Unity explorer is active, you cannot type in the command line. The solution is to simply close the Unity explorer through the red "F7" box. Turning it back on requires clicking the F7 key. This may cause an error message, but it is harmless (click "Oh No!"). The error can be prevented by remapping the Unite Explorer button to a different key.

## The DataBuilder Command

One of the many useful features of Another Console Mod is the command to generate code for an existing card/effects in the style of the builders. Although you will not be writing code for existing cards/effects, seeing how they can be written will help you understand how the builder framework is used.

---

![Screenshot 2025-02-13 140321](https://github.com/user-attachments/assets/bacfdc09-6c1d-4e5d-a428-f0632d25668d)

![Screenshot 2025-02-13 135043](https://github.com/user-attachments/assets/bb7c4cfd-ead9-4af9-94a7-fb1193cceb10)

---

## Other Commands

Below is a partial list of useful commands:

- `Add Effect <name> <amount>`, `Add Status <name> <amount>`, `Add Trait <name> <amount>`, `Add Upgrade <name> <amount>`: If you are hovering over a card in battle, these commands will give the card the desired effect/status/trait/upgrade.
- `Battle Win`: Wins the battle.
- `DataBuilder of <DataType> <name>`: Creates working code on how to implement the card/effet/charm in question. This is useful for understanding 
- `Gain Card <name>`: Places that card into you deckpack. If you are in a battle, it will also place the card into your hand.
- `Gain Upgrade <name>`: Places that crown/charm into your deckpack.
- `Inspect <DataFile> <name>`, `Inspect this`: Opens the Unity Explorer onto the data file in the master list or the Entity component of the hovered card.
- `Kill`/`Kill All`: Kills the hovered card or all enemy cards.
- `Map Jump`: Jump to a node on the map, skipping everything in between.
- `Reroll`: In an event, this command rerolls the current card choices in front of you.
- `Spawn <name>`: If you are hovering over an empty spot on the board, creates that card and places it into that empty spot.

## Other noteworthy stuff

### Vanilla References

There is a reference spreadsheet with as much data about the base game as can be fit. It can be found [here](https://docs.google.com/spreadsheets/d/1YGf_4x-XcwxzF31fXmWUjwjb-sCV7G5s_ues02ruWo0/edit#gid=0) or on the [Vanilla References](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Vanilla-References) page.

### Console Mod (credits to Kopie/Miya) [[Link]](https://steamcommunity.com/sharedfiles/filedetails/?id=3151218291)

The console mod opens the console. Any code along the lines of Debug.Log() will output messages in the console. This is useful for debugging your own mod, but it can also clue you in on what else is happening internally (can you spot when the campaign battles are determined?). Recent logs are saved somewhere in the AppData/LocalLow/Deadpan Games/Wildfrost folder.

### Mod Uploader (credits to Hopeless/Hopeful) [[Link]](https://steamcommunity.com/sharedfiles/filedetails/?id=3296429767)

The Mod Uploader allows you to add tags to your mod when you publish it. Using some of the standard tags makes your mod more easily discoverable. See [the next tutorial](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-1:-Making-a-Basic-Mod-(Gameplay-Modifier)) for how to publish a mod.