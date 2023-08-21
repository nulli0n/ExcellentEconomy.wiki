Here is the list of all plugin permissions.

* `coinsengine.*` - Access to all plugin functions.
* `coinsengine.currency.*` - Grants access to all currencies.
    * `coinsengine.currency.[currency]` - Grants access to specified currency.
* `coinsengine.command.*` - Access to all plugin commands.
    * `coinsengine.command.currency.give` - Access to **/[currency] give** command.
    * `coinsengine.command.currency.set` - Access to **/[currency] set** command.
    * `coinsengine.command.currency.take` - Access to **/[currency] take** command.
    * `coinsengine.command.currency.balance` - Access to **/[currency] balance** command.
    * `coinsengine.command.currency.balance.others` - Access to **/[currency] balance** command on other players.
    * `coinsengine.command.currency.send` - Access to **/[currency] send** command.
    * `coinsengine.command.currency.top` - Access to **/[currency] top** command.
    * `coinsengine.command.reset` - Access to **/coinsengine reset** command.
    * `coinsengine.command.wipe` - Access to **/coinsengine wipe** command.
    * `coinsengine.command.migrate` - Access to **/coinsengine migrate** command.
    * `coinsengine.command.reload` - Access to **/coinsengine reload** command.