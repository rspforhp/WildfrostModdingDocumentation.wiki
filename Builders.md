Builders allow u to easily create and manipulate game data files, like cards and effects. The main API provides you a handful of those.

***

First i suggest making something like this in your mod file, to simplify the process of extending your code later.

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/0b6b8f1f-41be-40aa-bb9f-a221169d113d)

***

Then later just extend them with other data types.

***

# CardDataBuilder
Now if u followed the previous tutorial declare this.

***

![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/7784f73b-a737-4e43-bb17-18fc26349898)

Thats basically all u need to be ready to create cards.

***

## Adding cards
![image](https://github.com/rspforhp/WildfrostModdingDocumentation/assets/39800618/31f9af85-7fde-4362-87e8-855655894b1e)

***

This makes a simple card that does nothing much yet, but we can modify it using everything from [Structure](#structure)

## Structure
CreateUnit(string name,string englishTitle, string targetMode="TargetModeBasic",string cardType="Friendly",string bloodProfile="BloodProfileNormal",string ildeAnim="SwayAnimationProfile")
- Generates a simple unit card that u can edit.

***

CreateItem(string name,string englishTitle, string targetMode="TargetModeBasic",string cardType="Item",string ildeAnim="SwayAnimationProfile")
- Generates a simple item card that u can edit.

***

- For more info on the builders take a look at the insides of the builder using inspection tool of your IDE.