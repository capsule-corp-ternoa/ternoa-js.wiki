# COOKBOOK OVERVIEW 🍴

This section covers some basic usecases. Thoses _**code snippets**_ allow you to discover the differents way to use/interact with a feature, some options or best practices and provides crusty informations. _If you are looking for complete exemples instead of short code snippets,_ you rather look at the [Exemple](https://github.com/orgs/capsule-corp-ternoa/projects/8/views/3?filterQuery=ternoa-js) section. Depending of the community requests and feebacks, we will implement more of thoses cookbook exemples and make them available for everyone below. 

## WORKFLOW : 
The snippets below will go through some main features related to the transaction workflow. If you are not comfortable with the main workflow to execute a transaction, you should first look at the [Workflow](https://github.com/orgs/capsule-corp-ternoa/projects/8/views/3?filterQuery=ternoa-js) page.

### Init + changer l'endpoint? 

### Create an NFT ? Friendly the E2E features with full workflow: The  way to execute your transaction, but also the lest 
### Create Tx?
### Sign Tx ?  

### How to submit a transactions? 
Submiting a transaction is generally the last step of the transaction execussion process. Ternoa-js provide up to 4 ways to submit a transaction. From the raw and native way to the fully handled and most easy to use. Depending of the result format you are expecting and the specific case you want to handle (simple submit, batching some transaction (...)) you will need to go with one of the following function.

* `submitTxHex` - The most versatile and customizable way to submit your txHash. You can manage your self the callback function. Let's assume you are trying to transfer 

```javascript

  const txHex = await createTxHex(txPallets.balances, txActions.transfer, [destAccount.address, "1000000000000000"])
  const signedTxHex = await signTxHex(testAccount, txHex)
  const submittedTxHex = await submitTxHex(signedTxHex)
```

* `submitTxBlocking` - The most most convenient way to get [Events](https://github.com/capsule-corp-ternoa/ternoa-js/wiki/Events) and datas : This function will sign the transaction for us if we pass a keyring (one less thing to worry about) and it's blocking the execution flow until the transaction is either in a block or in a finalized block. Since submitting needs to work will all kinds of transactions, the result is an object that contains all the events that have happen (instead of only specific ones). 

* `submitTxNonBlocking`: The most friendly way with a customizable way to submit your txHash. 


## UTILITY : 
Utility functions are releated to what we could call some main brain function of the chain. They can be part of the execution process of a transaction. TBC...

* explain batch & batchAll


This section provide common topics examples:

- [ ] IPFS upload
- [ ] Utility Batch/BatchAll
- [ ] walletConnect / polkadot extension sign