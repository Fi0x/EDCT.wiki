## Important to know
- **The settings can be accessed by clicking on the gear-icon at the top-right.**
- **Changing anything in the settings does not reduce or increase the amount of trade-results you get, it only changes the appearance and profits of each individual result.**
- **The default values work pretty well, so if you don't know what you need, just leave everything like it is.**

## Options
#### Low Profit Border / High Profit Border
This is used to change the color of the profit that is displayed directly below the commodity-name.
- Every profit below the `Low Profit Border` gets displayed in red.
- Every profit above the `High Profit Border` gets displayed in green.
- Every profit between the two borders stays white.

#### Max Data-Age
The time that is selected here determines how old an entry in the local database can be before it gets deleted.
- Setting it very low might delete too many entries from the database, so that you won't get any results for your filters.
- Setting it very high might result in many trade results that are outdated.

#### Inara-Update Delay
In the background there is always a thread running which makes requests to inara in time intervals that can be set here. This is necessary to keep your local database updated if you don't keep the tool running all the time. In each interval one commodity gets updated. If the delay is 15 seconds, it takes about 1 hour to update all commodities.
- Shorter delays result in a quicker update-time, but increase network traffic.
- Longer delays reduce network traffic, but slow down the update rate, which increases the amount of outdated information in your local database

#### Buttons
- The `Details-Button` displays either `Advanced`, `Normal` or `Simple Results` and determines how many details are shown in the results.
- The `Clear logs` button deletes every log from this program. You can do this from time to time to keep your computer clean.
- The `Clear database` button is a bit dangerous. If you press it, you will loose all downloaded trade-information and the tool will start initializing itself again. This is like starting the tool for the first time.

#### Ship cargo space
This number is just for profit calculations for your traders. You can set it to the cargo capacity of the ship that will (un)load your carrier.

#### Loading profit/t / Unloading profit/t
These two numbers are necessary to calculate profits for your carrier and the traders that (un)load your carrier. The program will try to select a sell and buy price with which the `Loading profit/t` and `Unloading profit/t` can be met. It depends on the galactic average and the buy and sell prices of a commodity if this is possible.
- Setting a low profit for traders increases the profit for your carrier, but might not attract many traders to (un)load your carrier.
- Setting a high profit for traders attracts more traders to (un)load your carrier, but will reduce the profit your carrier can make.