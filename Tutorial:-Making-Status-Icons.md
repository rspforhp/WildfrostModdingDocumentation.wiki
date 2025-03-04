By
: @Hopeless_phan (
<sub><sub>
<img width="20" alt="Fury" vertical-align: bottom src="https://github.com/user-attachments/assets/3834682d-31f4-47ea-9dce-6cb0b539f54b">
</sub></sub>
)
***

Hello reader! I've made a straightforward way to make status icons using a custom databuilder, relying on the VFX Tools mod [[Link]](https://steamcommunity.com/workshop/filedetails/?id=3157544232). 

You can test a simple mod that does this on the workshop: [[Link]](https://steamcommunity.com/sharedfiles/filedetails/?id=3426288330), or see [[the example code]](https://github.com/Hopeless403/Hopefuls-Wildfrost-Mods/blob/master/StatusIcons/Main%20StatusIcons%20Mod.cs)

<details>
<summary><h1>1. Prior Setup</h1></summary>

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

This concludes the initial setup!
</details>








<details>
<summary>
<h1>2. Designing the icon</h1>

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

</details>

<details open>
<summary>
<h1>3. Using StatusIconBuilders (WIP)</h1>
</summary>

## 3.1 SpriteAsset
declare asset
```cs
public override TMP_SpriteAsset SpriteAsset => spriteAsset;
internal static TMP_SpriteAsset spriteAsset;
```

create and register asset in Load
```cs
public override void Load()
{
    if (!preLoaded)
    {
        // IMPORTANT: SpriteAsset has to be defined before all icons are made
        // Allow our icons in card descriptions
        spriteAsset = HopeUtils.CreateSpriteAsset(Title, directoryWithPNGs: ImagePath("Icons"));
        
        CreateModAssets();

        preLoaded = true;
    }
    
    SpriteAsset.RegisterSpriteAsset();

    //...
    base.Load();
    //...
    }
```

unregister asset in Unload
```cs
public override void Unload()
{
    base.Unload();

    // Prevent our icons from accidentally showing up in descriptions when not loaded
    SpriteAsset.UnRegisterSpriteAsset();
}
```

## 3.2 Keyword Builder
```cs
new KeywordDataBuilder(this)    // Nothing different is necessary for Keywords
.Create("amber")                // Make them as you usually would, without icons
.WithTitle("Amber")
.WithDescription("""
     |Fossilised tree sap, which we call amber, waited for millions of years with the mosquito inside.
    """)
,
```

## 3.3 Icon Builder
```cs
new StatusIconBuilder(this)
.Create(name: "amber icon",     // Used in StatusEffectDataBuilder.Subscribe_WithStatusIcon()
        statusType: "hope.amber",   // Ideally your statusType should be more than one word to avoid mod conflict
        ImagePath("Icons/hope.amber.png"))  // Ideally the filename == status type, but VFX mod will try to adjust it
                                            // Avoid manually using .ToSprite() if possible,
                                            // ...or use .ToSpriteFull()
.WithIconGroupName(StatusIconBuilder.IconGroups.counter) // To show up under health icons

// Icons without text can skip these two altogether
.WithTextColour(new Color(0.2f, 0f, 0f, 0.8f), 
textColourAboveMax:new Color(0, 1f, 0f, 0.8f), 
textColourBelowMax:new Color(0f, 0f, 1f, 0.8f))          // 80% opacity, very dark red
.WithTextShadow(new Color(1f, 1f, 0f, 1f), offsetY:-1f) // Opaque yellow shadow, moved further down (default y offset: -0.75f)

.WithTextboxSprite()                                    // This version reuses the main sprite for the textbox
//.WithTextboxSprite(ImagePath("Icons/amber.png"))      // This version is slightly slower, but lets you use other (lower-res) textbox sprites

.WithApplyVFX(ImagePath("../icon.gif"))         // Replace with your own GIF or APNG filepath
.WithApplySFX(ImagePath("42 - Eyecatch 2.mp3")) // Replace with your own MP3/WAV/OGG etc filepath
.WithKeywords(iconKeywordOrNull:"amber") // the "icon keyword" will be adjusted to show the icon's textbox sprite
,
```

## 3.3 Status Effect Builder
```cs
new StatusEffectDataBuilder(this)
.Create<StatusEffectSnow>("amber effect")
// Make your effect as usual, except...
.Subscribe_WithStatusIcon("amber icon") // All-in-one handler for setting up a status.
                                 // ONLY ONE ICON PER STATUS!
.WithType("hope.amber")
```
withType is not necessary but someone had a problem related to it

</details>


***

