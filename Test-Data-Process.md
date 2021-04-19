# Addresses

* Kovan DAI Token - `0x4F96Fe3b7A6Cf9725f59d353F723c1bDb64CA6Aa`
* Home bridge (Sokol) - `0x63AaCB22753d0DF234C32Ff62F5860da233cB360`
* Foreign bridge (Kovan) - `0xAfbA2216Aae9Afe23FD09Cf5dfe420F6ecdDD04B`

# Set up Metamask Wallet

1. Add the metamask plugin and create a new wallet with a mnemonic. Keep track of this mnemonic.
1. Use the [Kovan ETH faucet](https://faucet.kovan.network/) to get KETH
1. Use the [Kovan DAI faucet](http://danielszego.blogspot.com/2020/10/how-to-get-test-dai-on-kovan.html) to get KDAI
1. Add custom token for Kovan DAI in Metamask
1. View tokens on Kovan network

# Bridging

1. Approve bridge to operate on your behalf on the DAI token contract
1. Invoke the relayTokens contract on Kovan foreign bridge mediator
1. You should now have a Gnosis safe in Sokol with DAI CPXD tokens. You can test this by hitting the following endpoint using the transaction service in Sokol: `https://transactions-staging.stack.cards/api/v1/owners/${YOUR_WALLET_ADDRESS}`
