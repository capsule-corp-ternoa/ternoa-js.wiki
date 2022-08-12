# SDK WORKFLOW 🏁

- [ ] init API + change endpoint
- [ ] one line interaction: createNFT + Keyring
- [ ] custom full flow: createTx, signTx, submitTx (without callback)
- [ ] Add "Submit Transactions" 3 Example
 
This section will go through the main workflow process to execute a transaction. 

### Init + changer l'endpoint? 

### Create an NFT ? Friendly the E2E features with full workflow: The  way to execute your transaction, but also the less 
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
 
 
