The main plugin command name can be changed in the `config.yml`. By default it's `coinsengine` or `coe`.

**[]** - Optional, **<>** - Required

* `/coe [help]` - List of all plugin commands.
* `/coe reload` - Reload the plugin.
* `/coe reset <player>` - Reset player's balance for all currencies.
* `/coe migrate <plugin> <currency>` - Migrate player's data from specified plugin to specified currency.

## Currency Commands
Where `coins` is your custom currency command. In this example we will use the default one.

* `/coins give <player> <amount>` - Give coins to a player.
* `/coins take <player> <amount>` - Take coins off a player.
* `/coins set <player> <amount>` - Set coins for a player.
* `/coins balance [player]` - View [player's] coins balance.
* `/coins send <player> <amount>` - Send your coins to other player.
* `/coins top [page]` - View players with the most coins.