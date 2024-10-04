# Assembly Stripping (Publicizing)

This part of the project set up is not necessary to do immediately. Come back later once you have read/done other things. Assembly stripping is meant to give you access to originally inaccessible (private) variables and methods.

1. Find a trustworthy assembly publicizer (I used [APublicizer](https://github.com/iRebbok/APublicizer)) and download it. 
* You can download the pre-built application via a pinned message on the Wildfrost Discord's mod-development channel; 
* OR follow these steps to build it yourself
     1. Open its solution (.sln) in Visual Studio and head to the APublicizer class.
     2. Build the project (ctrl+B), this creates an application somewhere on your computer. If this is your first time building the project, the filepath of a nearby file should be given in the output window. 

![PublicizerBuild2](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/580a7fa4-5a18-45b3-bd80-9571288a95e5)
***

2. <a name="rebuild"></a>Find this newly-made APublicizer application. Find your Assembly-CSharp file (which was found in an earlier section). Open the Assembly-CSharp with the APublicizer application. The easiest way to do this is drag the dll and drop it onto the APublicizer.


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

3. Add Assembly-CSharp-Publicized.dll to your references.

4. Right-click your mod project and go to properties. In the "Build" tab, check the box "Allow unsafe code".

5. If your code `overrides` any `protected` methods such as `Load` and `Unload`, then change the access modifier from `protected` to `public`.

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/267f3d38-0a69-4239-984e-22c7f42d46b6)

***

Unsafe code ignores access modifiers. So, your code can now read and write to private variables and use private methods as if they were public. Yay!

> [!Note]
> If the game gets updated, you would want to make a new version of the publicized assembly. All you have to do is repeat [step 2](#rebuild)

# Using Addressables (Very Advanced)

Once you've gotten used to using DataBuilders, you might wonder how to publish your mod with mod assets already created. The base game achieves this by using **addressables** created in Unity. You can explore these by opening the `.bundle` files from `Wildfrost_Data/StreamingAssets/aa/StandaloneWindows64/` using the program [Asset Studio](https://github.com/Perfare/AssetStudio).

In [Tutorial: Using Addressables](https://github.com/rspforhp/WildfrostModdingDocumentation/wiki/Tutorial-6:-Using-Addressables), we explore using addressables to compress image files into sprite sheets which end up saving storage space and loading time (by skipping the conversion from `.png` to sprites). The process for creating addressable CardData, StatusEffects, and other ScriptableObjects will still require the same Unity Project Setup.