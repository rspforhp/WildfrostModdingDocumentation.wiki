# Contents
<details><summary>Click here to toggle</summary>

- [TargetConstraints and ScriptableAmounts](#targetconstraints-and-scriptableamounts)
- [Usage](#usage)
- [Helper Class for ScriptableObjects](#helper-class-for-scriptableobjects)
- [Inner workings of a TargetConstraint and making your own](#inner-workings-of-a-targetconstraint-and-making-your-own)
- [Inner workings of a ScriptableAmount and making your own](#inner-workings-of-a-scriptableamount-and-making-your-own)
- [Difference targetConstraints and applyConstraints](#difference-targetconstraints-and-applyconstraints)
- [Conclusion](#conclusion)

</details>

# TargetConstraints and ScriptableAmounts
TargetConstraints and ScriptableAmounts are very useful tools for making custom effects.  
TargetConstraints let you set restrictions on what cards an effect or charm can be applied to. Only if all constraints pass, will an effect be applied to a card. Flamewaters Increase Attack has a target constraint to only work on cards that can deal damage. And as an attack effect, the card can only be played on cards that fit the constraint.  
TargetConstraints are also used for "applyConstraints" on apply effects, which decide if said effect can apply a status to another card. For example, Krono has an apply constraint to only apply Frenzy to cards without a crown.  
ScriptableAmounts let you apply more dynamic amounts with your effects. By default, an apply effect (Like Ringers Apply 2 Frost when hit) will apply the status with its own amount. With a scriptable amount, you can change this number on the fly for more complex behaviours.

First, we will look at how to use these with the base game classes.  
Then, we will look at how to make our own, and explain how these actually work.  
## Usage
Both TargetConstraints and ScriptableAmounts are ScriptableObjects. ScriptableObjects should not be created with the usual new TargetConstraint(). Unity does not like that and will yell at you.  
Instead, it should be created like so:
```csharp
.SubscribeToAfterAllBuildEvent<StatusEffectApplyX>(status =>
{
    var targetConstraintIsSnowed = ScriptableObject.CreateInstance<TargetConstraintHasStatus>();
    targetConstraintIsSnowed.name = "Is Snowed";
    targetConstraintIsSnowed.status = TryGet<StatusEffectData>("Snow");

    status.targetConstraints = new TargetConstraint[]
    {
        targetConstraintIsSnowed,
    };

    var scriptableDoubleBling = ScriptableObject.CreateInstance<ScriptableGold>();
    scriptableDoubleBling.name = "Amount Double Bling";
    scriptableDoubleBling.factor = 2;

    status.applyEqualAmount = true;
    status.scriptableAmount = scriptableDoubleBling;
})
```
It's easiest to make and set your constraints and scriptable amounts in the StatusEffects (or charms) SusbcribeToAfterAllBuildEvent.  
First, we make a TargetConstraint "Is Snowed". This will make it so said effect can only be applied to snowed cards.   
Setting names for your ScriptableObjects is optional, but can be useful for debugging in the Unity Explorer.  
We set the status with `targetConstraintIsSnowed.status = TryGet<StatusEffectData>("Snow")`. If and what properties of your target constraint you need to set depends on what constraint you use. Some constraints have no settings, others have more than one. Ctrl Click the constraint class class to see what properties it has.  
Then we add that constraint to the effect by setting `status.targetConstraint` to a new array containing our constraint(s).  

ScriptableAmounts work pretty much the same. Here we create one that makes the effect apply equal to twice your current blings. This script is used for Greed, with a factor of 0.02 to increase attack by 1 per 50 bling.  
For ScriptableAmounts that refer to cards, like ScriptableCurrentHealth, they generally work in reference to the card the effect is on, and not - for example - the target of an attack with an OnHitApplyX effect.  
To apply our ScriptableAmount, we need to set applyEqualAmount to true, and then set our ScriptableAmount as status.scriptableAmount. Without applyEqualAmount the effect will only use its own amount.  
## Helper Class for ScriptableObjects
<details>
<summary>Optional helper class for instantiating ScriptableObjects</summary>

This is a class I use to help create ScriptableObjects  
It lets me instantiate them with `new Script<ScriptableGold>(script => script.factor = 2)`

```csharp
public class Script<T> where T : ScriptableObject, new()
{
    private readonly Action<T> _modifier;
    private readonly string _name;

    public Script()
    {
    }

    public Script(Action<T> modifier)
    {
        _name = typeof(T).Name;
        _modifier = modifier;
    }

    public Script(string name, Action<T> modifier)
    {
        _name = name;
        _modifier = modifier;
    }

    public static implicit operator T(Script<T> script)
    {
        var result = ScriptableObject.CreateInstance<T>();
        result.name = script._name;
        script._modifier?.Invoke(result);
        return result;
    }
}
```
With this, we can rewrite the effect to look like this:
```csharp
.SubscribeToAfterAllBuildEvent<StatusEffectApplyX>(status =>
{
    var targetConstraintIsSnowed = new Script<TargetConstraintHasStatus>(
        "Is Snowed",
        tc => tc.status = TryGet<StatusEffectData>("Snow"));

    status.targetConstraints = new TargetConstraint[]
    {
        targetConstraintIsSnowed,
    };

    var scriptableDoubleBling = new Script<ScriptableGold>("Amount Double Bling", script => script.factor = 2);
    
    status.applyEqualAmount = true;
    status.scriptableAmount = scriptableDoubleBling;
})
```
Personally I find this easier to write and remember, it is up to you if you want to use this.
</details>

## Inner workings of a TargetConstraint and making your own
The base class TargetConstraint has three components.  
First, the not variable, which is used to invert the output of the constraint. e.g. Krono uses TargetConstraintHasCrown with not=true to find cards without crowns.  
Then, it has two overridable Check() methods. By default, these do nothing but crash the game. The two Check() methods take a different parameter. One is Check(Entity). This is used in combat, by most status effects. The other is Check(CardData). This is used out of combat, mainly by charms to check which cards they can go on.  
The check methods return a bool (true or false) based on whether the card fits the criteria. If not=true, then the result is inverted.
```csharp
public abstract class TargetConstraint : ScriptableObject
{
  [SerializeField]
  public bool not;

  public virtual bool Check(Entity target) => throw new NotImplementedException();

  public virtual bool Check(CardData targetData) => throw new NotImplementedException();
}
```
To make a new TargetConstraint, we make a class extending from the base TargetConstraint. We need to override both Check methods and implement our constraint. For this tutorial, I will be making a TargetConstraintHasCursedCharm. If the card has a negative charm from Gloom Bell, then it passes.
```csharp
public class TargetConstraintHasCursedCharm : TargetConstraint // ": TargetConstraint" means we override this base class
{
    public override bool Check(Entity target)
    {
        return Check(target.data); // Here we can reuse the CardData check to avoid writing duplicate code
    }

    public override bool Check(CardData targetData)
    {
        foreach (var upgrade in targetData.upgrades) // Loop over every upgrade on the card
        {
            if (upgrade.type != CardUpgradeData.Type.Charm)
            {
                continue; // Not a charm, we can skip
            }

            if (upgrade.tier < 0) // Cursed charms have tiers -2 and -3, there's no charm with tier -1
            {
                return !not; // return true, unless not is true, then we return false
            }
        }

        return not; // return not - false, unless we set not to true
    }
}
```
In Check(Entity) we skip some work by returning Check(target.data). We delegate the logic to the second Check method to avoid writing redundant code. A lot of constraints can do this, but some may not. In some cases you may need to write seperate code for Entities and CardDatas.

Check(CardData) contains all of our actual logic. We iterate over all upgrades on the card. This includes charms, crowns, and the unusued tokens. If the upgrade is not a charm, we skip it with continue.  
Cursed Charms have a tier, an invisible value used by the game, of -2 or -3. Only cursed charms have negative tiers, so we check if the tier is less than 0, and if so we return true.  
However, we want it to work with the not variable, so instead of flat returning true, we can return the inverse of not.
If not=false, then !not will return true; if not=true, then !not will return false.  
Then, after the loop, we can return not to end our function. If not cursed charm has been found, then this will return false. Unless not is true, then it returns true.

Now, to use this constraint we do the same thing as earlier:
```csharp
.SubscribeToAfterAllBuildEvent<StatusEffectData>(status =>
{
	var targetConstraintHasCursedCharm = ScriptableObject.CreateInstance<TargetConstraintHasCursedCharm>();
	targetConstraintHasCursedCharm.name = "Has Cursed Charm";
	
	status.targetConstraints = new TargetConstraint[]
	{
		targetConstraintHasCursedCharm,
	};
})
```
This effect will now only be able to be applied to cards with cursed charms. We can also use this to make a charm that can only be applied to cards with cursed charms.

## Inner workings of a ScriptableAmount and making your own
The ScriptableAmount base class is even simpler than the TargetConstraint. It only has a single Get(Entity) method that returns an integer.  
Basically, we get the card in question, and now we calculate a number from it. By default this returns 0.
```csharp
public abstract class ScriptableAmount : ScriptableObject
{
  public virtual int Get(Entity entity) => 0;
}
```
I will be showing two example ScriptableAmounts in this tutorial. One where the result relates to the given card, and one where we ignore the card.  
First, ScriptableMaxHealth. Basegame has a ScriptableCurrentHealth, but none for max health. So we make one:
```csharp
public class ScriptableMaxHealth : ScriptableAmount
{
    public override int Get(Entity entity)
    {
        if (entity == null) // if for some reason the entity doesn't exist, abort and return 0
        {
            return 0;
        }

        if (!entity.data.hasHealth) // if the card has no health, return 0
        {
            return 0;
        }

        return entity.hp.max; // return the entities max hp
    }
}
```
If you enjoy your one liners, you can also condense the Get function down to
```csharp
public override int Get(Entity entity) => !entity || !entity.data.hasHealth ? 0 : entity.hp.max;
```
In this ScriptableAmount we do safety checks to see if the card exists and has health, and if it doesn't return 0. Else, we simply return entity.hp.max to get the max hp.

For our second ScriptableAmount, we do ScriptableTurnCount. Maybe we want to deal damage equal to the number of turns that have passed, as shown in the battle log.
```csharp
public class ScriptableTurnCount : ScriptableAmount
{
    public override int Get(Entity _)
    {
        if (Battle.instance == null) // If there is no ongoing battle, return 0
        {
            return 0;
        }
        
        return Battle.instance.turnCount;
    }
}
```
Since we won't be using the parameter in this one, we can rename it to _. It's conventional to rename unused parameters to a single underscore, to indicate that they're not being used.  
Then, we check that Battle.instance exists. This is to prevent accidental crashes outside of battle.  
Now that we ensured Battle.instance exists, we can safely return Battle.instance.turnCount.

Here's an example of using the max health to create an instant heal to full
```csharp
new StatusEffectDataBuilder(this)
	.Create<StatusEffectApplyXInstant>("Heal to full")
	.WithText("Restore <keyword=health> to full")
	.WithStackable(false)
	.WithCanBeBoosted(false)
	.SubscribeToAfterAllBuildEvent<StatusEffectApplyXInstant>(status =>
	{
		status.effectToApply = TryGet<StatusEffectData>("Heal");
		status.applyToFlags = StatusEffectApplyX.ApplyToFlags.Self;
		
		var scriptableMaxHealth = ScriptableObject.CreateInstance<ScriptableMaxHealth>();
		scriptableMaxHealth.name = "Max Health";
		status.scriptableAmount = scriptableMaxHealth;
	});
```
## Difference targetConstraints and applyConstraints
A common tripup is the difference between an effects targetConstraints and applyConstraints.  
In this chapter I'll explain the difference and outline them with examples.  
The confusion comes from the fact that both applyConstraints and targetConstraints use TargetConstraint classes. applyConstraints and targetConstraints are different variables with different purposes.  

All status effects can have targetConstraints. Block, Demonize, Overburn, and Shroom all have a target constraint of Can be hit. This pretty much includes all units with health or scrap.  
This means that when trying to apply Block to an item, nothing will happen.

applyConstraints are unique to StatusEffectApplyX classes. These are used to determine if the effect can apply a status to the target. For example, Gigi's Cookie Box has the effect "On Card Played Add Scrap To Allies". This will add Scrap to all allies, but it's only meant to add Scrap to Clunkers. So it comes with an applyConstraint for Has Scrap. So it will only add Scrap to allies that already have Scrap.  
If this effect were to have a targetConstraint for Has Scrap, then Gigi's Cookie Box would not be able to have this effect, and instead being exclusive to cards that have Scrap.  

## Conclusion
TargetConstraints and ScriptableAmounts let you make your effects more dynamic and complex with little effort. They're useful tools to ensure functionally, or give greater control over the output.

Written by @absentabigail. Please reach out to me on the Wildfrost Discord server if you have problems with this tutorial, or have questions about it.