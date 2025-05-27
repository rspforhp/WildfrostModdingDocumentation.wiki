By
: @Hopeless_phan (
<img width="20" alt="Fury" vertical-align: bottom src="https://github.com/user-attachments/assets/3834682d-31f4-47ea-9dce-6cb0b539f54b">
)

For the best experience, see the original pdf here: 
[Tutorial - Using Addressables.pdf](https://github.com/user-attachments/files/16923411/Tutorial.-.Using.Addressables.pdf)

> [!note]
> <details>
> <summary> Contents (click to toggle)</summary>
> 
> 0. [Why use Addressables?](#0)
> 1. Prior Setup
>       1. [Installing Unity v2021.3.16f1](#1.1)
>       2. [Download Unity Hub](#1.2)
> 2. [Unity Project Setup](#2)
>       1. [Enable Sprite Packing](#2.1)
>       2. [Required Unity Packages](#2.2)
>       3. [Create Addressables Settings](#2.3)
>       4. [Create Addressables Profile for your Mod](#2.4)
> 3. [Addressables for real](#3)
>       1. [Create Sprites](#3.1)
>       2. [Create Sprite Atlases](#3.2)
>       3. [Building/Loading the AssetBundle](#3.3)
> 4. Extras
>       1. [Using Sprite Atlases](#4.1)
>       2. [Harmony Suppressor's code](#4.2)
>       3. [Creating CardData/StatusEffects in Unity (without DataBuilders)](#4.3)
> 5. [Resources / References](#5)
> </details>

# 0. Why use Addressables? <a name=0></a>
It can initialise assets asynchronously in the background, and stores Unity-type objects like Sprites and CardData. This means multiple mods can initialise at the same time without stealing 10 seconds (or minutes if you don't have the Harmony Suppressor subscribed. See [Section 4.2](#4.2)). However, this comes with the downside that the process of first building addressables can be slow.

In this tutorial, we won't be exploring ways to use Addressables asynchronously. You will still be able to see the difference, especially if your mod has many image files. We _will_ look at using Sprite Atlases (or spritesheets) to compress 70MB of images to 8MB.

<!--
> [!Summary]- Table of contents
> ```table-of-contents
> ```
-->

<div style='page-break-after: always;'></div>


# 1. Prior Setup <a name=1></a>
## 1.1 Installing Unity v2021.3.16f1 <a name=1.1></a>
The first thing you need is Unity. The version that Wildfrost uses is [Unity 2021.3.16f1](https://unity.com/releases/editor/whats-new/2021.3.16).

> [!WARNING] 
> <u>Wrong Unity Version:</u><br>
> Using the wrong version of Unity will result in possible issues in your exported AssetBundles, if it works at all.

Run the installer and you will be asked which components to include. Be sure **Windows, Linux and Mac** are all checked. Take note of the installation directory as you will need it for the next step.

![Pasted image 20240903181402](https://github.com/user-attachments/assets/13dd2be9-79d8-4b5c-8590-6d2c1b81ae83)




<div style='page-break-after: always;'></div>


## 1.2 Download Unity Hub <a name=1.2></a>
If you tried to open Unity before this step, you'd come across an error stating you don't have a valid Unity Editor license. 

<img width="300" alt="Pasted image 20240903185703" src="https://github.com/user-attachments/assets/b3a8b133-0ef9-4c52-8c39-79d550cb4d8a">


Not to worry, as you can get a personal license for free just by creating a Unity account and signing into it via the [Unity Hub](https://unity.com/download). When you reach this point in setting up Unity Hub, select **Locate existing installation** and find the Unity executable from the previous step.

<img width="400" alt="Pasted image 20240903185703" src="https://github.com/user-attachments/assets/2dbf2d79-acf4-4ba7-9811-2cbc2d73efa3">



Review and agree to the **Editor Software Terms**. Your account will now have the Personal Edition License

<img width="500" alt="Pasted image 20240903185852" src="https://github.com/user-attachments/assets/0aa15b6e-158f-45ce-a028-3ee55c4cddcd">





# 2. Unity Project Setup <a name=2></a>
From Unity Hub, you can now choose to make a new project. For this tutorial, we will go with a 3D template. Choose a project path you can easily access and select **Create project**.

<img width="500" alt="Pasted image 20240905220100" src="https://github.com/user-attachments/assets/2c76761c-fee6-4fe6-beff-f96d96ff7992">

> [!warning] 
<u>Hold on!</u>
Unity can take a while (a few minutes) to import files to create each new project. Note that the above image is from **Unity Hub**, but the project will open in another application: **Unity Editor**.

You'll come across an empty SampleScene, and it will stay mostly empty for this tutorial. Experiment with creating or moving GameObjects around as you wish!

## 2.1 Enable Sprite Packing <a name=2.1></a>
We'll do the easy bit first. Navigate to **Edit > Project Settigs > Editor > Sprite Packer** and find this setting. Just set it to **Always Enabled**.

<img width="600" alt="Pasted image 20240906042615" src="https://github.com/user-attachments/assets/f92821b5-f18f-4f27-85c9-d7080f37bac7">







## 2.2 Required Unity Packages <a name=2.2></a>
Now, we need a few Unity packages:
* Addressables
* 2D Sprite: Enables using Sprite Atlases. (Optional but highly recommended)

To get these packages, navigate to **Window > Package Manager**

<img width="350" alt="Pasted image 20240905003408" src="https://github.com/user-attachments/assets/9ade9327-46f4-4808-bdfa-d1d686b0f0f7">


On the Package Manager, select **Packages: In Project**, and switch it to **Unity Registry**.

<img width="550" alt="Pasted image 20240905003601" src="https://github.com/user-attachments/assets/a07ed951-3bc7-4327-ab8b-8726fd406313">

You will now be shown all the packages you can install. Either by searching for their name or scrolling down, **Install** the required packages.

<img width="500" alt="Pasted image 20240905002044" src="https://github.com/user-attachments/assets/5e650552-ff00-421d-ba7f-46eca699bf9d">







## 2.3 Create Addressables Settings <a name=2.3></a>
Once the Addressables package is installed, first go through **Window > Asset Management > Addressables > Groups** to open this window and select **Create Addressables Settings**.

<img width="747" alt="Pasted image 20240905004350" src="https://github.com/user-attachments/assets/66b4636a-9dcf-45fa-b80a-aad44678c914">


> [!Note] 
> <u>Addressables Window:</u><br>
> Since you'll be going back to this tab often, drag the label **Addressables Groups** into the row with **Scene** and **Game** to dock the window
> 
> <img width="400" alt="Pasted image 20240905221652" src="https://github.com/user-attachments/assets/506f4aa9-ced2-471b-9f88-ed61dc0076e7">


Select the **Default Local Group** and take note of its `Build Path` as you'll be coming back to it later. Within the project directory, the `StandaloneWindows64` folder is where you'll find the **.bundle** files after building them. We're really more interested in its parent folder, which will contain the **catalog.json** that tells the game how to load its assets.

<img width="789" alt="Pasted image 20240905225326" src="https://github.com/user-attachments/assets/9f0ed25d-b8b3-4b66-b692-ae28163b21f9">






## 2.4 Create Addressables Profile for your Mod <a name=2.4></a>
In your mod code, have something along these lines
```cs
using UnityEngine.AddressableAssets;
using UnityEngine.AddressableAssets.ResourceLocators;

public class MyMod : WildfrostMod
{
    public MyMod(string modDirectory) : base(modDirectory)
    {
        instance = this;
    }
    
    public static MyMod instance;
    
    // Change "Windows" to whatever you want it named
    // This is where the addressables will be stored
    public static string CatalogFolder
	    => Path.Combine(instance.ModDirectory, "Windows");
	    
    // A helpful shortcut
    public static string CatalogPath
	    => Path.Combine(CatalogFolder, "catalog.json");
	    
    // rest of your code
}
```

After setting these up, either create an empty folder with in your mod directory or remember it later. Back to the **Addressables Groups** tab, select **Manage Profiles** to open a new window.

<img width="650" alt="Pasted image 20240906035102" src="https://github.com/user-attachments/assets/3205f1bf-9e3d-4320-83a2-b8adac1f1e41">


By default, these settings will make it so the bundles only get read if they're at *the usual place* for this game (and it does work!). But you'd probably rather they be in your mod folder. 



<div style='page-break-after: always;'></div>


Create a new **Variable** with whatever name is easy to type, and set its value to the *fully qualified name* of the **CatalogFolder** property in your mod, surrounded by curly braces `{ }` followed by `/[BuildTarget]`.

<img width="350" alt="Pasted image 20240906040400" src="https://github.com/user-attachments/assets/9c1e28f1-9e39-4372-b977-ed6121e2ae9c">

<img width="460" alt="Pasted image 20240906040753" src="https://github.com/user-attachments/assets/325d2805-6c07-491b-8e50-4a3c584bec39">


> [!Note] 
> <u>Fully Qualified Name</u><br>
> The fully qualified name is usually in the form of 
> `<namespace>.<className>.<propertyName>`
> 
> Your namespace is usually specified in the mod code after all `using`-s and before the `class`-es. If you don't have one, you'll need to add it to your mod. Refer to the basic project setup for how this looks like. (No need to make a new project!)

Change the **Bundle Locations** from **Built-in** to **Custom**. 

<img width="350" alt="Pasted image 20240906040158" src="https://github.com/user-attachments/assets/43a14601-7df2-41bd-8e92-1bd8e6c1169e">


Now, add a space in the BuildPath after the `[`, and
Use the previous variable we defined, surrounded by square braces `[ ]` for the LoadPath

<img width="450" alt="Pasted image 20240906041838" src="https://github.com/user-attachments/assets/d4130704-4ee2-4632-a72e-0bc40fe58b64">


That should conclude all the necessary setup before we can play with addressables!




<div style='page-break-after: always;'></div>


# 3. Addressables for real <a name=3></a>
Before anything, you should make a new folder with a name that won't be used by anyone else. Just be smart about it, or use the mod's GUID to be absolutely safe. I'll refer to this as **the main folder**. Note that this folder is **directly under the Assets folder**, and not AddressableAssetsData. Anything in the latter is treated as junk and shouldn't contain your addressable assets!

<img width="350" alt="Pasted image 20240908222019" src="https://github.com/user-attachments/assets/0223f8a7-f0d8-4e99-a845-b3bfc6ca9096">


## 3.1 Create Sprites <a name=3.1></a>
Create another folder inside the main to put all our sprites in - as many folders as you want for your orgnization. Import your files into your folder(s) either by drag-and-dropping them, or **Right click > Import New Assets**.

<img width="500" alt="Pasted image 20240908222917" src="https://github.com/user-attachments/assets/1a5ae0ae-7e67-4ee0-bab0-43700c219e4a">

Select all of them either by **CTRL+A** or **Edit > Select All**, so they show up in the **Inspector**. In the inspector window, change the **Texture Type** to **Sprite**, and change the **Sprite Mode** to **Single**. Use the **Sprite Editor** if any small changes are necessary. Finally, **Apply** the changes.

<img width="446" alt="Pasted image 20240908215741" src="https://github.com/user-attachments/assets/b4c2ea6b-d03a-43a4-87f0-9bd3f2e2dc69">

If you did it correctly, you'll see an arrow next to the files indicating they each contain a single sprite (the entire image itself). 

<img width="300" alt="Pasted image 20240908223255" src="https://github.com/user-attachments/assets/64a03468-60a0-44c6-b9ed-3fe807f966da">






## 3.2 Create Sprite Atlases <a name=3.2></a>
If you installed the **2D Sprite** package from the previous [Section 2.2](#2.2), you'll be able to find new **Create Assets Menus**, specifically for Sprite Atlases. These are important for reducing the number of image files you're storing, hence total size, by packaging them into a few sheets.

<img width="500" alt="Pasted image 20240908220447" src="https://github.com/user-attachments/assets/59a71299-6d30-4da3-aad9-e13fecc59af4">

Create one in the main folder and inspect it. Disable **Allow Rotation** and **Tight Packing**, then set the **Max Texture Size** to 8192 to reduce the number of atlases you make. In **Objects for Packing**, press **+** and search for the folder(s) you put the sprites in. This will automatically pack those sprites. 

<img width="200" alt="Pasted image 20240908224306" src="https://github.com/user-attachments/assets/1492f597-f9fa-47b5-9fbc-e8b13ab8de88">

Preview it with **Pack Preview** to make sure it's good. If so, select the **Addressable** option at the top of the inspector to put it in the default group.

> [!Note] 
> <u>Transparent padding is preserved</u>
> Even with the **tight packing** option disabled, the transparent padding of your sprites will still be cut out. They'll be readded when you retrieve them from the atlas, so no changes should be necessary assuming they normally fit ingame.

> [!Warning]
> <u>Don't include the original image/sprites with sprite atlases</u>:
> Once you've set a sprite atlas addressable, remember to remove the original sprites/textures from the addressable group (in the Addressable Groups menu). Forgetting this can cause the bundle size to grow from 8MB up to 100MB!


<div style='page-break-after: always;'></div>


## 3.3 Building/Loading the AssetBundle <a name=3.3></a>
Once you've made all your sprite atlases, prefabs, and whatever you wanted addressable, select **Build > New Build > Default Build Script**.

<img width="613" alt="Pasted image 20240908235349" src="https://github.com/user-attachments/assets/89d0af79-fba5-469e-a229-323e12421394">

> [!Warning]
> <u>Addressable content build failure...</u>:<br>
> If you encounter an error, the above message shows up. Click it to see the full error: If it says `BuildPath for group ... is set to the dynamic-lookup version of StreamingAssets`, make sure you finished the `BuildPath` step of [Section 2.4](#2.4)

Once that's done, the built bundles will appear in the Build Path you saw earlier (inspect the addressable group again for a reminder). 

<img width="274" alt="Pasted image 20240908235726" src="https://github.com/user-attachments/assets/f38dc03c-00a2-4afd-b98a-6567b9f1727f">


Normally this would be in a `StandaloneWindows64` folder, within a parent `Windows` folder or whatever platform you have. Copy the `Windows` parent folder into your mod directory - rename it if you want, we just need its contents. To load the addressable assets, first load its content catalog at a suitable place; we will do it at the start of `Load()`.

```cs
public static string CatalogFolder => Path.Combine(instance.ModDirectory, "Windows");
public static string CatalogPath => Path.Combine(CatalogFolder, "catalog.json");

public override void Load()
{
    if (!Addressables.ResourceLocators.Any(r => r is ResourceLocationMap map && map.LocatorId == CatalogPath))
    Addressables.LoadContentCatalogAsync(CatalogPath).WaitForCompletion();
    // if running this asynchronously, use the lower code
    // await Addressables.LoadContentCatalogAsync(CatalogPath);
	    
    // ...
}
```

The extra `if` statement is just there to prevent the catalog from being reloaded with the mod. The `WaitForCompletion()` here makes the code run synchronously, ie we don't let it run in the background. 



<div style='page-break-after: always;'></div>


Now for the assets:

```cs
// ...
public static SpriteAtlas Cards;

public override void Load()
{
    if (!Addressables.ResourceLocators.Any(r => r is ResourceLocationMap map && map.LocatorId == CatalogPath))
    Addressables.LoadContentCatalogAsync(CatalogPath).WaitForCompletion();
    
    Cards = GetAsset<SpriteAtlas>($"Assets/{GUID}/Cards.spriteatlas"); // GetAsset is an existing method in your mod class.

    // As with content catalog, if running this asynchronously use something like the lower code
    // await SpriteAtlas UI = Addressables.LoadAssetAsync<SpriteAtlas>($"Assets/hope.wildfrost.mymod/UI.spriteatlas");
    
    // ...
}
```

> [!Warning] 
> <u>"Failed to read data for the AssetBundle ...":</u><br>
> If you get this error, what most likely happened is it couldn't find the bundle file. This happens if its path in the catalog points to the wrong place.
> 
> Check that you set it right from Unity Explorer. Search for the **Addressables** class and find the `ResourceLocationMap` that corresponds to yours. Check the value of one of its bundle's Locations - if it's wrong, fix the `Load Path` as in [Section 2.4](#2.4)

<img width="888" alt="Pasted image 20240909005552" src="https://github.com/user-attachments/assets/8e6a68cf-4ce3-409d-8f9a-cbc9e10d58a9">



> [!CAUTION] 
> <u>Don't change `Addressables.BuildPath`</u><br>
> You may get inspired to directly build the catalog directly in your mod folder. While it's easy to do this, a small mistake can recursively delete many files, as witnessed first-hand by the author. <sub>sigh</sub>




<div style='page-break-after: always;'></div>




# 4. Extras
## 4.1 Using Sprite Atlases <a name=4.1></a>
The syntax for getting a sprite from a sprite atlas is using the `sprite = atlas.GetSprite(nameWithoutExtension);`. Here's a simple extension method to quickly replace on CardDataBuilders, using my sprite atlas `MyMod.Cards`.
```cs
public static class CardHelpers
{
    public static CardDataBuilder SetAddressableSprites(this CardDataBuilder builder, string mainSpriteName, string backgroundSpriteName)
    {
        Sprite mainSprite       = MyMod.Cards.GetSprite(mainSpriteName.Replace(".png", ""));
        Sprite backgroundSprite = MyMod.Cards.GetSprite(backgroundSpriteName.Replace(".png", ""));
        
        return builder.SetSprites(mainSprite, backgroundSprite);
    }
}
//...
// Example usage
new CardDataBuilder(this)
    .CreateUnit("sylveon", "Sylveon")
    .SetStats(10, null, 3)
    .SetAddressableSprites("sylveon", "sylveonBG.png") 
    // ".png" doesn't matter anymore
```

## 4.2 Harmony Suppressor's code <a name=4.2></a>
The biggest performance boost I recently found is that subscribing to Harmony Suppressor (hence having its patch run) cuts down load times from 2 minutes to 7 seconds. So, you can either set Harmony Suppressor as a dependency, or include its patch manually.
```cs
[HarmonyPatch(typeof(WildfrostMod.DebugLoggerTextWriter), nameof(WildfrostMod.DebugLoggerTextWriter.WriteLine))]
class PatchHarmony
{
    static bool Prefix() { Postfix(); return false; }
    static void Postfix() => HarmonyLib.Tools.Logger.ChannelFilter = HarmonyLib.Tools.Logger.LogChannel.Warn | HarmonyLib.Tools.Logger.LogChannel.Error;
}

// find the code that looks like this (class constructor) in your mod
// "MyMod" would be replaced with your mod class name
public MyMod(string modDirectory) : base(modDirectory)
{
    // adding this line forces this specific patch to run early
    HarmonyInstance.PatchAll(typeof(PatchHarmony));
}
```





## 4.3 Creating CardData/StatusEffects in Unity (without DataBuilders) <a name=4.3></a>
If you recall from [Section 3.2](#3.2), I pointed out specifically that a package added a **Create Asset Menu**. If you've delved into the code for CardData or StatusEffects, you may have seen similar attributes above the class, eg
```cs
[CreateAssetMenu(fileName = "CardData", menuName = "Card Data")]
public class CardData : DataFile, ISaveable<CardSaveData>
{//...
}

[CreateAssetMenu(menuName = "Status Effects/Instant/Kill", fileName = "Kill")]
public class StatusEffectInstantKill : StatusEffectInstant
{//...
}
```

What this actually does is, when referenced in your Unity project, adds a menu option you can access from **Assets > Create**. From there, you can create an instance of your scriptable object that can be set addressable and loaded asynchronously, skipping the whole DataBuilder ordeal. This is heavily simplified, and I won't bother going into the specifics (yet). Search about **Scriptable Objects** to learn more (see also the Unity Learn next section)

Somewhat relevant: You can also create SpriteAssets like the one for sprites in text boxes via **Assets > Create > Text > Sprite Asset**, instead of using my VFX Tools mod. 

Similarly, using Unity you can create and use **AssetReferences** where the game normally asks for them, like for **routinePrefabRef** for **CampaignNodeTypeEvents**, or for the **LocaleFont** of the **FontSetterSystem**.


# 5. Resources / References: <a name=5></a>
##  [Introduction to Scriptable Objects](https://learn.unity.com/tutorial/introduction-to-scriptable-objects)
Goes more in depth on this. It contains some materials for trying out scriptable objects, and there's also a long-winded 1 hour YouTube tutorial going through the introduction ([link](https://www.youtube.com/watch?v=9gscwiS3xsU) to avoid enabling cookies)
  
## [Risk of Rain 2 mod development using ThunderKit](https://risk-of-thunder.github.io/R2Wiki/Mod-Creation/Thunderkit/Creating-Mods-with-Thunderkit/)
[ThunderKit](https://github.com/PassivePicasso/ThunderKit) seems to be a Unity extension for the convenience of certain aspects of mod development? I haven't tried this yet but Miya (game's mod api developer) says it's good so give it a shot

## [Unity's Addressables documentation](https://docs.unity3d.com/Packages/com.unity.addressables@1.22/manual/index.html)