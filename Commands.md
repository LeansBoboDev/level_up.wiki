If you are removing the mod consider using the command ``resetplayerstatus`` and ``resetplayerlevels``

Some commands for handling the LevelUP system, only players with root privileges can use it or server console.

The ``name`` can be the player name or the player UID

In cases the level have spaces like: ``Leather Armor`` you need to remove the spaces: ``LeatherArmor``

``Execute without the commas``
- /levelup changeexperience "level" "name" "exp" => change the player experience to a desired experience
- > /levelup changeexperience Bow test 1000
- /levelup changeexperience "level" "proficiency" "name" "exp" => change the player sub level (proficiency) experience to a desired experience
- > /levelup changeexperience Smithing Knife test 1000
- /levelup addexperience "level" "name" "exp" => add experience to the player
- > /levelup addexperience Bow test 1000
- /levelup reduceexperience "level" "name" "exp" => remove experience from the player
- > /levelup reduceexperience Bow test 1000
- /levelup resetplayerstatus "name" "optional: status type" "optional: quantity" => reset player status, used when you remove the mod and player earnes a lot of harvest quantity or ore drops. If "status type" is omitted every status below is reset to its default value. If "quantity" is omitted the status is reset to its default value instead of an arbitrary one, if provided the status is set to that exact value (not a multiplier).
- > /levelup resetplayerstatus test
- > /levelup resetplayerstatus test oreDropRate 0.5
- Valid status types and their default value: ``oreDropRate`` (0.5), ``animalLootDropRate`` (0.5), ``aimingAccuracy`` (0.7), ``forageDropRate`` (1.0), ``regenSpeed`` (1.0)
- /levelup resetplayerlevels "name" => reset all levels to 0, to the player
- > /levelup resetplayerlevels test