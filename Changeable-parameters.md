**To edit your subclass, you must follow next sequence:**

> * Name your `.yml` text file. For example, `Tank.yml`.  
> * Try to avoid spaces in the name of the `.yml` text file.  
> * Everything in the initial config must be in the `.yml` text file.  
***
#  `string_options:` for strings
string options support text, numbers and any written type of characters except parsing characters.  
These include: [;] ["] [:] etc. `string_options:` includes:

Complete string configuration:
```
string_options:
  GotClassMessage: You are a tank.
  AbilityOnCooldownMessage: Wait for {cooldown} seconds to activate {ability}.
  HelpMessage: You re tough and almost unkillable.
  Badge: Tank
  BadgeColor: crimson
  CustomInfo: Strong Unit
  Nickname: Sgt.{name}
```
Each option presented below:

## **Messages and info configuration**  
>  * `GotClassMessage: X` is a broadcast that will appear on screen of a player with current subclass, where X is a text that will be shown.
>  * `HelpMessage: X` is a message that will be sended in player console [~] when subclass will be given, where X is a text for message.
>  * `AbilityOnCooldownMessage: X` is a broadcast that will appear when you try to activate ability/ers on cooldown, where X is a message that will appear on player screen.  
>  * `OutOfAbilityUses: X` is a broadcast that will appear when subclass runs out of available abilities. 

1. `AbilityOnCooldownMessage:` supports `{ability}` for ability name and `{cooldown}` for time left until ability will be available again.
2. `OutOfAbilityUses:` requires `max_ability_uses:` option to be presented in subclass config.

>  * `Badge: X` is a custom badge for a subclass, that will be shown in a playerlist or visually under nickname of a player, where X is a name for badge.
>  * `BadgeColor: X` is a color for a subclass badge..
>  * `Nickname: X` is a custom nickname for a subclass, that will be shown in a playerlist or visually instead of real player name, where X is a name for player.  

1. `Nickname:` supports `{name}` for adding current name into nickname. Example: `Dr.{name}`
2. `BadgeColor:` supports only **server groups** colors from [this link](https://en.scpslgame.com/index.php/Docs:Permissions)

>  * `CassieMessage: X` is a subclass spawn CASSIE message, where X is a CASSIE available word that will be voiced when the subclass will spawn.
>  * `CassieMessageSubtitles: X` where X is a subtitle for `CassieMessage:` option, that will appear on the screen when CASSIE is played.  
Be careful, since that option should be close to original message.
>  * `CassieDeathMessage: X` is an equivalent of the `CassieMessage: X` but will be triggered after the death of the subclass.  
>  * `CassieDeathMessageSubtitles: X` is an equivalent of the `CassieMessageSubtitles: X` but will be shown after the death of the subclass.

1. List of all available CASSIE words [on this link](https://steamcommunity.com/sharedfiles/filedetails/?id=1577299753)  
***

#  `int_options:` for integer options.
integer options only support specific integer numeric values. `int_options:` includes:

## **Basic stats configuration**  
>  * `MaxHealth: X` where X is the numeric value of the maximum health the class can have.  
>  * `HealthOnSpawn: X` where X is the numeric value of the health the class will have when it appears.  
>  * `MaxArmor: X` where X is the numerical value of the maximum AHP armor the class can have.   
>  * `ArmorOnSpawn: X` where X is the numerical value of AHP armor, which the class will have at the time of appearance. 

**`MaxArmor: X` and `ArmorOnSpawn: X` can be skipped or not used.**  
**Note:** Values may be lower than the standard value, making that subclass health and armor initially reduced.

> ## **Class maximum spawns configuration**  
>  * `MaxAlive: X` where X is the maximum number of alive roles with this subclass. When the number of alive subclasses with the number `X` hits, this subclass will stop being given to players in the round until one alive subclass dies, forceclassed etc.  
>  * `MaxSpawnPerRound: X` where X is the maximum number of appearances of this class in the round. When `X` subclasses of this type appear in a round, it will stop being given out entirely until a new round starts. 