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
If you downloaded the application via a pinned message on the Wildfrost Discord's mod-development channel, you may skip to step 4.
Otherwise, start at the beginning.

1. Find a trustworthy assembly publicizer (I used [APublicizer](https://github.com/iRebbok/APublicizer)) and download it.

2. Open its solution (.sln) in Visual Studio and head to the APublicizer class.

3. Build the project (ctrl+B), this creates an application somewhere on your computer. If this is your first time building the project, the filepath of a nearby file should be given in the output window.


![PublicizerBuild2](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/580a7fa4-5a18-45b3-bd80-9571288a95e5)
***

4. Find this newly-made APublicizer application. Find your Assembly-CSharp file (which was found in an earlier section). Open the Assembly-CSharp with the APublicizer application. The easiest way to do this is drag the dll and drop it onto the APublicizer.


![DragAndDrop](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/3a438a6e-57db-4085-8aec-26647d4e4743)
***

A command prompt window may pop up for a moment. Then, a new .dll will appear in that Managed folder: Assembly-CSharp-Publicized.dll. This .dll has the same structure as Assembly-CSharp.dll except all methods and variables are public. 

<!---
3. In the APublcizer class, go to Debug > APublicizer Debug Properties 



![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/0359f665-7726-4f27-9a4c-b8b96e7115d9)

***

4. Add the filepath to the Assembly-CSharp (which was found in an earlier section)



![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/609cc22e-8104-44c8-9c68-a4c40fd43ff9)

***

5. Run the program. It should give a output like this.


![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/dc169c4f-f7a6-4d60-8e35-699e38b089e0)
***

There should be a new .dll in that Managed folder: Assembly-CSharp-Publicized.dll. This .dll has the same structure as Assembly-CSharp.dll except all methods and variables are public. 
-->
Finally, in your mod project:

5. Add Assembly-CSharp-Publicized.dll to your references.

6. Right-click your mod project and go to properties. In the "Build" tab, check the box "Allow unsafe code".

7. If your code `overrides` any `protected` methods such as `Load` and `Unload`, then change the access modifier from `protected` to `public`.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/267f3d38-0a69-4239-984e-22c7f42d46b6)

***

Unsafe code ignores access modifiers. So, your code can now read and write to private variables and use private methods as if they were public. Yay!

**Note:** If the game gets updated, you would want to make a new version of the publicized assembly. All you have to do is repeat steps 4.
