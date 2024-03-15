# CardUpgradeDataBuilder
`CardDataBuilder(WildfrostMod mod)`
- The builder for creating CardUpgradeData: charms and crowns

## Methods

### Create
`Create(string name)`
- Used to create an empty CardUpgradeData.
- name is the internal name for your card the game uses.

### CreateCharm
`CreateCharm(string name)`
- Similar to `Create(string name)` except that the CardUpgradeData has type `Charm` and can be found in the `"GeneralCharmPool"`.
- name is the internal name for your card the game uses.

### AddPools
`AddPools(string pool)`
- Used to add your card upgrade to a reward pool.
- pool is set to "GeneralCharmPool" by default.
- There is a version that uses RewardPool as the first argument.

### WithPools
`WithPools(params string[] pools)`
- Used to add your card upgrade to multiple reward pools.
- You can assign several pools by separating them with a comma (",").
- There is a version that uses RewardPool[] as its first argument.

### WithTier
`WithTier(int tier)`
- Used to determine the tier of your card upgrade, which determines its price in shops.
- Shops add 10 times a charm's tier to the base price.
- Typical range is between -3 and 3.

### WithImage
`WithImage(string img)`
- Used to set your card upgrade's sprite
- directory format for using this: Mods/ModName/images/test.png, `WithImage(test.png)`
- There is a variant that uses Sprites rather than their path strings
- if your images folder is called something other than "images" you can reference them manually and use the version that uses Sprites instead of strings

### WithTitle
`WithTitle(string title, SystemLanguage lang)`
- Used to set the displayed title of your card upgrade in the desired language.
- lang is set to SystemLanguage.English by default.
- There is a version of this method that takes a localized string as its only parameter.

### WithText
`WithText(string title, SystemLanguage lang)`
- Used to set the displayed description of your card upgrade in the desired language.
- lang is set to SystemLanguage.English by default.
- There is a version of this method that takes a localized string as its only parameter.

### WithType
`WithType(CardUpgradeData.Type type)`
- Used to set the type of your card upgrade.
- There are four type: None, Charm, Token, and Crown. 
- (I don't know what Token does)

### SetAttackEffects
`SetAttackEffects(params CardData.StatusEffectStacks[] efs)`
- Used to set the attack effects a card gains when your card upgrade is assigned to them.
- You can assign multiple StatusEffectStacks by separating them with a comma (",").

 ### SetEffects
`SetEffects(params CardData.StatusEffectStacks[] efs)`
- Used to set the starting effects a card gains when your card upgrade is assigned to them.
- You can assign multiple StatusEffectStacks by separating them with a comma (",").

### SetTraits
`SetAttackEffects(params CardData.TraitStacks[] efs)`
- Used to set the traits a card gains when your card upgrade is assigned to them.
- You can assign multiple TraitStacks by separating them with a comma (",").

### SetScripts
`SetScripts(params CardScript[] efs)`
- Used to set the scripts that run when your card upgrade is assigned to them.
- Useful for one-time modifications to the CardData.
- Ex: Durian Charm, Peppernut Charm.
- You can assign multiple CardScripts by separating them with a comma (",").

### SetConstraints
`SetConstraints(params TargetConstraint[] efs)`
- Used to specify the criteria a card must satisfy to be a valid target for your card upgrade.
- You can assign multiple TargetConstraint by separating them with a comma (",").

### SetBecomesTarget
`SetBecomesTarget(bool val)`
- Used to set whether or not your card upgrade will gain an attack stat if it did not have one already.
- By default, your card upgrade will not grant an attack stat.

### SetCanBeRemoved
`SetCanBeRemoved(bool val)`
- Used to set whether or not your card upgrade can be removed from cards.
- Only relevant for crowns.
- By default, card upgrades are not removeable.

### ChangeDamage
`ChangeDamage(int val)`
- Used to increase a card's attack by the given value.
- Can be negative.
- Using `WithSetDamage(true)` will cause this method to set a card's attack instead.
- When val is not 0, your card upgrade can only be placed on cards with an attack stat.

### ChangeHP
`ChangeHP(int val)`
- Used to increase a card's hp by the given value.
- Can be negative.
- Using `WithSetHP(true)` will cause this method to set a card's hp instead.
- When val is not 0, your card upgrade can only be placed on cards with an hp stat.

### ChangeCounter
`ChangeCounter(int val)`
- Used to increase a card's counter by the given value.
- Can be negative.
- Using `WithSetCounter(true)` will cause this method to set a card's counter instead.
- When val is not 0, your card upgrade can only be placed on cards with a counter.

### ChangeUses [Depreciated?]
`ChangeUses(int val)`
- Used to increase a card's uses [Depreciated?] by the given value.
- Can be negative.
- Using `WithSetUses(true)` will cause this method to set a card's counter instead.

### ChangeEffectBonus
`ChangeEffectBonus(int val)`
- Used to increase a card's effect values by the given value.
- Can be negative.
- Using `WithSetCounter(true)` will cause this method to set a card's effect values instead.
- When val is not 0, your card upgrade can only be placed on cards with effects that are boostable.

### WithSetDamage
`WithSetDamage(bool val)`
- Used to determine whether `ChangeDamage` adds to attack (val = false) or sets attack (val = true).
- By default, `ChangeDamage` adds attack.

### WithSetHP
`WithSetHP(bool val)`
- Used to determine whether `ChangeHP` adds to hp (val = false) or sets hp (val = true).
- By default, `ChangeHP` adds hp.

### WithSetCounter
`WithSetCounter(bool val)`
- Used to determine whether `ChangeCounter` adds to counter (val = false) or sets counter (val = true).
- By default, `ChangeCounter` adds counter.

### WithSetUses [Depreciated?]
`WithSetUses(bool val)`
- Used to determine whether `ChangeUses` adds to uses (val = false) or sets uses (val = true).
- By default, `ChangeUses` adds uses.

### IsCharm
`IsCharm(ChallengeData challenge, bool value)`
- Used to set your card upgrade as an unlockable charm.
- challenge is the ChallengeData of the challenge the player must complete to unlock the charm.
- value is set to true by default and determines whether the charm is unlocked from the beginning or not.
