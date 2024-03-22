In your preffered IDE(Visual Studio/Jetbrains Rider) create a project with such settings

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/99c01f35-c701-4ae0-8fd8-8f63c29e1a77) 

***

Your IDE should look something like this
***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/78ddfc01-6917-4a25-8911-110bb6d83d6c)

***

First of things we have to add references to game dlls(Assembly-CSharp.dll, 0Harmony.dll, and other unity dlls are the important ones), press the "add reference..." button and locate them in "[GameRoot]/Modded/Wildfrost_Data/Managed" folder. ([GameRoot] is usually C:/Program Files (X86)/Steam/steamapps/common/Wildfrost. If not, you can figure out where [GameRoot] is by right-clicking Wildfrost on Steam > Properties > Installed Files > Browse.).


***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/160648273/20d8225a-5e8c-4b40-8024-fd39b7ecc876)


***

Next we have to derive our main class from WildfrostMod. After deriving and implementing needed properties and a constructor we should be having something like this

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/c45c46e5-f88d-42bb-8256-aafccdfe7b1e)

***

Now we have a basic mod project all set up!
Look at other pages for more tutorials.
