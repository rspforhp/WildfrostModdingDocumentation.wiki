# Basic Setup
## Installing an IDE
If you already have an IDE for C#, skip this section. Otherwise, here are the steps to install Visual Studios:

1. Find and download some version of Visual Studio (the purple logo). Here is the Microsoft website: [https://visualstudio.microsoft.com/](https://visualstudio.microsoft.com/)

<a href = "url"><img src = https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/bb31a7d3-6d7f-4b02-90a2-b3ece977a189, height = "300"></a>

---

2. Run the installer. It will ask you which workloads you want to install. You must install "ASP.NET and web development" or something similar.
Optionally, you would also want to install "Game Development with Unity" though this is not necessary.

<a href = "url"><img src = https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/0b553e69-6d08-427a-ab7e-97880c3e5962, height = "150"></a>
<a href = "url"><img src = https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/f8141b63-1123-4195-ae75-94f24d8d2177, height = "150"></a>

---

3. Wait for the installation to finish.

---

## New Project/Solution
In your prefered IDE(Visual Studio/Jetbrains Rider) create a project with such settings



![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/99c01f35-c701-4ae0-8fd8-8f63c29e1a77) 

***

Your IDE should look something like this


![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/78ddfc01-6917-4a25-8911-110bb6d83d6c)

***

Firstly we have to add references to game dlls, press the "add reference..." button and locate them in `[GameRoot]/Modded/Wildfrost_Data/Managed` folder. 
([GameRoot] is usually `C:/Program Files (X86)/Steam/steamapps/common/Wildfrost`. 
If not, you can figure out where [GameRoot] is by right-clicking Wildfrost on Steam and going to Properties > Installed Files > Browse.).
The essential references are Assembly-CSharp.dll, 0Harmony.dll, DeadExtensions.dll, and the dlls starting with "Unity". You are recommended to add all of them EXCEPT mscorlib.dll and the dlls starting with "System".
Trying to add those references will typically throw an error.




![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/20d8225a-5e8c-4b40-8024-fd39b7ecc876)


***

Next we have to derive our main class from WildfrostMod. After deriving and implementing needed properties and a constructor we should be having something like this



![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/c45c46e5-f88d-42bb-8256-aafccdfe7b1e)

***
The `Title` and `Description` variables are the title and description of your mod respectively. As titles are not unique, the `GUID` (Globally Unique IDentifier) serves as the unique identifier for your mod. All builders will automatically prefix names with the `GUID`. The typical convention is [name].[game name].[mod name], so a card that you add in the game via CardDataBuilder is named [name].[game name].[mod name].[card name] internally. The `Depends` variable is used to list the other mods (by GUID) that your mod depends on. The game will ensure all mods listed in depends are loaded before yours.

Now we have a basic mod project all set up!
Look at other pages for more tutorials.

***

# Advanced Setup - Assembly Stripping

This part of the project set up is not necessary to do immediately. Come back later once you have read/done other things. Assembly stripping is meant to give you access to originally inaccessible (private) variables and methods. 

See [Advanced Project Setup - Assembly Stripping](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Advanced-Project-Setup#assembly-stripping-publicizing) for more