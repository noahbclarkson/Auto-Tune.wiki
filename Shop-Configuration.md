The shops.yml file is where the shops within the shop GUI ([/shop](https://github.com/Unprotesting/Auto-Tune/wiki/Shop-Command)) can be configured. There are two sections to configure: the 'shops' sections and the 'sections' section. More info is below. 

The shops.yml file is also where you can add new items and define starting prices.

##  Section configuration

This is located under the 'sections' configuration section in the shops.yml file.

Sections are displayed whenever a player uses /shop and are a way to sort items within the shop GUI. Players can also use 
```/shop <shop-section>```
to go straight to a certain shop section.

A new section can be created like so:
```
sections:
    'New-Section':
```
However, each section requires more configuration options to work. 

By default a number of sections are already defined:
```
sections:
  'Natural Resources':
    block: 'IRON_ORE'
    background: 'GRAY_STAINED_GLASS_PANE'
    position: 10
    back-menu-button-enabled: true
    display-name: '&6Natural Resources'
  'Blocks':
    block: 'STONE'
    position: 12
    background: 'GRAY_STAINED_GLASS_PANE'
    back-menu-button-enabled: true
    display-name: '&6Blocks'
  'Food':
    block: 'COOKED_BEEF'
    position: 14
...
```
There are five configuration options that need to be set for each section.

#### ```block: <String>```

The 'block' option defines the displayed item in the main-menu for the shop GUI.

This must be in the YAML string format i.e ```block: 'DIAMOND'``` under the configuration section for that section.

Items use the [Spigot Material Format](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

For example, to put an Iron Ingot in our previously defined section ('New-Section') we can do:
```
sections:
    'New-Section':
        block: 'DIAMOND'
```
#### ```position: <Integer>```

The 'position' option defines the position in the main menu, shop GUI that this section should be displayed.

This is counted from 0, from left to right. Therefore, to put an item in the top-left slot you can use ```position: 0```.

For an item to be displayed in the second slot on the second line we would use ```position: 10``` as this is the 11th slot.

Lets make our section be displayed in this slot:
```
sections:
    'New-Section':
        block: 'DIAMOND'
        position: 10
```
#### ```background: <String>```

The 'background' option defines the type of item that is displayed in the background after this section is opened.

This is formatted the same as the 'block' option.

Items use the [Spigot Material Format](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

To make the background for our section become dirt we can add it to our section-config:
```
sections:
    'New-Section':
        block: 'DIAMOND'
        position: 10
        background: 'DIRT'
```
#### ```back-menu-button-enabled: <Boolean>```

The 'back-menu-button-enabled' option is for advanced users. 

It allows users to define whether a 'main-menu' button is shown in each section.

This is useful for creators that want to hide certain sections or only access them through commands, NPC's etc.

This can be set to either 'true' or 'false'.

We will set this option to true so users can go back to the main menu:
```
sections:
    'New-Section':
        block: 'DIAMOND'
        position: 10
        background: 'DIRT'
        back-menu-button-enabled: true
```

#### ```display-name: <String>```

The 'display-name' option defines the text that will be displayed in shops for that section.

This is formatted the same as the 'block' option except colour codes can be used here.

For more info view the [Messages Configuration](https://github.com/Unprotesting/Auto-Tune/wiki/Message-Configuration) wiki page.

To finish we will format this section to show "Custom Section" in gold:
```
sections:
    'New-Section':
        block: 'DIAMOND'
        position: 10
        background: 'DIRT'
        back-menu-button-enabled: true
        display-name: '&6Custom Section'
```

##  Shop configuration

This is located under the 'shops' configuration section in the shops.yml file.

Shops are displayed whenever a player uses /shop and enters a section. 

If an item is never defined here it will not be sellable or buyable.

Items use the [Spigot Material Format](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

A new shop can be created like so:
```
shops:
    DIAMOND:
```
However, each shop requires more configuration options to work. 

By default a number of shops are already defined:
```
shops:
  COAL:
    price: 15.00
    max-buy: 80
    max-sell: 115
    section: 'Natural Resources'
  IRON_INGOT:
    price: 17.00
    max-buy: 75
    max-sell: 100
    section: 'Natural Resources'
  COPPER_INGOT:
    price: 20.00
...
```
There are four configuration options that need to be set for each section and an additional five optional options.

#### ```price: <Double>```

The 'price' option defines the base price for this item.

As Auto-Tune automatically adjusts prices, after starting the server this value will not affect anything.

Despite Auto-Tune being a system for adjusting prices to the market, shop prices should be adjusted with caution. Vastly different prices can negatively effect the servers economy and lead to exploitation. Try to avoid direct exploits, such as sticks being more expensive than wood. As they can lead to massive price 'swings' and are a leading cause of server economies crashing. However, inaccuracies in initial pricing are normal and should even out as the server progresses.

For example, to set a base-price of 100 for our diamond:
```
shops:
    DIAMOND:
        price: 100.0
```
#### ```max-buy: <Integer> | max-sell: <Integer>```

The 'max-buy' and 'max-sell' options define the maximum buys and sells allocated to each player for this item in a given time period (see [Configuration](https://github.com/Unprotesting/Auto-Tune/wiki/Configuration)).

Auto-Tune allows users to define custom max-buy and max-sell options for each item to reduce exploit-ability at low player counts.

Setting your max-buy and max-sell values are more important than they might seem. Low values can lead to players getting fed up with the economy system and high level players are forced to trade with other players to sell large amounts of items. On the other hand, high values can lead to exploitation, player can suddenly sell all their items at once, causing the price to tank and then use the low price to buy all the items back making a profit. By setting your max-buy and max-sell settings to suitable values players are forced to sell over time-periods, allowing time for user to push the price in the other direction.

If you have a lot of players on your server or you have a high time-period setting you can raise these values from default. If you have the otherwise or your economy is moving too quickly/being exploited this could be a good option to lower.

Lets define our 'max-buy' and 'max-sell' values:
```
shops:
    DIAMOND:
        price: 100.0
        max-buy: 32
        max-sell: 64
```
#### ```section: <String>```

The 'section' option defines the section this item will be placed in, (see above).

This must be in the YAML string format i.e ```section: 'New-Section'``` under the configuration section for that shop.

To add this item to our previously defined 'New-Section' section we can add it to its shop-configuration:
```
shops:
    DIAMOND:
        price: 100.0
        max-buy: 32
        max-sell: 64
        section: 'New-Section'
```
#### ```locked: <Boolean> (Optional)```

The 'locked' option states whether an item's price will be changed by Auto-Tune.

If this option is set to true, the selected shop will not have its item-price changed.

This can be set to either 'true' or 'false'.

Locking items is not recommended.

We can lock the prices of Diamonds using this configuration option:
```
shops:
    DIAMOND:
        price: 100.0
        max-buy: 32
        max-sell: 64
        section: 'New-Section'
        locked: true
```

#### ```sell-difference: <Double> (Optional)```

The 'sell-difference' option defines a custom sell price difference as opposed to the default defined in [Configuration](https://github.com/Unprotesting/Auto-Tune/wiki/Configuration).

Changing this option will define a different percentage difference in buy and sell prices than the default.

We can set an item to have no sell-price-difference below:
```
shops:
    DIAMOND:
        price: 100.0
        max-buy: 32
        max-sell: 64
        section: 'New-Section'
        locked: true
        sell-difference: 0.0
```

#### ```max-volatility: <Double> | min-volatility: <Double> (Optional)```

The 'max-volatility' and 'min-volatility' option defines a custom maximum and minimum volatility for this shop as opposed to the default defined in [Configuration](https://github.com/Unprotesting/Auto-Tune/wiki/Configuration).

Changing this option will define a maximum and minimum volatility for Auto-Tune's algorithm other than the default.

We can set an item to have a high maximum and minimum volatility below:
```
shops:
    DIAMOND:
        price: 100.0
        max-buy: 32
        max-sell: 64
        section: 'New-Section'
        locked: true
        sell-difference: 0.0
        max-volatility: 5.00
        min-volatility: 1.00
```

#### ```display-name: <String> (Optional)```

The 'display-name' option defines custom text to be displayed for that item in its sale/purchase across the plugin.

It is formatted the same as the 'display-name' for Sections as shown above.

We can set an item to be displayed in gold with better formatting:
```
shops:
    DIAMOND:
        price: 100.0
        max-buy: 32
        max-sell: 64
        section: 'New-Section'
        locked: true
        sell-difference: 0.0
        max-volatility: 5.00
        min-volatility: 1.00
        display-name: '&6Diamond'
```

#### ```collect-first-setting: <String> (Optional)```

The 'collect-first-setting' options defines a custom collect first setting for an item in the shop.

There are three options:

- ```NONE```: This setting will not change anything
- ```SERVER_WIDE```: At least one player on the server must have collected this item for it to be bought.
- ```EACH_PLAYER```: Each player must collect that item to sell it.

This setting is useful as it limits buying until the economy has sufficient means of supplying that item.

Without this setting rare items may increase in price drastically at the start of a server.

We can set an item to require each player to collect it before buying:
```
shops:
    DIAMOND:
        price: 100.0
        max-buy: 32
        max-sell: 64
        section: 'New-Section'
        locked: true
        sell-difference: 0.0
        max-volatility: 5.00
        min-volatility: 1.00
        display-name: '&6Diamond'
        collect-first-setting: 'EACH_PLAYER'
```


The order of configuration options does not matter.

##  Global Shop Configuration

These options are defined in [Configuration](https://github.com/Unprotesting/Auto-Tune/wiki/Configuration) but affect the shop.

#### ```menu-title: <String>```

The 'menu-title' options defines the title of the shop displayed at the top of the GUI.

#### ```menu-rows: <Integer>```

The 'menu-rows' options defines the amount of rows displayed in the shop. The maximum is 6, the minimum is 3.

#### ```currency-symbol: <String>```

The 'currency-symbol' defines the global currency symbol used across Auto-Tune.