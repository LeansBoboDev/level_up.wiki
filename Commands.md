Some commands for handling the LevelUP system, only players with root privileges can use it or server console.

"level" first character needs to be in upper case!

``Execute without the commas``
- /levelup changeexperience "level" "name" "exp" => change the player experience to a desired experience
- > /levelup changeexperience Bow test 1000
- /levelup addexperience "level" "name" "exp" => add experience to the player
- > /levelup addexperience Bow test 1000
- /levelup reduceexperience "level" "name" "exp" => remove experience from the player
- > /levelup reduceexperience Bow test 1000
- /levelup resetplayerstatus "name" "optional: status type" "optional: quantity" => reset player status, used when you remove the mod and player earnes a lot of harvest quantity or ore drops
- > /levelup resetplayerstatus test
- > /levelup resetplayerstatus test oreDropRate 0.5
- /levelup ressetplayerlevels "name" => reset all player levels to 0
- > /levelup resetplayerlevels test