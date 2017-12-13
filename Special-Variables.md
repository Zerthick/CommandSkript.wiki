In addition to regular constants and variables, CommandSkript also includes special environment variables that cannot be assigned, but can be read.  All special variables are accessed like any other, however they are prefixed with an underscore `_` character.

The following Special Variables are available:

| ID  | Explanation  |
|---|---|
| `_ARGS` | List containing strings representing any arguments passed to the skript, _ARGS[0] represents the first argument, _ARGS[1] the second, and so on. |
| `_PLAYER_NAME` | If the executor of the skript is a player, contains a String of the player's name |
| `_PLAYER_UUID` | If the executor of the skript is a player, contains a String of the player's UUID |
| `_PLAYER_BAL` | If the executor of the skript is a player and an economy plugin is installed, contains a Number of the player's balance |
| `_WORLD_NAME`  | If the executor of the skript is locatable (player, command block), contains a String of the name of executor's current world |
| `_WORLD_UUID`  | If the executor of the skript is locatable (player, command block), contains a String of the UUID of executor's current world |
