# Tutorial 0: Inspecting In and Out of the Game

Welcome prospective modders! This first part is intended for those who know the basics of coding and not much else. Ideally, you should have completed the basic project setup. The goal of this tutorial is to highlight ways of understanding the source code of the game. The main way is through the object browser or the Unity explorer.

## Object Browser (Visual Studio)

In the "GameRoot/Wildfrost_Data/Managed" folder, there is a file named Assembly-CSharp that should have been added to your references. This file contains the bulk of the code intended for Wildfrost. In the solution explorer, right-click Assembly-CSharp (se left picture) and click on "View in Object Browser" to view (see right picture). You should probably pin this Object Browser to make it quickly accessible.

<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/f2a0f2ce-2c6f-4302-a108-2fe6e2b2d761" align="center" height="500" width="350" ></a>
<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/c168992a-0535-4209-a43f-4695290eb376" align="center" height="500" width="500" ></a>

Left-clicking on any class gives a summary of its fields and methods. Double-clicking takes you directly to the code. Most of the intricacies of the game can be found here; however, the code files are only give a partial picture on how the game works. What you cannot see is how these classes work together in a Unity Scene. For example, opening CardData or StatusEffectData gives you what these classes can do, but it does not show the game implements them. For this, we move to the Unity explorer mod. Before we move on, here is a *partial* list of some noteworthy classes.

### Events 
Contains all events maintained by the game. For any mod beyond adding new units, charms, items, etc, knowing what events are available is helpful. More on this in the next tutorial.

### References
Contains, well, references to some important singleton objects. For example, geting to the deck is References.playerdata.inventory.deck. 

### CampaignNodeX and EventRoutineX
On the campaign, you click on a campaign node (charm, shop, treasure) and it takes you to an event with its own routine.

### Card, CardData, and Entity
CardData is the raw information, Entity is the logic of CardData, and Card is the appearance. 

### StatusEffectData and its variants
Implementation of status effects. More on this in a future tutorial.

## Unity Explorer Mod (credits to Kopie/Miya)
Go to the workshop and subscribe to the Unity Explorer Mod. (Note that the home page may not show anything. Go to Browse -> Items to find the mods).

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/653bd036-871f-4f1c-a1dd-4d1e5494fe36)

Once you have subscribed to the mod, simply load up Wildfrost. In the main menu, click the mods button and turn on the Unity explorer mod. After waiting a few moments until the bell is lit, you will se something like this.
![20240224163337_1](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/b0abcecc-ef58-4f32-b689-1385d08cff36)

This explorer allows you to inspect what is currently happening in the game. Some noteworthy places to explore are:

### AddressableLoader
Anytime in the game, you can find an instance of the AddressableLoader class by the following series of links
Object Explorer -> Scene: Global -> AssetLoader -> AddressableLoader.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/5d992a2c-3c5e-4c0f-adc5-71919bb1c82b)

The AddressableLoader class deals with loading and unloading of assets. In the IDE, that is all you can see. In the Unity Explorer, you can actually see the assets it loads. By clicking the drop-down on "groups" and inspecting one of the groups shows you all the available assets of the category. For CardData, it looks like this (after clicking the drop-down on list):

<a href="url"><img src="https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/53d23d5b-8cae-43f6-939c-26d52499d063" align="center" height="500" width="600" ></a>

Note that the list is organized by the internal names of cards, which are usually the same with exceptions ( Bear = Scaven, BerryPet = Booshu).
If you ever wonder how a card is implemented using the CardData class, simply find its internal name on this list and inspect it. All properties, fields, and methods are there to be seen and changed (changes are not persistent between sessions). Try to do the same thing for StatusEffectData and CardUpgradeData as well. 

### Battles

In the middle of a battle, you can inspect the cards on the field (Scene: Battle) or in your hand (Scene: UI). You *could* go to one of these scenes with the object explorer and navigate a long series of drop-downs until you find the desired cards, or you could use the UI option in the Inspector, click on a card, select NameTag (there are other similar choices), and click "View Parent" until you reach the card itself. Remember that Entity holds the logic while Card holds the graphics.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/f7bcfcf8-7f64-4a22-a604-6f04f085a508)

## Other noteworthy stuff

### Console Mod (credits to Kopie/Miya)

The console mode, well, opens the console. Any code along the lines of Debug.Log() will output messages in the console. This is useful for debugging your own mod, but it can also clue you in on what else is happening internally (can you spot when the campaign battles are determined?). Recent logs are saved somewhere in the AppData/LocalLow/Deadpan Games/Wildfrost folder.

### Another Console Mod (credits to Hopeless/Hopeful)

This mod gives you access to the command line by pressing "~". There are various useful commands for testing out mods such as skipping battles, gaining cards, or adding effects. Type help in the command line for more details. **Note:** While the Unity explorer is active, you cannot type in the command line. The solution is to simply close the Unity explorer through the red "F7" box. Turning it back on requires clicking the F7 key (ignore the error message; it is harmless).


