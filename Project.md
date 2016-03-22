## Changes

To use these, clone the respective repository from https://github.com/deginner and checkout the branch named **dash**. Note that these are being tested at this point and are not assumed to be ready for usage in live machines (but you're welcome to test them on your computer).   Instructions for setting up Lamassu services are considered out of scope for this page.


#### lamassu-server and lamassu-admin

The lamassu-server component was updated to consider a different `user_config -> exchanges` configuration format and to behave according to those changes. The new configuration format considers that the same plugin name (e.g. ticker, trader, wallet) may exist for different coins. Therefore, it's now possible to load a `ticker` plugin for BTC, and another `ticker` plugin for DASH, for example.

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

and the new lamassu-poloniex plugin (mentioned in the next section) is able to update this config such that "coins" will contain both "BTC" and "DASH" and the "current" section will contain "DASH" prefixed versions for each plugin type. lamassu-admin's backend has been modified to take into consideration that more than one coin may be present, and all Poloniex and Dash related settings can be managed via the admin UI.

lamassu-machine TBP (To Be Pushed).


## New plugins

The Dash plugins are available https://github.com/deginner/lamassu-poloniex, they make use of https://github.com/deginner/dash-ticker and Poloniex. For now, to use this plugin clone its repository and link it to `node_modules/lamassu-poloniex` inside both lamassu-admin and lamassu-server repositories, then run the `setup` script included on it to update the active lamassu configuration.

Poloniex is used for both wallet and trader functionality. One known limitation is that this exchange severely restricts how often you can get new addresses (1 per day), which may or may not affect your control (or understanding), as an operator, over cash outs. After the initial beta release, we will implement this part using the Dash RPC client, which would also give you full control over your funds. But, besides server(s) maintenance, one drawback of using the raw Dash RPC is the constant UTXO monitoring required to not stall your live service.

The trader plugin trades on the USDT/DASH pair, but doesn't take into consideration the volume available. Later versions will allow chaining USD/BTC and BTC/DASH trades.