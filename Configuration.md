#   Configuration

The config.yml file is where Auto-Tune can be configured.

##  General Settings

#### ```api-key: <String>```

API key given on signup.

You can get one by opening a ticket on the discord: | [![Discord](https://img.shields.io/discord/748222485975269508.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://discord.gg/bNVVPe5) |

This option must be set before anything or the plugin will not work.

This is cAsE-sEnSiTiVe.

#### ```email: <String>```

The email used when signing up for an Auto-Tune API key.

You can get one by opening a ticket on the discord: | [![Discord](https://img.shields.io/discord/748222485975269508.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://discord.gg/bNVVPe5) |

This option must be set before anything or the plugin will not work.

This is cAsE-sEnSiTiVe.

#### ```web-server-enabled: <Boolean>```

Enable or disable the integrated web-server. 

The integrated web server allows players to access historical item prices and other data through [/trade](https://github.com/Unprotesting/Auto-Tune/wiki/Trade-Command).

There are two web-pages that run off of your own server; 'trade' and 'trade-short'

The 'trade' web-page is located at ```https://<your-server-ip>:<port>/trade.html```. This shows item prices from the server starting.

The 'trade-short' web-page is located at ```https://<your-server-ip>:<port>/trade-short.html```. This shows item prices from the server for the last 24 hours of active time-periods (by default) but is configurable using the 'maximum-short-trade-length' option below.

The files for this server is located at ```plugins/Auto-Tune/web/``` if you would like to change them feel free too.

#### ```port: <Integer>```

Port for integrated Web Server (If enabled).

This shouldn't need to be changed unless it conflicts with one of your existing ports or your server-hosting service has allocated you a certain port.

If your using a server-hosting service you may need to 'create' a port in your servers panel.

#### ```maximum-short-trade-length: <Integer>```

The maximum length in data points that the trade-short.html will show (this doesn't affect data).

For example, when the time-period is set to 10, 144 is a full day/24 hours.

Change this option if you want to see a different amount of data points in the trade-short.html web-server.

You may want to change this if you change the 'time-period' option.

#### ```time-period: <Integer>```

Time Period in minutes

This is the update rate for the Auto-Tune algorithm in minutes.

This is one of the most important values for determining the success of the economy. The value should be calculated taking in to account a number of factors:
    - Average player count. (Set time-period higher if player-count low).
    - Maximum and minimum volatility. (Set time-period higher if max and minimum volatility is high).
    - Amount of items in shop. (Set time-period higher if there are a lot of items in the shop).
    - General engagement with the shop/economy (Set time-period higher if there is not much engagement)

Not only does choosing a higher time period make historical prices better to read it also limits exploitability; if the price updates once an hour instead of once every minute. Players mass selling/buying items can't impact the economy as easily as there is more time for other players to react and push the price in the other direction.

If you have a private server with only a couple of players on at a time this should be set very high.

Here are some examples of good choices for time-periods based on a servers specifications/settings:

- ##### Server 1

    - Player-Count: 25-75 concurrent players
    - Maximum-Volatility: 0.5
    - Minimum-Volatility: 0.05
    - Amount of items in shop: 100

    Suitable time-period setting: 3-5

- ##### Server 2

    - Player-Count: 0-5 concurrent players
    - Maximum-Volatility: 0.5
    - Minimum-Volatility: 0.025
    - Amount of items in shop: 125

    Suitable time-period setting: 30-45

- ##### Server 3

    - Player-Count: 3-10 concurrent players
    - Maximum-Volatility: 0.5
    - Minimum-Volatility: 0.025
    - Amount of items in shop: 25

    Suitable time-period setting: 15-20

- ##### Server 4

    - Player-Count: 10-20 concurrent players
    - Maximum-Volatility: 2.50
    - Minimum-Volatility: 0.1
    - Amount of items in shop: 75

    Suitable time-period setting: 30-40

#### ```background: <String>```

GUI Shop Menu background

The type of item that is displayed in the background when running the [ShopCommand](https://github.com/Unprotesting/Auto-Tune/wiki/Shop-Command)

Items use the [Spigot Material Format](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

#### ```auto-sell-update-period: <Integer>```

How often auto-sell updates in ticks.

To disable auto-selling remove players permission ```at.autosell```.

Setting this too low can lag your server but setting this too high can look weird.

A setting of anywhere between 10-30 should be fine.

#### ```auto-sell-profit-update-period: <Integer>```

How often auto-sell profits update in ticks.

To disable auto-selling remove players permission ```at.autosell```.

Setting this too low will remined players of the money they have recieved by autoselling too often but setting this too high won't remind player about their autoselling enough.

A setting of anywhere between 1000-2000 should be fine.

#### ```number-format: <String>```

Global number format.

Defines the way values such as prices are formatted for players.

To add more zeros simply set this to something like ```###,###,###,##0.00000```.

'0's mean that place will either be a number or a zero.

'#'s mean that place will either be number or empty.

For example with a number format of ```###,###,###,##0.00``` '123456.789' will be formatted to '123,456.78'.

#### ```enable-enchantments: <Boolean>```

Enable Enchantments

Choose whether to disable enchantments.

Smaller servers should do this as enchantments have low liquidity and thefore can be exploited on small servers.

##  Pricing Model Settings

#### ```sell-price-difference: <Double>```

The default percentage difference in sell price to buy price.

This option is another important setting for determining the success of the economy.

Setting this too high will mean the difference in the sell-price to the buy price will be so high that players wont want to interact with the economy. On the other hand, setting this too low will mean players can make money if the price changes only a slight amount. This is good on very large servers but most of the time on small servers this change in price is caused by the person making profit of it. This is exploitation but can be limited by increasing this setting. This option should be increased for the same reasons the 'time-period' setting should be increased (see above).

Additonally, this option is linked to the `sell-price-difference-variation` veraibles (see below). As the ending value for sell-price difference variation. 

#### ```max-volatility: <Double> | min-volatility: <Double>```

These two settings determine the maximum and minimum changes in price for items each time period.

Maximum volatility is the maximum percentage change in price per time-period.

Minimum volatility is the minimum percentage change in price per time-period.

These are some of most important values for determining the success of the economy. 

Setting these values to high can lead to exploitation as prices change faster than other players/the general market can react and thefore players can mass-sell/buy items to push the prices quickly in certain directions.

To fix this its a good idea to keep your volatlity settings generally quite low. 

This option should be decreased for the same reasons the 'time-period' setting should be increased (see above).

Minimum volatility is an option because it forces the algorithm to choose a direction for that time period but a value of over a (1/10) of the maximum volaitlity is not recommended. 

The equation used for determing prices is as follows:

```x = data-selection-buys-value```

```y = data-selection-sells-value```

If x is greater than y:

```new-price = old-price + old-price * maximum-volatilty% * (x(x+y)) + old-price * minimum-volatility%```

If y is greater than x:

```new-price = old-price + old-price * maximum-volatilty% * (y(x+y)) + old-price * minimum-volatility%```

##  Data Selection Settings

#### ```data-selection-m: <Double> | data-selection-z: <Double> | data-selection-c: <Double>```

These values create the data-selection-algorithm Auto-Tune uses to prioritise recent data.

They form themselves into the equation y=m(x^z)+c.

When setting your data selection algorithim use a site such as [Desmos](https://www.desmos.com/calculator).

When m = 0.05, z = 1.75, c = 0.55, data is proritised as follows:

- ##### Time Period (t-1): 
    - x = 0, y = 0.550 (Rounds to 1, (t-1) is counted once)
    - x = 1, y = 0.600 (Rounds to 1, (t-1) is counted twice)
    - x = 2, y = 0.718 (Rounds to 1, (t-1) is counted three times)
    - x = 3, y = 0.892 (Rounds to 1, (t-1) is counted four times)
    - x = 4, y = 1.116 (Rounds to 1, (t-1) is counted five times)
    - x = 5, y = 1.386 (Rounds to 1, (t-1) is counted six times)
- ##### Time Period (t-2)
    - x = 6, y = 1.700 (Rounds to 2, (t-2) is counted once)
    - x = 7, y = 2.056 (Rounds to 2, (t-2) is counted twice)
    - x = 8, y = 2.453 (Rounds to 2, (t-2) is counted three times)
- ##### Time Period (t-3)
    - x = 9, y = 2.888 (Rounds to 3, (t-3) is counted once)
    - x = 10, y = 3.36 (Rounds to 3, (t-3) is counted twice)

This makes recent data play a larer role with determining new prices whilst still factoring in old buy/sells.


##  Other Econonomy Settings

#### ```update-prices-threshold: <Integer>```

Minimum players needed, to be online, for prices to update.

This is linked to 'ignore-afk' (see below).

Setting this to 0 will lead to prices updating when no players are online. This makes no sense as its gauranteed that no players are interacting with the economy. 

Larger servers can set this higher than 1. If you consistently get players setting this higher can mean in times in low activity prices dont change. Which limits exploitation.

#### ```currency-symbol: <String>```

The symbol that appears before all currency.

This is purely cosmetic, and is most likely determined by your servers country (if it has one).

#### ```sell-price-difference-variation-enabled: <Boolean> | sell-price-difference-variation-start: <Double>```

Enable sell price difference variation to ease out sell price variation

This is linked to 'sell-price-difference' (see above).

The 'sell-price-difference-variation-enabled' setting means the global default sell-price-difference will change from the 'sell-price-difference-variation-start' value to the 'sell-price-difference' value over time using the 'sell-price-variation-time-period' and 'sell-price-variation-update-period' options below.

#### ```sell-price-difference-variation-time-period: <Integer> | sell-price-difference-variation-update-period: <Integer>```

Options for configuring the time it takes to reach the default sell-price-difference setting from the 'sell-price-difference-variation-start' settings.

The 'sell-price-variation-time-period' setting determines the time in minutes until the sell-price-difference reaches the value set by 'sell-price-difference'.

The 'sell-price-variation-update-period' setting determines the update rate for the sell-price-difference-variation in minutes. Theres no point changing this unless you drastically change the 'sell-price-variation-time-period' setting.

#### ```inflation-enabled: <Boolean>```

Enable forced inflation in the economy.

This is linked to the 'inflation-method', 'dynamic-inflation-time-period', 'dynamic-inflation-value' and 'static-inflation-value' values (see below).

A level of inflation in the economy is a good thing. It means players will be tempted to buy items to take advantge of the general increases in price in the future. It essentially means players will "buy-it-now" instead of waiting.

It also helps to "level-out" the economy as the value of money falls, rich players lose out which balances the economy for poorer players.

#### ```inflation-method: <String>```

The way inflation is implemented.

Inflation method can be 'Dynamic', 'Static' or 'Mixed'.

The dynamic method increases the prices of items in the economy by a percentage each time period. Defined by the settings, 'dynamic-inflation-time-period' and 'dynamic-inflation-value'.

The static method adds extra values to buys essentially weighting them each time period. Defined by the setting, 'static-inflation-value'.

The mixed method combines both methods.

To turn off inflation set 'inflation-enabled' to false.

#### ```dynamic-inflation-time-period: <Integer> | dynamic-inflation-value: <Double> | static-inflation-value: <Double>```

The values for the inflation settings, see 'inflation-method-above'.

The 'dynamic-inflation-time-period' is the update rate of dynamic inflation. Item prices will be increased by 'dynamic-inflation-valiue'% every 'dynamic-inflation-time-period' ticks.

The 'dynamic-inflation-value' setting is the percentage change in item prices each 'dynamic-inflation-time-period'.

The 'static-inflation-value' setting is the percentage increase in buys when calculating new prices.

#### ```intrest-rate: <Double>```

The global intrest rate for loans.

This setting is linked to 'interest-rate-update-period'.

The intrest rate defines the percentage increases in loans value per 'interest-rate-update-period'. Set this higher to reduce the exploitability of loaning. Set this lower to let players loan more without having to pay back.

#### ```disable-max-buys-sells: <Boolean>```

Disable the max-buy/max-sells for items.

This shouldn't be set to true unless your server is very large and you know what your doing.

#### ```max-debt-value: <Double>```

Lowest balance a player can have including loans.

For example if a player has $3000 and this is set to 1000 a player will can take out a loan up to $2000.

Set this higher to reduce exploitability by creating a larger ratio between their own balance and their loans.

This also stops players taking out early loans and not paying them back.

#### ```enchantment-limiter: <Double>```

The percentage value to decrease items sold with enchantments.

Enchantments have low liquidity to a general limiter on selling is good to protect your economy. 

Stacked enchantments etc. can become very expensive so a number between 25 and 50 is usually fine.

This doesn't affect the buy-price.

#### ```durability-limiter: <Double>```

The percentage value to decrease items sold with a loss in durability.

Items have low liquidity so an additional general limiter on items that are damaged helps reduce explotation.

A value between 5 and 15 is good.

##  Other Settings

#### ```durability-limiter: <Boolean>```

Enable or disable debug-mode on Auto-Tune.

This shows more messages than normal into the console, but it is not much more.

If you are experiencing issues you could try running Auto-Tune in this mode before reporting a bug.

If you would like to see more of what Auto-Tune is doing turn this to true.

#### ```ignore-afk: <Boolean>```

Ignore AFK players in price calulcations/online checks.

Turning this on will mean the price will only update when there's a player that is not AFK.

This only applies to Essentials AFK and you must have Essentials installed for this to work.

#### ```checksum-header-bypass: <Boolean>```

Disable ChecksumHeaderBypass if you have issues with data retrieval or corruption.

Auto-Tune can help recover your data if it has become corrupted more easily if this is off.

There shouldn't be any need to turn this off because our checks are already pretty strong. However, larger servers may want to turn this off a protection.

If this setting is set to false, if your data is corrupted it will show an error in the console and Auto-Tune wont start.

#### ```tutorial: <Boolean>```

Enable the Auto-Tune tutorial for players. 

You can keep this on and only set this for certain players by setting the permission 'at.tutorial'.

Its generally recommened to keep this on as Auto-Tune can be quite confusing for new players on servers.

All messages are configurable in messages.yml.

#### ```tutorial-message-period: <Integer>```

Time in seconds between tutorial messages.

A value of around 250-500 should be fine. Setting this to low can be annoying.

#### ```data-location: <String>```

The storage location of Auto-Tune's data.db file. 

By default it is stored where all other files are stored ('plugins/Auto-Tune/').

#### ```data-transactions: <Boolean>```

Enable or disable data-transactions.

This will result in much larger file sizes and additional transaction files but more stability and improved data-protection.

This is off by default as the default data protection will be fine for most servers.

#### ```read-from-csv: <Boolean>```

Read initial price data from trade.csv.

If your upgrading from a version before the 0.13.0 release or simply want to transfer the prices from one server to another, you can set this to true and put a copy of trade.csv in the web folder. This will make Auto-Tune read its prices from your trade.csv file instead allowing you to easily export and import pricing data.

Turn this off once you are finished importing prices.