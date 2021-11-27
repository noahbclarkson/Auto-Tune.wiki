##  Overview

The `/gdp` command allows players to view some of the servers economy info not normally available.

This is useful as it can promote interest in the economy and allows players to actively view the growth/changes in the economy.

Running /gdp will bring up a GUI outlining data about your economy.

You can also view historical GDP data using `/trade` on the web server.

This commands permission node is `at.gdp`.

Configuration options for this are available in [Configuration](https://github.com/Unprotesting/Auto-Tune/wiki/Configuration).

##  Economy Info

#### `GDP`

GDP is the average price for a each 'transaction' added together, where a transaction is the `average buy/sell price * amount`.

Each buy/sell adds `(1/2)*(price*amount)` to the global GDP.

GDP per capita is the `GDP/total-player-count`.

#### `Balance`

Balance is the total balance of all players combined.

Balance per capita is `Balance/total-player-count`.

#### `Debt`

Debt is the total debt of all players combined.

Debt is defined as the total value of all active loans for a player combined.

Debt per capita is `Debt/total-player-count`.

#### `Loss`

Loss is all money leaving the economy. Through interest, sell-price-difference or anything else.

Loss per capita is `Loss/total-player-count`.

#### `Inflation`

Inflation is the average change in prices in the last 24 hours.