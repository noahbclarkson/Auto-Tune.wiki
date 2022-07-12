# Auto-Tune Commands

> A list of Auto-Tune commands and their usage information.

### ```/shop```

> _Requires permission_ ```autotune.shop```

Opens the shop section panel to select a shop section to start buying items. This is the default way to start purchasing and selling items.

### ```/shop <shop-section>```

> _Requires permission_ ```autotune.shop```

Open a section in the shop. The name of the section is the name defined in ```shops.yml``` (not the display name). This is useful for signs or NPC's to split up shop sections.

### ```/shop reload```

> _Requires permission_ ```autotune.admin```

Reload all config values from all the configuration files. This is useful if you want to change the settings of a shop without restarting the server.

### ```/shop update```

> _Requires permission_ ```autotune.admin```

Forces a price update on all items regardless of if there is enough players online.

### ```/shop export```

> _Requires permission_ ```autotune.admin```

Exports the price data to a txt file.

### ```/shop import```

> _Requires permission_ ```autotune.admin```

Imports the price data from a txt file created by ```/shop export```.

### ```/shop price <shop-name> <new-price>```

> _Requires permission_ ```autotune.admin```

Set the price of a shop to a new price.

### ```/autosell```

> _Requires permission_ ```autotune.autosell```

Opens the GUI to allow players to edit their auto-sell settings.

### ```/sell```

> _Requires permission_ ```autotune.sell```

Opens the sell panel where players can easily drop items in they would like to sell.

### ```/loan```

> _Requires permission_ ```autotune.loan```

Shows players their currently active loans.

### ```/loan <amount>```

> _Requires permission_ ```autotune.loan```

Allows players to loan an amount of money. Players ```balance - debt``` can never be below zero.


