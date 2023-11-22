The main plugin command name can be changed in the `config.yml`. By default it's `coinsengine` or `coe`.

Command flag **-s** (silent) will execute command without notification to a player.

**[]** - Optional, **<>** - Required

* `/coe [help]` - List of all plugin commands.
* `/coe reload` - Reload the plugin.
* `/coe reset <player>` - Reset player's balance for all currencies.
* `/coe wipe <currency>` - Reset currency data for all players.
* `/coe migrate <plugin> <currency>` - Migrate player's data from specified plugin to specified currency.

## Currency Commands
Where `coins` is your custom currency command. In this example we will use the default one.  
Flag `-nosave` will prevent force save of player's data after command execution.

* `/coins give <player> <amount> [-s] [-nosave]` - Give coins to a player.
* `/coins take <player> <amount> [-s] [-nosave]` - Take coins off a player.
* `/coins set <player> <amount> [-s] [-nosave]` - Set coins for a player.
* `/coins balance [player]` - View [player's] coins balance.
* `/coins payments [player] [-s]` - Toggle [player's] coins payments acception.
* `/coins send <player> <amount>` - Send your coins to other player.
* `/coins exchange <currency> <amount>` - Exchange coins for other currency.
* `/coins top [page]` - View players with the most coins.