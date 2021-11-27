##  Overview

The `/at` command has provides the ability for admins to alter the economy and control Auto-Tune in-game.

The permission node for this command is ```at.admin```

### Commands

#### ```/at update```

This command allows admins to force a price update.

#### ```/at price <item-name> <price>```

This command allows admins to set the price for any item.

#### ```/at reload```

This command reloads all configuration files. This is useful for example to update max-buys/sells without having to restart. Use this command with caution as it's still in BETA and changing some options and running /at reload could result in a crash. Never change the price in shops.yml for example, use `/at <price>`.

It is always recommended to restart if you can.