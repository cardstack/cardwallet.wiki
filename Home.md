## Libraries/APIs Used

* [blockscout](https://blockscout.com/poa/xdai/)
	* Used for gas prices
	* The rainbow wallet app uses [etherscan](https://etherscan.io) instead, but the previous Cardstack dev team switched it to use block scout
* [defipulse](https://docs.defipulse.com)
	* Used for gas prices
	* Fallback in case blockscout API calls fail
* [web3](https://web3js.readthedocs.io/en/v1.3.4/)
* [@ethersproject](https://github.com/ethers-io/ethers.js/)
* [wyre](https://docs.sendwyre.com/docs/general)
  * Used for payments
* [react-native-payments](https://github.com/naoufal/react-native-payments)
* https://relay-staging.stack.cards
* https://safe-transaction.xdai.gnosis.io
* https://docs.gnosis.io/safe/docs/services_relay/

## User Flows

![User Scenarios@2x-2](https://user-images.githubusercontent.com/17347720/112525334-06797f00-8d5e-11eb-810b-fd57bdb2b428.png)

## Architecture

![CoryDiagram](https://user-images.githubusercontent.com/17347720/112039956-d766d180-8b01-11eb-8c26-fbcf6dd0bb86.png)

## Documents

[CARD_Protocol_Sequences_DRAFT_2020-10-26.pdf](https://github.com/cardstack/cardwallet/files/6205754/CARD_Protocol_Sequences_DRAFT_2020-10-26.pdf)
