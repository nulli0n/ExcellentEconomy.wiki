**CoinsEngine** has support for the following plugins to migrate data from:
* **[PlayerPoints](https://www.spigotmc.org/resources/80745/)**
* **[Vault](https://www.spigotmc.org/resources/34315/)** (you must have an economy plugin that uses Vault API)

To migrate player data, simply run command `/coinsengine migrate <plugin> <currency>` Where **[plugin]** is plugin name (see above), **[currency]** is CoinsEngine currency name (identifier) to migrate data to.

<blockquote>
⚠ <b>WARNING:</b> All current player data for specified currency will be <b>overriden</b>!!!
</blockquote>

<blockquote>
<b>Note:</b> On period of migration, you must have the plugin (you migrate from) installed on the server!
</blockquote>