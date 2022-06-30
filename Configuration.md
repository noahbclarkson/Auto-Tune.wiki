# Auto-Tune Configuration
> Auto-Tune's configuration options explained.
## ```time-period```
The period of time in minutes that the prices of items update. Maximum buys and sells are also reset each time period. Increasing this options makes the server economy more stable but makes items slower to respond to changes. If you have lots of players on your server you can decrease this value.

## ```volatility```
The maximum percentage change in price a shop can have in a time period. This can be increased for high player counts and decreased for lower ones as higher values make the economy more unstable but more adaptable.

## ```minimum-players```
This option can be incredibly useful for servers suffering from exploits and unstable prices. It stops price updates until there are at least the minimum players online. This is beneficial as it means small groups of players all online at the same time can't influence prices until more players are online. You should probably increase this if you have more than a small handful of players.

## ```interest```
This is the servers interest rate per minute for loans. You can increase this if players are loaning a lot of money and buying items. However, on most Minecraft servers the problem is excessive selling and not buying. This encourages players to buy items from the shop and invest in farms etc.

## ```port```
The port of the integrated web server.

## ```background```
The default item for the background for GUIs.

## ```log-level```
The log-level for Auto-Tune. Auto-Tune will print all logs at or above this level in this order:
```SEVERE, WARNING, INFO, CONFIG, FINE, FINER, FINEST, ALL```

## ```locale```
The locale for your server. This setting influences the way percentages, currencies and numbers in general are formatted.

