By
: @Hopeless_phan (
<sub><sub>
<img width="20" alt="Fury" vertical-align: bottom src="https://github.com/user-attachments/assets/3834682d-31f4-47ea-9dce-6cb0b539f54b">
</sub></sub>
)

<details>
<summary>
<h1>Contents</h1> (Click to expand)
</summary>

- [1. Prior Setup](#1-prior-setup)
  * 1.1 Subscribe to VFX Tools <!-- (#11-subscribe-to-vfx-tools-link) -->
  * 1.2 Add VFX Tools as a Project Reference <!-- (#12-add-vfx-tools-as-a-project-reference) -->
  * 1.3 IMPORTANT! Set VFX Tools as a Dependency <!-- (#13-important-set-vfx-tools-as-a-dependency) -->
  * 1.4 Update `using`s <!-- (#14-update-usings) -->
  * 1.5 The SpriteAsset <!-- (#15-the-spriteasset) -->
- [2. Designing the icon](#2-designing-the-icon-click-to-expand-)
  * 2.1 General visual guidelines <!-- (#21-general-visual-guidelines) -->
  * 2.2 Templates <!-- (#22-templates) -->
- [3. Using StatusIconBuilders](#3-using-statusiconbuilders)
  * [3.1 Create Mod Assets](#31-create-mod-assets)
  * [3.2 Create the Keyword and StatusEffect](#32-create-the-keyword-and-statuseffect)
  * [3.3 The Status Icon Builder](#33-the-status-icon-builder)
  * [3.4 Visual/Sound effects](#34-visualsound-effects)
- [4. Testing](#4-testing)

</details>

[toc]: # (<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>)

***


Hello reader! I've made a straightforward way to make status icons using a custom databuilder, relying on the VFX Tools mod [[Link]](https://steamcommunity.com/workshop/filedetails/?id=3157544232). 

You can test a simple mod that does this on the workshop: [[Link]](https://steamcommunity.com/sharedfiles/filedetails/?id=3426288330), or see [[the example code]](https://github.com/Hopeless403/Hopefuls-Wildfrost-Mods/blob/master/StatusIcons/Main%20StatusIcons%20Mod.cs)

<details>
<summary>
<h1>1. Prior Setup</h1> (Click to expand)
<br>Steps to follow if you haven't used VFX Tools or made icons before
</summary>

## 1.1 Subscribe to VFX Tools [[Link]](https://steamcommunity.com/workshop/filedetails/?id=3157544232)
If you haven't yet, make sure you are subscribed to the VFX Tools mod [[Link]](https://steamcommunity.com/workshop/filedetails/?id=3157544232)

## 1.2 Add VFX Tools as a Project Reference
This will be a similar process to the [[Basic Project Setup | Basic project setup#Add  Use References]]; 
Locate the DLLs of VFX Tools by opening the mods menu in-game, and pressing the Folder button. 

This should open your File Explorer to the directory, which looks something like this. We can ignore everything except two DLLs:
1. VFX_Tests.dll
2. WildfrostHopeMod.Utils.dll

<img width="45%" src="https://github.com/user-attachments/assets/8ff1fee6-da71-4768-b613-8d7e66837b18"> &nbsp;
<img width="45%" src="https://github.com/user-attachments/assets/efd014d4-2b6e-4ba5-a878-c65cf3ec0d00">


Now we just choose our favourite way to reference these into the project. I personally recommend this:
1. Right click while selecting the DLLs, and choose "Copy as path" or press `SHIFT + CTRL + C`. This will copy their filepaths to clipboard.

<img height=100 src="https://github.com/user-attachments/assets/335c7a67-2a7a-4abb-a68f-578fa50de91c">

2. In the IDE, go to Add references (see [[Basic Project Setup | Basic project setup#Add  Use References]] again for how)
3. Choose to browse for files, and CTRL+V to paste the filepaths. Usually, this would be `"C:\Program Files (x86)\Steam\steamapps\workshop\content\1811990\3157544232\WildfrostHopeMod.Utils.dll"
"C:\Program Files (x86)\Steam\steamapps\workshop\content\1811990\3157544232\VFX_Tests.dll"`

![image](https://github.com/user-attachments/assets/dde2114d-c2fd-42d5-8943-2521dd6d7cbd)

***


## 1.3 IMPORTANT! Set VFX Tools as a Dependency
Setting any mod as a dependency is done in two steps:
1. Add the dependency mod's GUID (in this case, `"hope.wildfrost.vfx"`) to your mod class's `Depends` array. So your mod code would start with something like this:
```cs
public override string GUID => "hope.wildfrost.tutorial";
public override string[] Depends => new string[] { "hope.wildfrost.vfx" }; // This is what's needed for icons!
public override string Title => "Tutorial: Creating Status Icons";
public override string Description => "Learn how to make a new status effect with a custom icon!";
```

2. Add VFX Tools as a **Required item** on your mod's workshop page. This should be done automatically if you did the previous step and try uploading your mod with the Mod Uploader [[Link]](https://steamcommunity.com/sharedfiles/filedetails/?id=3296429767). You should still check this regardless.

When you've uploaded your mod to the workshop, your mod's workshop page will have owner controls which let you add required items. Here you'll have to navigate to your Subscribed items. Find and add VFX Tools as required.

<img width=700 src="https://github.com/user-attachments/assets/f4243f85-38de-4fbe-969e-b8ed03472a42">

## 1.4 Update `using`s
Before going further, we have to add some `using`s. At the top of your project file, you should have at least these:
```cs
using Deadpan.Enums.Engine.Components.Modding;
using System.Collections.Generic;
using System.Linq;
using UnityEngine;
using TMPro;                  // Declares TMP_SpriteAsset
using WildfrostHopeMod.Utils; // Creates TMP_SpriteAsset
using WildfrostHopeMod.VFX;   // Declares StatusIconBuilder
```

## 1.5 The SpriteAsset
SpriteAssets will be required for icons to show up in text and effect descriptions. Assuming you've done the [[Initial setup in Tutorial 2 | Tutorial-2:-Making-Cards-and-Status-Effects#initial-setup]], you need to declare some new variables:
```cs
// Already declared in Tutorial2
public static List<object> assets = new List<object>();
private bool preLoaded = false;

// TODO: This allows for icons in descriptions
public override TMP_SpriteAsset SpriteAsset => spriteAsset;
internal static TMP_SpriteAsset spriteAsset;
```

Next create a basic sprite asset in `Load()`, then register it.
```cs
public override void Load()
{
    if (!preLoaded)
    {
        // TODO: the spriteAsset has to be defined before any icons are made!
        spriteAsset = HopeUtils.CreateSpriteAsset(Title);
        
        CreateModAssets(); // <- where icons are made
        preLoaded = true;
    }
    // TODO: Let our sprites automatically show up for icon descriptions
    SpriteAsset.RegisterSpriteAsset();
    base.Load();
    }
```
... and unregister in `Unload()`
```cs
public override void Unload()
{
    // TODO: Prevent our icons from accidentally showing up in descriptions when not loaded
    SpriteAsset.UnRegisterSpriteAsset();
    base.Unload();
}
```
***
</details>








<details>
<summary>
<h1>2. Designing the icon</h1> (Click to expand)

TLDR: Make sure there's at least **10%** transparent padding around your icon! Template PSDs provided.
</summary>

## 2.1 General visual guidelines
1. **Padding!!**: All vanilla icons in the game come in a square format, with about 10% transparent padding around them. E.g., a 170x170 icon would have 17 pixels of padding.
2. **Visual clarity**: Stackable vanilla icons (that show numbers) usually have flatter colors in the area where numbers appear (the black triangle in the example below). 
The numbers' shadow color usually share this flat color.

![health](https://github.com/user-attachments/assets/f9a0891a-6eed-4be5-a7b7-4206f440dc04)
![example](https://github.com/user-attachments/assets/c7375915-490f-4343-87d1-ebd0972d45a6)
![lumin](https://github.com/user-attachments/assets/e64fa54f-33ea-40a9-a5fa-cb3a33c03146)

In these examples, the black area is where numbers will appear for stackable icons. Since Health (<sub><sub><img width="20" src="https://github.com/user-attachments/assets/f9a0891a-6eed-4be5-a7b7-4206f440dc04"></sub></sub>) shows how many stacks it has, its center is simpler compared to Lumin (<sub><sub><img width="20" src="https://github.com/user-attachments/assets/e64fa54f-33ea-40a9-a5fa-cb3a33c03146"></sub></sub>) which doesn't need to show numbers.

## 2.2 Templates
These are some useful templates when making icons:
* Fonts:
  * English: [[Link]](https://github.com/Hopeless403/WildfrostModdingDocumentation/raw/refs/heads/main/Assets/Wildfrost%20(en).ttf)
  * Japanese: [[Link]](https://github.com/Hopeless403/WildfrostModdingDocumentation/raw/refs/heads/main/Assets/Japanese.ttf)
  * Korean: [[Link]](https://github.com/Hopeless403/WildfrostModdingDocumentation/raw/refs/heads/main/Assets/Korean.ttf)
  * Chinese Simplified: [[Link]](https://github.com/Hopeless403/WildfrostModdingDocumentation/raw/refs/heads/main/Assets/Chinese%20Simplified.ttf)
  * Chinese Traditional: [[Link]](https://github.com/Hopeless403/WildfrostModdingDocumentation/raw/refs/heads/main/Assets/Chinese%20Traditional.ttf)
* Icon template PSD: [[Link]](https://github.com/Hopeless403/WildfrostModdingDocumentation/blob/d3ea580ae9229dff2596f7c9fd6cb4d2379d8913/Assets/Wildfrost%20icon%20template.psd) (Manually press "Download raw file")
* Card with icon template PSD: [[Link]](https://github.com/Hopeless403/WildfrostModdingDocumentation/blob/d3ea580ae9229dff2596f7c9fd6cb4d2379d8913/Assets/Wildfrost%20Card%20Template%20PSD%20(with%20icons).psd) (Manually press "Download raw file")

***
</details>











<h1>3. Using StatusIconBuilders</h1>

## 3.1 Create Mod Assets
Status Icons generally involve 3 new mod assets: a keyword, a status effect, and the actual icon. When multiple assets are involved for one thing, it's good practice to organise each group of assets in their own code. 

Suppose we're making a new icon called "Amber". We could make a `CreateAmberIcon()` method to call in `CreateModAssets()` like this:
```cs
public void CreateModAssets()
{
    CreateAmberIcon();
    // anything else
}
public void CreateAmberIcon()
{
    // everything Amber-related can go in here now
}
```

![Amber](https://github.com/user-attachments/assets/1a43b5e9-bd4d-4be4-8520-33dd83881a75)

I'll also be putting this Amber icon (<sub><sub>
<img width="20" alt="Amber" vertical-align: bottom src="https://github.com/user-attachments/assets/1a43b5e9-bd4d-4be4-8520-33dd83881a75">
</sub></sub>) into a subfolder "Icons" of "Images" in the mod directory. This way I can access it later via `ImagePath("Icons/amber.png")`.

<img height=200 src="https://github.com/user-attachments/assets/406dd0d2-2ca6-4213-b7d9-1cc73fb6d127">








## 3.2 Create the Keyword and StatusEffect
Nothing special is really needed for these, so you should just make them as usual. These two examples will be barebones compared to what you can really do!

> [!Warning]
> It's worth checking here that your mod's GUID should be **all lowercase!** If not, the game may not display the keyword popup for your icon.

```cs
public void CreateAmberIcon()
{
    assets.Add(
    new KeywordDataBuilder(this)
    .Create("amber")    // This cannot have spaces, all lowercase !!
    .WithTitle("Amber") // The name that shows up when hovering the icon
    .WithDescription("""
        Freeze!
        |Fossilised tree sap, which we call amber, waited for millions of years...
        """)
    );

    assets.Add(
    new StatusEffectDataBuilder(this)
    .Create<StatusEffectSnow>("amber effect") // Can be any StatusEffect class
    // other code to make the effect
    .Subscribe_WithStatusIcon("amber icon") // TODO: Put whatever you want to name the icon builder
    );
}
```

> [!Note] 
> Note the addition of `Subscribe_WithStatusIcon("amber icon")` here. Replace `amber icon` with whatever you want to name the icon's _builder_.


## 3.3 The Status Icon Builder
As mentioned in the previous section, the example icon builder will have the name "amber icon". If you use a different name here, make sure to change it in the effect builder's `Subscribe_WithStatusIcon` too!

Now you'll have to choose a `statusType` that others won't accidentally use -- This can be part of your mod's GUID. Since my mod GUIDs start with `hope`, I choose to use `hope.amber` but you're not me. Use something else! >:O

In `CreateAmberIcon()`,
```cs
assets.Add(
new StatusIconBuilder(this)
.Create(name: "amber icon",     // Used in StatusEffectDataBuilder.Subscribe_WithStatusIcon()
    statusType: "hope.amber",   // Use the [creator name].[icon name]
    ImagePath("Icons/hope.amber.png"))  // I put the image I want to use in [my mod directory]/Images/Icons
                                        // Ideally the filename == status type, but VFX mod will try to adjust it
.WithIconGroupName(StatusIconBuilder.IconGroups.counter) // To show up under counter icons

// Icons without text can skip these two altogether
.WithTextColour(new Color(0.1f, 0f, 0f))   // Reddish-black      
.WithTextShadow(new Color(1f, 1f, 0f))     // Opaque yellow shadow

.WithTextboxSprite()                                    // This version reuses the main sprite for the textbox
//.WithTextboxSprite(ImagePath("Icons/amber.png"))      // This version is slightly slower, but lets you use other (lower-res) textbox sprites

.WithKeywords(iconKeywordOrNull:"amber") // the "icon keyword" will be adjusted to show the icon's textbox sprite
);
```

Note that most icons would use the same textbox sprite as the actual sprite, so only `.WithTextboxSprite()` is needed. For certain icons, it makes more sense to use two different sprites. Take this modded status Cat for example:

<img height=300 src=https://github.com/user-attachments/assets/8d06f052-4be3-4e7e-8fcc-e13aff6496ae>

Pictured: Salvo Kitty from Absent Avalanche (https://steamcommunity.com/sharedfiles/filedetails/?id=3347694881)


## 3.4 Visual/Sound effects

Note that VFX Tools mod lets you import gifs and audio files. This lets you choose what visual effect/sound to play when this effect is applied, by adding
```cs
.WithApplyVFX(ImagePath("your gif.gif"))   // Replace with your own GIF or APNG filepath, in the Images folder
.WithApplySFX(ImagePath("your sound.mp3")) // Replace with your own MP3/WAV/OGG etc filepath, in the Images folder
```










# 4. Testing

Using the Another Console mod [[Link]](https://steamcommunity.com/sharedfiles/filedetails/?id=3154932293), you should quickly test that you can do the following commands:
1. `add status <statusEffect name>` to add the status to a card. If you specified any WithApplyVFX or WithApplySFX, it should also play.
2. `add attackeffect <statusEffect name>` to add "Apply **1**<sub><sub><img width="20" alt="Amber" vertical-align: bottom src="https://github.com/user-attachments/assets/1a43b5e9-bd4d-4be4-8520-33dd83881a75"></sub></sub>" to the card. This card should then be able to apply the status to the target it triggered against -- if you specified any WithApplyVFX or WithApplySFX, it should also play on this target.

![image](https://github.com/user-attachments/assets/6eebdc2f-2385-4b13-a16b-e3ff626c9ce8)

> [!Note]
> Modded effects **cannot** be used with `.SetAttackEffect()` or `.SetStartWithEffect` as normal; this code runs before any of our effects exist... This is why we have to directly set `data.attackEffects` and `data.startWithEffects`.

Once you confirm they exist, move on to putting them in a card's databuilder. This can look like:
```cs
new CardDataBuilder(this)
	.CreateUnit(name:"BerryPet", englishTitle:"Booshu")
	.SetStats(4, 3, 4)
	.WithValue(25) // Drop (25/36) = 0 gold as an enemy
	.SubscribeToAfterAllBuildEvent(data =>
	{
		data.attackEffects = new CardData.StatusEffectStacks[]
		{
			SStack("amber effect", 1), // "Apply 1 Amber"
		};
		data.startWithEffects = new CardData.StatusEffectStacks[]
		{
			SStack("On Turn Heal Allies", 3),
			SStack("amber effect", 1),
		};
	})
```

> [!Note]
> Try hovering over the icon (or card, if you set the attack effect) to see whether your keyword pops up. If not, check that your mod GUID is lowercase!

***
