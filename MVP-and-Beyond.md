## MVP (testing)

![MVP Architecture](http://i.imgur.com/I87TN3k.jpg)

The current status of the Dash Lamassu integration can be considered a Minimum Viable Product or MVP. All of the functionality is there, and it is in use on at least one production machine. There are a few relatively minor bugs, and install scripts/instructions to write, but otherwise, it is ready for more deployments.

There are some known issues with this architecture. These are not easy to solve, as they go outside of the code and scope of Lamassu.

1. As there are no known Dash wallet services available via API (ala Coinapult, bitgo), a Dash node must currently be run for each machine.
2. As there are no good USD/DASH markets available (at least not on Poloniex, our first exchange plugin), operators are expected to have a supply of USDT (Tether).

While each of these can be overcome by a technically and financially capable machine operator, it is significantly more difficult than running a Bitcoin-only machine, which does not involve node operation, or finding a supply of a third party token.

## Dedicated Dash Services (current)

![Dedicated Services](http://i.imgur.com/U0UXZ5o.jpg)

To address the issues indicated with the MVP architecture, a next generation of Dash services and components are being built. Now that the services are complete, and the [js client](https://github.com/tappguild/bitjws-js) is ready, Lamassu plugins need to be developed for each.

##### De Shared Wallet

The first to be completed is De Shared Wallet aka [desw](http://github.com/walletguild/desw). Along with the [desw-dash](http://github.com/walletguild/desw-dash) plugin, this service will make hot wallet, send and receive functionality available via API.

##### De Broker

The second component, still under construction, is De Broker. The MVP version of this service will provide guaranteed price conversions between BTC, DASH, and USD. The USD will be accessed via the [Crypto Capital](https://cryptocapital.co) payment network.

## CTM Goal

![Tigo CTM Goal](http://i.imgur.com/C2dLvni.jpg)

CTMGuild is has forked the alpha lamassu-machine code, with the intent to build a much more versatile interface. Eventually, this interface will be host to more advanced functionality like games and shopping. At first, the main difference will be cutting out the lamassu-server component entirely, and connecting directly to the dedicated services developed for the prior iteration.

It is important to note that backwards compatibility will be broken in this fork, but CTMGuild will still maintain the mainstream plugins and components for the Dash community.

## Lamassu Next Generation

![Lamassu Next Generation](http://i.imgur.com/GjKVTD5.jpg)

Finally, we have Lamassu's upcoming changes of an unknown timeline. They haven't given us any special information, aside from that contained in the general schema above. Their next generation of software will not require the operator to host their own server component (lamassu-server), and we will have their cooperation in implementing Dash support via plugins or some appropriate code integration.

After this Next Generation is released, and Dash support is developed, CTMGuild will maintain the original Lamassu dash plugins for at least a year.