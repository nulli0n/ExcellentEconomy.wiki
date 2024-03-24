If you want to add **CoinsEngine** as dependency to your project, you have to install it from .jar to your local maven repository:
```bat
mvn install:install-file -Dfile=CoinsEngine.jar -DgroupId=su.nightexpress.coinsengine -DartifactId=CoinsEngine -Dversion={VERSION} -Dpackaging=jar -DgeneratePom=true
```

And then add it to your **pom.xml**:
```xml
<dependency>
    <groupId>su.nightexpress.coinsengine</groupId>
    <artifactId>CoinsEngine</artifactId>
    <version>{VERSION}</version>
</dependency>
```

<blockquote>
⚠ <b>Note:</b> Don't forget to change <b>{VERSION}</b> to actual version of CoinsEngine in both codes above.
</blockquote>


# API Usage
```java
Currency currency = CoinsEngineAPI.getCurrency("coins"); // Get currency called 'coins'.
if (currency == null) return; // Make sure this currency exists.

double balance = CoinsEngineAPI.getBalance(player, currency); // Get player's balance.

CoinsEngineAPI.setBalance(player, currency, amount); // Set player's balance for that currency.

CoinsEngineAPI.addBalance(player, currency, amount); // Add specified amount to player's balance of that currency.

CoinsEngineAPI.removeBalance(player, currency, amount); // Remove specified amount from player's balance of that currency.

CoinsUser user = CoinsEngineAPI.getUserData(player); // Get player's data by player object.

CoinsUser user = CoinsEngineAPI.getUserData(playerName); // Get player's data by player name. Make sure to check it for NULL.

CoinsUser user = CoinsEngineAPI.getUserData(uuid); // Get player's data by player UUID. Make sure to check it for NULL.

CoinsEngineAPI.getCurrencyManager().registerCurrency(myCurrency); // Register custom Currency.
```