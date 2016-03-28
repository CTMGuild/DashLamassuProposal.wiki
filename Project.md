## Changes

To use these, clone the respective repository from https://github.com/deginner. Note that these are being tested at this point and are not assumed to be ready for usage in public machines.  Instructions for setting up Lamassu services are considered out of scope for this page.

#### lamassu-server

The [lamassu-server](https://github.com/deginner/lamassu-server) component was updated to consider a different `user_config -> exchanges` configuration format and to behave according to those changes. The new configuration format considers that the same plugin name (e.g. ticker, trader, wallet) may exist for different coins. Therefore, it's now possible to load a `ticker` plugin for BTC, and another `ticker` plugin for DASH, for example.

Lamassu polls for balances and rates for active plugins, so although more plugins are loaded lamassu-server was update to keep polling just for a set of active plugins. By default BTC plugins will be polled, and the active set can be modified by using a new route named `/set_coin` which takes a `coin` parameter. If a plugin does not specify which coin it uses, it's assumed to be BTC in order to be backwards compatible.

The new default configuration defined at `lamassu-admin/database/lamassu.sql` is similar to the following :

<table>
<tr>
<th>New format</th>
<th>Old format</th>
</tr>
<tr>
<td>
<pre>
{
  "exchanges" : {
    "settings": {
      "commission": 1.0,
      -- [currency]commission i.e. DASHcommission
      -- [currency]compliance i.e. DASHcompliance
    },
    "plugins" : {
      "coins": {"BTC": true, "DASH": true},
      "current": {
        "coin": "DASH",
        "ticker": "bitpay",
        -- [currency]ticker i.e. DASHticker
        "trade": "bitstamp",
        -- [currency]trade i.e. DASHtrade
        "transfer": "blockchain"
        -- [currency]transfer i.e. DASHtransfer
      },
      ...
    }
}
</pre>
</td>
<td>
<pre>
{
  "exchanges" : {
    "settings": {
      "commission": 1.0
     },
     "plugins" : {
       "current": {
        "ticker": "bitpay",
        "trade": "bitstamp",
        "transfer": "blockchain"
     },
     ...
  }
}
</pre>
</td>
</tr>
</table>

#### lamassu-admin

[lamassu-admin](https://github.com/deginner/lamassu-admin)'s backend has been modified to take into consideration that more than one coin may be present, and all Poloniex and Dash related settings can be managed via the admin UI.

A new "Coins" view was added for selecting which coin to configure. Currently it is not safe to configure coins at the same time as someone is using the machine, and the machine UI will still display "disabled" coins.

![coins view](http://i.imgur.com/fJf8FnQ.png)

Depending on which coin is selected, the other views and plugins can be managed. Be sure to configure a plugin for each coin. I.e. a trader for BTC as well as a trader for DASH.

![dash ticker view](http://i.imgur.com/3ATXXIJ.png)

#### lamassu-machine

The lamassu-machine was updated to add a new coin selection step as the starting view.

__Text alignment is a simulator issue. Will not be present on live machine.__
![choose coin](http://i.imgur.com/lDYBn5Q.png)

Once a coin is selected, its price feed is followed and the machine expects a correspondingly formatted address.

![insert bills](http://i.imgur.com/VEcGJJ3.png)

## New plugins

So far, two plugins have been written to support Dash on Lamassu: [lamassu-dashd](https://github.com/deginner/lamassu-dashd), and [lamassu-poloniex](https://github.com/deginner/lamassu-poloniex). These also rely on a standalone ticker publishing service: https://github.com/deginner/dash-ticker.

Dashd is the standard dash daemon, and is accessed via RPC. This requires running a dash node, most likely in the same place you run lamassu-server.

Poloniex is used for both wallet and trader functionality. One known limitation is that this exchange severely restricts how often you can get new addresses (1 per day), which may or may not affect your control (or understanding), as an operator, over cash outs. After the initial beta release, we will implement this part using the Dash RPC client, which would also give you full control over your funds. But, besides server(s) maintenance, one drawback of using the raw Dash RPC is the constant UTXO monitoring required to not stall your live service.

The trader plugin trades on the USDT/DASH pair, but doesn't take into consideration the volume available. Later versions will allow chaining USD/BTC and BTC/DASH trades.