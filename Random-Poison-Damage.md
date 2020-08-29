# Random Poison Damage


## Description
This little edit makes the amount of damage dealt to a pokemon by poison outside of battle a random number in a given range. Furthermore, the minimum and maximum values can be absolute or a percentage of each pokemon maximum HP.

## Installation
### Manually
1. Open **include/random.h** and add the following lines anywhere between `#ifndef GUARD_RANDOM_H` and `#endif // GUARD_RANDOM_H`:
```C
u16 RandRange(int min, int max);
f32 RandRangeF(float min, float max);

#define MAX_RAND_16 0xFFFF
```

2. Open **src/random.c** and add the following lines at the end:
```C
u16 RandRange(int min, int max)
{
    return Random() % (max - min + 1) + min;
}

f32 RandRangeF(f32 min, f32 max)
{
    return (f32)Random() / MAX_RAND_16 * (max - min) + min;
}
```

3. Open **include/constants/field_poison.h** and add the following lines anywhere between `#ifndef GUARD_CONSTANTS_FIELD_POISON_H` and `#endif //GUARD_CONSTANTS_FIELD_POISON_H`:
```C
#define MIN_PSN_DAMAGE 5
#define MAX_PSN_DAMAGE 20
// If set to a "falsy" value (FALSE or 0), MIN and MAX will be applied as absolute damage
// If set to a "truthy" value (anything else), MIN and MAX will be applied as percentage
#define PSN_DEALS_PERCNT TRUE
// If set to 0, your pokemon will faint from poison outside battle
// If set to any positive number, your pokemon will survive poison with that ammount of HP
#define PSN_REMAINING_HP 0
```
**Note**: Comments (lines starting with `//`) are optional and can be left out.

4. Open **src/field_poison.c** and apply following changes:
* Find `#include "pokenav.h"` and add below: `#include "random.h"`.
* Inside `MonFaintedFromPoison` function find a line similar to `if (IsMonValidSpecies(pokemon) && GetMonData(pokemon, MON_DATA_HP) == 0 && GetAilmentFromStatus(GetMonData(pokemon, MON_DATA_STATUS)) == AILMENT_PSN)` and replace it with `if (IsMonValidSpecies(pokemon) && GetMonData(pokemon, MON_DATA_HP) == PSN_REMAINING_HP && GetAilmentFromStatus(GetMonData(pokemon, MON_DATA_STATUS)) == AILMENT_PSN)`.
* Find `s32 DoPoisonFieldEffect(void)` function and add these lines before it:
```C
u32 CalcPsnDamage(struct Pokemon *pokemon)
{
    u32 max_hp = GetMonData(pokemon, MON_DATA_MAX_HP);

    if (PSN_DEALS_PERCNT)
    {
        max_hp = GetMonData(pokemon, MON_DATA_MAX_HP);
        return RandRangeF(MIN_PSN_DAMAGE, MAX_PSN_DAMAGE) * (float) max_hp / 100;
    }

    return RandRange(MIN_PSN_DAMAGE, MAX_PSN_DAMAGE);
}
```
* Now go inside `DoPoisonFieldEffect` function, search for a line like this `if (hp == 0 || --hp == 0)` and replace it with:
```C
hp -= min(CalcPsnDamage(pokemon), hp - PSN_REMAINING_HP);
if (hp == PSN_REMAINING_HP)
```
* That's all folks! You may use it with default values or proceed to [customisation](https://github.com/franagustin/pokeemerald/wiki/Random-Poison-Damage#customisation).

## Using Git
As an alternative to manual installation, you can take advantage of Git and easily include this changes to your project. Compatibility with vanilla pokeemerald is guaranteed, however if you have already started working on your project, there could be merge conflicts. Don't be afraid of them and try it anyway!

1. Open the terminal inside your project's folder.
1. Add this repository as a remote source: `git remote add random-poison-damage https://github.com/franagustin/pokeemerald`.
1. Merge your branch with random-poison-damage branch from this repository (you can replace `master` with any branch you want): `git merge master random-poison-damage/random-poison-damage`.
1. If everything went alright, your project will have implemented this feature.
1. If there are some merge conflicts, solve them and then make a commit.
1. Now you can push to your own repository again.
1. Optionally, you may remove this repository from your remote list: `git remote remove random-poison-damage`.

### Known Merge Conflicts
#### Surviving Poison with 1 HP
If you have implemented [this method](https://www.pokecommunity.com/showpost.php?p=10068565&postcount=32) to survive poison outside of battle with 1 HP, you will certainly have the following two merge conflicts. To solve them, just **accept incoming changes** and afterwards take a look to the [customisation's](https://github.com/franagustin/pokeemerald/wiki/Random-Poison-Damage#customisation) instructions for [surviving poison](https://github.com/franagustin/pokeemerald/wiki/Random-Poison-Damage#surviving-poison-outside-of-battle).

<p align="center">
  <img src="https://i.imgur.com/AYuBm6q.png">
  <img src="https://i.imgur.com/HPVtkI9.png">
</p>

### Any other merge conflicts
If your merge conflicts aren't listed here, you can reach me out by creating an issue on this repository or by any contact method listed below.
**I will help you solve them and we can add them to the list.**


## Customisation
Certain aspects of this feature can be easily set up by just changing some few lines in **include/field_poison.h**.

### Damage range
There are two configurations which can be changed to edit the amount of damage dealt: minimum and maximum (both are included).
Find the following lines and edit the numbers at the end with whichever value you prefer:
```C
#define MIN_PSN_DAMAGE 5
#define MAX_PSN_DAMAGE 20
```
Remember these values are used for **both** absolute and percentage damage.

### Absolute or percentage damage
Based on this configuration, the value calculated within the previous range would be either subtracted directly from the pokemon's HP or as a percentage of its maximum HP.
* If set to a "falsy" value (FALSE or 0), MIN and MAX will be applied as absolute damage.
* If set to a "truthy" value (anything else), MIN and MAX will be applied as percentage.

The setting is:
```C
#define PSN_DEALS_PERCNT TRUE
```

### Surviving poison outside of battle
This mechanic introduced in the fourth generation games lets your pokemon heal from poison when they reach 1 HP. For the sake of simplicity, this repository also provides a setting to implement this feature -without any text edits-.
* If set to 0, your pokemon will faint from poison outside battle.
* If set to any positive number, your pokemon will survive poison with that amount of HP.

The setting is:
```C
#define PSN_REMAINING_HP 0
```


## Contact
Do you have any advices? Are merge conflicts driving you nuts? Did you find any bug while using it? **Don't lose your mind! Just reach me out and [we'll work it out](https://www.youtube.com/watch?v=Qyclqo_AV2M).**

### Contact methods
1. **Discord**: 💙 Franco 💙#9525
1. **E-Mail**: francokuchiki@gmail.com
