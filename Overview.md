# OVERVIEW ⚙️

Welcome to the Ternoa-js documentation.
If you look for more global information about Ternoa, check our website [here](https://www.ternoa.com/).

_Ternoa-js has been thought with one intention_: it aims to be **one of the easiest tool to build web3 projects** on top of the Ternoa Chain. Based on Polkadot{.js} API and Javascript, it offers application developers the ability to query substrate chains like the Ternoa chain. It provides a seamless experience and allows you to start building at a glance : an extra short init and just a few lines of code after, you will create your NFT.

## Forward together
Ternoa-js is an open-source project. Feel free to interact and move forward with us. 
If you have questions about anything related to Ternoa-js, we will be please to help you. Open a discussion on our [GitHub Discussions](https://github.com/capsule-corp-ternoa/ternoa-js/discussions). And if you find an issue, lets us know about it here in our [GitHub Issues](https://github.com/capsule-corp-ternoa/ternoa-js/issues) section. 

# API ARCHITECTURE

Ternoa SDK handle the main features proposed by the Ternoa chain. It allows you to run every transaction from the chain pallets, make query or ask for some constants storage. We also provides a bunch of helpers and utils functions to help you enjoying the full experience. 

## The main handlers are the ones below : 


* [blockchain](https://github.com/capsule-corp-ternoa/ternoa-js/tree/main/src/blockchain): the CORE blockchain function. The API brain to randomely: init the API, execute transactions, query datas, batch transactions (...)
* [account](https://github.com/capsule-corp-ternoa/ternoa-js/blob/main/src/account/): the functions that allows you to generate a new seed and a keyring
* [balance](https://github.com/capsule-corp-ternoa/ternoa-js/tree/main/src/balance): the Balance pallet with its extrinsics, query and storage.
* [nft](https://github.com/capsule-corp-ternoa/ternoa-js/tree/main/src/nft): the NFT pallet with its extrinsics, query and storage.
* [marketplace](https://github.com/capsule-corp-ternoa/ternoa-js/tree/main/src/nft): the Marketplace pallet with its extrinsics, query and storage.
* [events](https://github.com/capsule-corp-ternoa/ternoa-js/blob/main/src/events.ts): the events list returned when `submitTxBlocking` function is triggered



# WIP : 


- We also have to explain our code structure (constants/extrinsics/storage/utils files organization).
- Finally it covers the response format expected in order to have a friendly UX.