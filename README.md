# CK3AggressiveArmies

Makes AI armies in offensive wars look for the enemy army first instead of wandering between
objectives.

**Game:** Crusader Kings 3 1.16.* · **Workshop ID:** `3474011300`

## What it changes

`common/ai_war_stances/00_ai_war_stances.txt` redefines the `attacker_offensive` stance:

- `side = attacker`, `behaviour_attributes.stronger = yes`, `enemy_unit_priority = 100`.
- Objectives: `enemy_unit_province` 500 (areas: wargoal, primary attacker), `wargoal_province`
  300, `enemy_capital_province` 150, `enemy_province` 100, `enemy_ally_province` 75,
  `capital_province` 50, `province` 25; secondary `defend_wargoal_province` 5.

The `### HARD CODED - DO NOT REMOVE ###` header the game expects is preserved.

## Notes

- The file replaces vanilla `00_ai_war_stances.txt` and declares only `attacker_offensive`, so
  any other stance the vanilla file defines is not present in this copy.
- `thumbnail.png` is the Workshop image.

## Installation

Copy the folder into the game's user mod directory and enable it in the Paradox launcher:

```
%USERPROFILE%\Documents\Paradox Interactive\Crusader Kings III\mod\<FolderName>\
```

`descriptor.mod` must stay at the root of the folder.

## License

Released under the MIT License (see `LICENSE`). Game assets, vanilla script files and trademarks
remain the property of their respective owners; only the changes made here are MIT.
