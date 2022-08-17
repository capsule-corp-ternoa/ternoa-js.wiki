# COOKBOOK OVERVIEW 🍴

This section covers some basic usecases. Thoses _**code snippets**_ allow you to discover the differents way to use/interact with a feature, some options or best practices and provides crusty informations. _If you are looking for full exemple instead of short code snippets,_ you rather look at our [Ternoa-js dApp](https://e2e.ternoa.network/) and [gitHub](https://github.com/capsule-corp-ternoa/ternoa-js-test-dapp) repo. Depending of the community requests and feebacks, we will implement more of thoses cookbook exemples and make them available for everyone below. 

## Utility Batch/BatchAll

`batchTxHex` or `batchAllTxHex` functions can be implemented into the execution process of a transaction. Both transactions do the same and expect the same parameters. The difference is that with the "batch" one, our transactions will be executed until one fails and at that point it will not continue to the next batched transaction. With "batchAll" it will first try to do them all and if any one fails it will revered the successful ones and the state of the chain will not change. _The general rule of thumb is to always use the **batchAll transaction**._ 

`batchTx` or `batchAllTx` functions also exist and return both the tx hash but not in _hex_ format. They both work exactly the same. 

As an exemple, this can be usefull **if you want to create a large amount of NFT** : Instead of creating all the NFTs one by one, it's recommended, in cases where more than one operation needs to be done, to group them all and to executed them as one transaction. This allows you to save on transaction fees and most importantly to save on time.

### Let's assume we are trying to batch a mint of NFT

In this exemple we are going to run the `batchAllTxHex` but because we want the process to stop and revert in case of error and an hex format as result, but `batchTxHex`, `batchTx` or `batchAllTx` could be used with the exact same code below.

```Javascript

export const nftsBatchMintingHex = async (nftMetadata, quantity) => {
  // nftMetaData represents here the offChain datas of the NFT. 
  // quantity is the number of NFT to be minted
  try{
  ...
    // First we create the NFT
    const nftTx = await createNftTx(nftMetadata, 0, undefined, false)
    // Second we add all the NFT in an Array
    const nftsTxs = new Array(Number(quantity)).fill(nftTx)
    // We batch the transaction with the batchAllTxHex function
    return await batchAllTxHex(nftsTxs)
  ...
  }catch(error){
    console.log(error)
  }
}

```

## IPFS Upload

IPFS is one fo the solution we recommand to upload the NFT metadatas and to provide them as the offchainDatas of your feature. The full IPFS Upload will be soon added to the ternoa-js SDK. For now, we invite you to look at this [github discussions](https://github.com/capsule-corp-ternoa/ternoa-js/discussions/62) or to this little [dApp](https://github.com/capsule-corp-ternoa/ternoa-workshop/blob/main/helpers/ipfs.ts) exemple we used for a workshop before.

A little reminder to the expected formats : 


#### Ternoa basic NFT Off-Chain Metadata - object
	- title: Title of the NFT - string
	- description: Description of the NFT - string
	- image: IPFS hash of the NFT's asset - string
	- properties: An object containing NFT's properties and at least a Media object - object
		- media: An object containing NFT's asset properties - object (see below)


	media - object:
	- hash : IPFS hash of the NFT asset - string
	- type: Type of media (file format) - string
	- size: size of the encrypted media - string

#### Ternoa Collection Off-Chain Metadata - object
	- banner_image: IPFS hash of the collection's banner image - string
	- name: Name of the collection - string
	- description: Description of the collection - string
	- profile_image: IPFS hash of the avatar/profile image assigned to the collection - string

#### Ternoa Marketplace Off-Chain Metadata - object
	- name: Name of the marketplace - string
	- logo_uri: Logo URI of the marketplace - string


## COMMING SOON
- [ ] walletConnect / polkadot extension sign
