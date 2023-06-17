Creating new currency is very simple, you can do it a few steps:
1. Go to `/plugins/CoinsEngine/currency/` folder.
2. Copy default `coins.yml` config file.
3. Rename it to your currency name, for example: `gems.yml`.
4. Open `gems.yml` and edit settings to something like this:
```yaml
Name: 'Gems'
Symbol: '⛀'
Format: '%amount%%currency_symbol%'
Command_Aliases: 'gems,gem'
Decimal: false
Permission_Required: false
Transfer_Allowed: true
Start_Value: 0
Max_Value: -1
Economy:
  Vault: false
```
5. If you want to make that currency as your primary economy, enable the `Vault` setting. (You must have [Vault](https://www.spigotmc.org/resources/34315/) installed and don't have any other economy plugin).
6. Do `/coinsengine reload`.
7. Enjoy!