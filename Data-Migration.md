**CoinsEngine** has support for various plugins to migrate data from:
* **[PlayerPoints](https://www.spigotmc.org/resources/80745/)**
* **GamePoints**

To migrate player data, simply run command `/coinsengine migrate <plugin> <currency>` Where **[plugin]** is plugin name (see above), **[currency]** is currency identifier to migrate data to.

<blockquote>
⚠ <b>Note:</b> On period of migration, you must have the plugin (you migrate from) to be installed on the server!
</blockquote>

<blockquote>
⚠ <b>Note #2:</b> Users, that are already exists in the CoinsEngine database, will not be migrated!
</blockquote>