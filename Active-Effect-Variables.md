This is where you can find information regarding the various system variables that can be modified by active effects. Unless specified otherwise, all modifiers are assumed to support all change modes.

## Ability Scores
The ability scores all follow the same pattern. Replace *key* with the ability key.

**Ability keys:** str, int, dex, wis, con, cha

`system.abilities.key.total`

## Saving Throws
This one is a bit trickier, because the key will depend on the saving throw item. To find the key, open the item sheet for the saving throw you wish to target and find the value for **Save Type**.

**Change modes supported:** Add

`system.mod.save.key`

Saving throws also have an additional mod that applies to all saving throws.

`system.mod.save.all`

## Armor Class
There are several modifier variables related to armor class. It's important to understand that each is a modifier and not the AC value itself.

*Note: Ascending armor class (AAC) values always derive from descending armor class values. There is no manual entry of AAC.**

### AC
This is to add a modifier to the actor's armor class. It's important to understand that this is a modifier and not the AC itself.

`system.mod.ac`

Ranged AC is cumulative with non-ranged AC. That means the bonus applied to AC also goes to ranged. _This was done to preserve backwards compatibility._

`system.mod.rangedAc`

### Base AC
This is to add a modifier to the actor's base armor class, sometimes called naked AC. 

`system.mod.baseAc`

### Upgrade AC
This is an AC replacement modifier that only applies if the value is *better* than the existing AC. Better is defined as providing more protection.

`system.mod.upgradeAc`

Upgrade ranged AC is not cumulative with non-ranged (see rangedAc above).

`system.mod.upgradeRangedAc`


### Upgrade Ranged AC
It is possible for an actor's AC versus ranged attacks to be different than versus melee attacks. This is a ranged AC replacement modifier that only applies if the value is *better* than the existing ranged AC.

`system.mod.upgradeAc`

## Combat

### To-Hit and To-Hit Ranged
These modify melee and ranged attack rolls. 

Melee: `system.mod.combat.toHit`

Ranged: `system.mod.combat.toHitRanged`

### Self To-Hit and To-HitRanged
These modify melee and ranged attack rolls against the actor itself, instead of modifying attack rolls made against opponents.

Melee: `system.mod.combat.selfToHit`

Ranged: `system.mod.combat.selfToHitRanged`

### Melee and Ranged Damage
These modify melee and ranged attack damage.

Melee: `system.mod.combat.dmg`

Ranged: `system.mod.combat.dmgRanged`

### Damage Mitigation
There are several damage mitigation modifiers.

*Note: Not all of these are currently implemented.*

Melee and ranged physical damage: `system.mod.combat.selfDmg`

Breath damage: `system.mod.combat.selfDmgBreath`

Breath damage scaler: `system.mod.combat.selfDmgBreathScale` You can use this one to half damage by supplying a value of 0.5.

Magic damage: `system.mod.combat.selfDmgMagic`

Frost damage: `system.mod.combat.selfDmgFrost`

Fire damage: `system.mod.combat.selfDmgFire`

### Initiative

`system.mod.initiative`

### Wrestling

`system.mod.wrestling`