# Battle Mechanics

## Actions:
* LMB click: Basic melee attack
* LMB hold: Heavy melee attack (uses charges)
* RMB click: Parry (against melee attacks)
* RMB hold: Block/Absorb
* RMB hold + LMT click: Ranged attack/spell (uses charges)

## Attacks:
### Base Attack Types:
#### Physical Atttacks
* They can come with or without elements.
* They have base damage and block penetration.
* Only the base damage is able to penetrate a block.
* When parried, also completely negates physical damage.
#### Magical Attacks
* Always comes in with element.
* Don't have any base damage.
* And don't have a block penetration.

### Attack Types:
#### Light Attack
* Can be enhanced by elemental charges saved up.
* But will never actually consume elemental charges.
* Also, elemental properties cannot be absorbed (They are too weak).
#### Charged Attack
* Can use charges.
* Number of charges consumed is based on the charge time.
* When consuming multiple charges, elements the last consumed element might fuse with the next one.
* Attack is based on the main element.
* Can have sub-elements to enhance the attack.
* Enhancement effect is different for each attack. Example:
   * A fireball attack might increase in size and damage, while also adding the sub-elemental properties.
   * A fireball attack might increase in size, each fireball adopting the element of the sub-element.

### Attack Range Types:
#### Melee attacks
* When parried, applies stun to the enemy.
#### Ranged/Projectiles Attacks
* When parried, reflects the projectile towards your crosshair

## Elements
There are two types of elements:
### Base Elements:
* Take up exactly one charge slot.
* Thus they can't be split up when absorbed.
* Can be combined into fused elements.
### Fused Elements:
* Are made of multiple base elements.
* Take up multiple charge slots, based on the number of base elements used.
* When only partially absorbed (not enough free charges left), it will be split into parent elements.
   * Only sub-elements can be split. Main elements have to be absorbed fully.
   * The parent element could either be a base element, or another fused element.

## Absorb mechanics:
### Charges
* The number of available slots for charges are based on your level/progression
* While having charges, basic melee attacks are enhanced
* Each element will have a different effect on your melee attacks
* Charges will dissipate over time if not used, even when not attacking.
* Charges can be used to perform heavy melee attacks or ranged/spell attacks
* The number of charges used and the effect, as well as the style of attack will be different based on the combination of charges you have
* If more elements are absorbed than free charges are left, damage damage of the exceeding elements will go through.

# Progression System
## How to Progress
### Idea 1 - Training
* Your character will improve automatically while performing certain actions
* Progression is based on the number of actions you have performed for that category
* There are three categories to progress trough:
  * (Basic) melee attack
  * Blocking/Absorption
  * Elemental Properties (one for each element)

### Idea 2 - Story progression
* Your character improves automatically with story progress.
* New traits and effects are unlocked based on your story progression.

### Idea 3 - Triggers
* Your character improves by activating certain triggers within the world. Examples:
  * Defeating certain powerful enemies in the world that do not respawn (bosses or minibosses).
    * Your abilities might progress according to what abilities the enemy used. (Melee / Block / Elemental)
  * Doing certain (not repeatable) mini-quests.
  * Collection of certain items.
* Defeating a "level boss" grants you an additional charge slot.
* Progression could be a mix of direct additional traits (e.g. when killing a boss) and exp based systems (e.g. collecting an exp items)

## Effects of Progression
### Melee Attack Progression:
* Improve by attacking enemies with your basic melee attack
* Increases Damage
* (optional) Increases Attack Speed
* Increases Combo
* Increases effect of elemental properties

### Blocking/Absorption Progression:
* Improves by absorbing ranged attacks and parrying melee attacks
* Decreases the time until a charge dissipates
* Increases the number of total charges
* Decreases damage taken by blocking melee attacks or exceeding your absorption charges
* (optional) decreases global damage

### Elemental Properties:
* Each element has it's own progression with it's own effects
* Improves by using that element in a heavy melee attack or in a ranged/spell attack
* Increases effectiveness of the attacks, based on the particular attack (e.g. increases damage)
* Gain additional effects for your spells (e.g. leave a firetrail after shooting a fireball)