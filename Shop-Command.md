# Shop-Command

## Overview

The _/shop_ command opens up the in-game GUI shop to the sections panel. Clicking on a section opens up another GUI with the items in that section. Here you can view item prices and changes in item prices. Clicking on an item again opens a panel for buying/selling items. Click on a stack of items to buy/sell them!

You can also use _/shop shop-section_ to enter a specific shop section quickly.

![Shop Example](https://github.com/Unprotesting/Auto-Tune/blob/1.16.4/.github/ShopDisplay.gif)

## Configuration

Almost all of the configuration for the shop is located in the shops.yml file. 

To add a new item add the item-name ( [Info-Here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) ) to the "shops:" configuration section. This will create a new configuration section which stores information about this item. 

_Example:_

```  
shops:
    GRASS_BLOCK:
      price: 50.00
      locked: true      
      sell-difference: 0.0    
      max-buy: 10       
      max-sell: 12       
      enchantment: 'DAMAGE_ALL'  
      enchantment-level: 1 
      section: 'Blocks'
```

### Required Options:

 **price**: The base price of the item, this becomes irrelevant after the server starts (reset the shop to these prices by deleting data.db)

 **max-buy**: The maximum items that can be bought in a single time-period. This can be raised on larger servers but is necessary on smaller servers to prevent exploitation

 **max-sell**: The maximum items that can be sold in a single time-period. This can be raised on larger servers but is necessary on smaller servers to prevent exploitation. This should be slightly higher than max-buy because exploitation is easier with buying than selling.

 **section**: The section that this item is in, in the shop. More info below.

### Optional Options:

 **locked**: Whether an items price should be locked at the price of the "_price_" option. I.e if it should have its price changed or not.

 **sell-difference**: A fixed value for the difference in the buy/sell price. This is a percentage value. Use this if you don't want an item to use the set sell-price-difference value in the config.yml file. This will also mean this item is ignored by sell-price-differentiation. 

 **enchantment**: Add an enchantment to an item ( [Info Here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html) ).

 **enchantment-level**: Enchantment level of "_enchantment_".

### Other Configuration

Other options in the config.yml file effect the shop

 **menu-title**: The title at the top of the shop.

 **menu-rows**: The amount of rows in the GUI shop for the sections.

 **currency-symbol**: The global currency symbol