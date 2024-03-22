# Basic Setup
In your prefered IDE(Visual Studio/Jetbrains Rider) create a project with such settings

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/99c01f35-c701-4ae0-8fd8-8f63c29e1a77) 

***

Your IDE should look something like this
***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/78ddfc01-6917-4a25-8911-110bb6d83d6c)

***

First of things we have to add references to game dlls(Assembly-CSharp.dll, 0Harmony.dll, and other unity dlls are the important ones), press the "add reference..." button and locate them in `[GameRoot]/Modded/Wildfrost_Data/Managed` folder. ([GameRoot] is usually `C:/Program Files (X86)/Steam/steamapps/common/Wildfrost`. If not, you can figure out where [GameRoot] is by right-clicking Wildfrost on Steam and going to Properties > Installed Files > Browse.).


***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/20d8225a-5e8c-4b40-8024-fd39b7ecc876)


***

Next we have to derive our main class from WildfrostMod. After deriving and implementing needed properties and a constructor we should be having something like this

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/c45c46e5-f88d-42bb-8256-aafccdfe7b1e)

***
The `Title` and `Description` variables are the title and description of your mod respectively. As titles are not unique, the `GUID` (Globally Unique IDentifier) serves as the unique identifier for your mod. All builders will automatically prefix names with the `GUID`. The typical convention is [name].[game name].[mod name], so a card that you add in the game via CardDataBuilder is named [name].[game name].[mod name].[card name] internally. The `Depends` variable is used to list the other mods (by GUID) that your mod depends on. The game will ensure all mods listed in depends are loaded before yours.

Now we have a basic mod project all set up!
Look at other pages for more tutorials.

***

# Advanced Setup - Assembly Stripping

This part of the project set up is not necessary to do immediately. Come back later once you have read/done other things. Assembly stripping is meant to give you access to originally inaccessible (private) variables and methods.

1. Find a trustworthy assembly publicizer (I used [APublicizer](https://github.com/iRebbok/APublicizer)) and download it.

2. Open its solution in Visual Studio and head to the APublicizer class.

3. In the APublcizer class, go to Debug > APublicizer Debug Properties 

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/0359f665-7726-4f27-9a4c-b8b96e7115d9)

***

4. Add the filepath to the Assembly-CSharp (which was found in an earlier section)

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/609cc22e-8104-44c8-9c68-a4c40fd43ff9)

***

5. Run the program. It should give a output like this.

***
![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/dc169c4f-f7a6-4d60-8e35-699e38b089e0)
***

There should be a new .dll in that Managed folder: Assembly-CSharp-Publicized.dll. This .dll has the same structure as Assembly-CSharp.dll except all methods and variables are public. 

Finally, in your mod project:

6. Add Assembly-CSharp-Publicized.dll to your references.

7. Right-click your mod project and go to properties. In the "Build" tab, check the box "Allow unsafe code"

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/267f3d38-0a69-4239-984e-22c7f42d46b6)

***

Unsafe code ignores access modifiers. So, your code can now read and write to private variables and use private methods as if they were public. Yay!
