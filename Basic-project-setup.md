# Basic Setup
Table of Contents:
- [Basic Setup](#basic-setup)
  * [Installing an IDE](#installing-an-ide)
  * [New Project/Solution](#new-projectsolution)
  * [Add & Use References](#add--use-references)
  * [Overriding the WildfrostMod](#overriding-the-wildfrostmod)
  * [Debug with Line Numbers](#debug-with-line-numbers)
- [Advanced Setup - Assembly Stripping](#advanced-setup---assembly-stripping)

<!--<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>-->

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
In your prefered IDE(Visual Studio/Jetbrains Rider) create a solution with such settings

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/99c01f35-c701-4ae0-8fd8-8f63c29e1a77) 

or a project from this template

<img width="700" src="https://github.com/user-attachments/assets/f2e05abf-7d3c-4cd0-8d3e-7ca379a1b7dc">


> [!warning]
> The project has to have these **exact** settings. It must be a **Class Library** that targets **.NET Framework 4.7.2**, not .NET or .NET Standard


***

Your IDE should look something like this


![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/78ddfc01-6917-4a25-8911-110bb6d83d6c)


> [!tip]
> For most cases, all your code should stay within the boundaries of this main class. That is, everything between the highlighted curly brackets `{ }`.

***

## Add & Use References

Firstly we have to add references to game dlls, press the "add reference..." button and locate them in `[GameRoot]/Modded/Wildfrost_Data/Managed` folder. 
([GameRoot] is usually `C:/Program Files (X86)/Steam/steamapps/common/Wildfrost`. 
If not, you can figure out where [GameRoot] is by right-clicking Wildfrost on Steam and going to Properties > Installed Files > Browse.).

The essential references are Assembly-CSharp.dll, 0Harmony.dll, DeadExtensions.dll, and the dlls starting with "Unity". You are recommended to add all of them EXCEPT mscorlib.dll and the dlls starting with "System".
Trying to add those references will typically throw an error.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/20d8225a-5e8c-4b40-8024-fd39b7ecc876)

Now, we have to tell the code that we are `using` parts of the dlls we just referenced, usually their _type_ or _namespace_. Add these lines at the top of your code:
```cs
using Deadpan.Enums.Engine.Components.Modding; // this allows us to make WildfrostMod's
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using UnityEngine;
```

> [!tip]
> Error CS0246: "The type or namespace name 'WildfrostMod' could not be found"<br>
> Errors like this usually show up when you're missing a `using` statement. If you come across this despite adding all references, Visual Studio can suggest a fix: Right-click the part underlined in red, and select "Quick Actions". Some options will drop down, one of should be a `using` statement.
> <img width="751" alt="{B39A5253-BD92-4A67-87F6-EE304C72B8EB}" src="https://github.com/user-attachments/assets/49b47923-518a-4835-aad7-e2d9366e6afc">

***

## Overriding the WildfrostMod

Next we have to _derive_ (or _extend_) our main class from the WildfrostMod class, by adding ` : WildfrostMod` after the name of the class. This allows us our class to _override_ (or _inherit_) properties that are needed for a WildfrostMod. For now, you'll immediately be hit with 4 errors:

<img width="600" alt="Errors: OurMod doesn't implement inherited WildfrostMod properties" src="https://github.com/user-attachments/assets/9a5d537e-047c-4c99-85cf-92d8faacbab8">


The way we implement these is by overriding those properties (by literally writing `override <name>` to override the `<name>` property). While it doesn't error, you'll also need to implement a special _constructor_. No need to worry what this means, other than that any code put here will always run when the game starts.

```cs
// ... usings

namespace ProjectName
{
   public class OurMod : WildfrostMod
   {
      // Our mod's constructor
      public OurMod(string modDirectory) : base(modDirectory)
      {
      }
      
      public override string GUID => "yourName.wildfrost.projectName"; //[creator name].[game name].[mod name] is standard convention. LOWERCASE!
      public override string[] Depends => new string[] { }; //The GUIDs of other mods that must load before yours. Usually empty
      public override string Title => "Mod title";
      public override string Description => "Mod description";
   }
}
```

***
The `Title` and `Description` variables are the title and description of your mod respectively. 
As titles are not unique, the `GUID` (Globally Unique IDentifier) serves as the unique identifier for your mod. All builders will automatically prefix names with the `GUID`. The typical convention is [name].[game name].[mod name], so a card that you add in the game via CardDataBuilder is named [name].[game name].[mod name].[card name] internally. 
The `Depends` variable is used to list the other mods (by GUID) that your mod depends on. The game will ensure all mods listed in depends are loaded before yours.

Now we have a basic mod project all set up!
Look at other pages for more tutorials.

***

## Debug with Line Numbers

By default, errors thrown during Wildfrost will indicate what class/method the error occurs in but not the line number.
To fix this for *your mod code*, head to the settings of your project. In Visual Studios, this can be done by double-clicking `Properties` in the solution explorer (see the first picture in the [Add & Use References](#add--use-references) section).
In the settings, go to `Build > Output > Advanced > Debugging Information` and change "Full" to "Embedded" as shown below.
Now your code will be easier to debug! 

***
![image](https://github.com/user-attachments/assets/29b9253a-b1aa-4a82-8880-753cd56bd168)

***

# Advanced Setup - Assembly Stripping

This part of the project set up is not necessary to do immediately. Come back later once you have read/done other things. Assembly stripping is meant to give you access to originally inaccessible (private) variables and methods. 

See [Advanced Project Setup - Assembly Stripping](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Advanced-Project-Setup#assembly-stripping-publicizing) for more