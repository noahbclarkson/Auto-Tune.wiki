The `messages.yml` file is where many of Auto-Tune's messages can be configured. There are a number of sections and options and the messages support colour codes and placeholders from PlaceholderAPI.

## Player Messages

At the start of the `messages.yml` file you will find a number of configuration options such as `not-enough-money` and `shop-purchase`. These options configure several messages the player is sent by Auto-Tune regarding shop-purchases and errors. 

### ```Colour Codes```

Colour codes can be used in a number of places in Auto-Tune's messages. 
```
Dark Red: &4
Red: &c
Gold: &6
Yellow: &e
Dark Green: &2
Green: &a
Dark Aqua: &3
Aqua: &b
Dark Blue: &1
Blue: &9
Light Purple: &d
Dark Purple: &5
White: &f
Gray: &7
Dark Gray: &8
Black: &0
Bold: &l
Italics: &o
Underline: &n
Strikethrough: &m
```
You can customize the colours of the messages to your liking by applying the colour codes before all text you want to be set to that colour.

### ```Local Placeholders```

Local placeholders such as ```GENERAL_ITEM``` and ```GENERAL_ENCHANTMENT_PRICE``` allow you to input relevant information, relevant to the message. This local placeholder will update with the relevant information when a message is sent to the player.

Not all messages will allow all local placeholders but any placeholder relevant to the message should.

To add a local placeholder simply do `%` + `<placeholder>` + `%` in the place you want to put this local placeholder.

For example, to include the item name in the ```not-enough-money``` message you can add the local placeholder to the default string like so:

- Default: ```not-enough-money: "&cYou need %GENERAL_ITEM_PRICE% to purchase this item." ```
- Including item name: ```not-enough-money: "&cYou need %GENERAL_ITEM_PRICE% to purchase %GENERAL_ITEM%." ```

Local Placeholders:
- ```GENERAL_ITEM```: General placeholder for item-name, displays the relevant item's name.
- ```GENERAL_ITEM_PRICE```: General placeholder for an item-price, displays the relevant item's price.
- ```GENERAL_ITEM_AMOUNT```: General placeholder for an item-amount, displays the relevant items' count.
- ```GENERAL_ITEM_PRICEXAMOUNT```: General placeholder for an item-amount * item-price, displays the relevant item's price multiplied by its amount. This is the amount that will be payed if an item is to be bought.
- ```GENERAL_ITEM_PRICE_SELL```: General placeholder for an item-sell-price, displays the price to sell the relevant item.
- ```GENERAL_ITEM_PRICEXAMOUNT_SELL```: General placeholder for an item-amount * item-sell-price, displays the price to sell the relevent item multiplied by its amount. This is the amount that will be given if an item is to be sold.
- ```GENERAL_ENCHANTMENT```: General placeholder for enchantment-name, displays the relevant enchantment's name.
- ```GENERAL_ENCHANTMENT_LEVEL```: General placeholder for enchantment-level, displays the level of the enchantment that has been applied/is being applied to the relevant item.
- ```GENERAL_ENCHANTMENT_PRICE```: General placeholder for enchantment-price, displays the relevant enchantment's price.

### ```PlaceholderAPI placeholders```

In any message in ```messages.yml``` global, PlaceholderAPI placeholders can be used as long as [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) is installed.

These can be relevant to the plugin or not and allow for greater customizability for Auto-Tune messages outside of the plugin. To read more about using placeholder for other plugins and the like look at the documentation for PlaceholderAPI.

These placeholders are applied the same way as local placeholders; `%` + `<placeholder>` + `%`.

Auto-Tune also has its own custom PlaceholderAPI placeholders. A list is below. To add one of these placeholders you must add Auto-Tune's prefix. This prefix is ```'AT'```. For example, Auto-Tune's placeholder for GDP (```GDP_GDP```) in implementation is as follows: ```%AT_GDP_GDP%```.

Auto-Tune Custom PlaceholderAPI placeholders:

##### ```GDP```:

- ```GDP_GDP```: Server's total GDP.
- ```GDP_BALANCE```: Server's total player-balances combined.
- ```GDP_DEBT```: Server's total debt.
- ```GDP_LOSS```: Server's total balance that has left the economy due to sell-price differences, interest etc.
- ```GDP_INFLATION```: Server's total average change in prices over the last 24 hours or since the server has started.

##### ```Items and Enchantments```:

- ```<ITEM>_PRICE```: By replacing `<ITEM>` with the name of an item you can get the price for any item.
- ```<ITEM>_SELLPRICE```: By replacing `<ITEM>` with the name of an item you can get the sell-price for any item.
- ```<ITEM>_BUYSLEFT```: By replacing `<ITEM>` with the name of an item you can get the amount of buys the relevant player has left for any item.
- ```<ITEM>_SELLSLEFT```: By replacing `<ITEM>` with the name of an item you can get the amount of sells the relevant player has left for any item.
- ```<ENCHANTMENT>_PRICE```: By replacing `<ENCHANTMENT>` with the name of an enchantment you can get the price for any enchantment.
- ```<ENCHANTMENT>_SELLPRICE```: By replacing `<ENCHANTMENT>` with the name of an enchantment you can get the sell-price for any enchantment.

##### ```Top-Movers```:

The top-movers list is a sorted list of all items ranked by their percentage change in the last 24 hours or since the server started. By replacing the `<POSITION>` string in the placeholders below you can specify the position you would like to view for either the item-name or percentage-change in the top-movers list. 

- ```TOP_MOVERS_ITEM_<POSITION>```: By replace `<POSITION>` with an integer you can get the item at any position in the top-movers list. 
- ```TOP_MOVERS_ITEM_<POSITION>```: By replace `<POSITION>` with an integer you can get the percentage-change at any position in the top-movers list. 

### ```Tutorial Messages```

The tutorial messages are a list of strings in ```messages.yml```, under the ```tutorial``` configuration option. That allow you to configure the tutorial messages sent to players aiming to improve understanding for your player-base about Auto-Tune. It's a good idea to remove messages for commands you are not using. This

More info on this is available in [Configuration](https://github.com/Unprotesting/Auto-Tune/wiki/Configuration).