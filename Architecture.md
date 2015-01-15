![](https://i.imgur.com/8rRNz8V.png)

Ethereumjs-lib implements most everything covered in the yellow paper. Above are the core modules.  Tries, RLP and secp256k1 were implemented for  Ethereum but are independent modules. Blooms are also a candidate for separation. The general pattern to follow is to implement everything together then pull out the modules that could be used independently as needed.

![](https://i.imgur.com/GfvykLA.png)
`Block`, `Blockheader` `Transaction`, `Account`, are Schema Modules. In general they provide  
* Basic Validation, Don’t Validate Against the state
* Serialization
* an easy to access different properties of each object

`Blockchain` is kinda like an ORM, 
* provides lookup operation for blocks.
* keeps track of meta information


# Merkle-Patricia-Trie Checkpointing

For an overview on how to use merkle tries see this post. For ethereum we need a checkpoint mechanism. If you are familiar with git you can think of checkpoint as commits. After you make a checkpoint then make some more changes to the trie you should be able to revert back to the checkpoint you made. Ideally we should be able to do the something like the following. 

```javascript
var trie = new Trie();  
trie.checkpoint();    
  //save some stuff     
  trie.checkpoint();   
    //save more stuff     
    ….   
  trie.revert();    
trie.revert(); //at the same state we started
```  

This mechanism is used in Ethereum when processing contracts. 

![](https://i.imgur.com/nWt2fJV.jpg)  

Above is the sequence diagram for a contract. Each time the contract make a call to another contract it needs to create a checkpoint. If the contract errors the state trie needs to be reverted to the point it was at before the contract was running.
 
The Trie accomplishes this by creating a cache and only storing to that cache after a checkpoint is made. When more checkpoints are created the current root of the trie is push to a checkpoint array.
![](https://i.imgur.com/daGwDJi.png)

 On each revert the previous root is poped from the checkpoint array and is set a the currect root. After each commit the penultimate element of the checkpoint array is removed. 
Here is pseudocode
```javascript
trie._checkpoints = []
trie._cache = new Trie();

//to create a checkpoint
trie._checkpoints.push(trie._cache.root)

//to revert a checkpoint
trie._cache.root = trie._checkpoints.pop()


//to commit a checkpoint
var root = trie._checkpoints.pop()
trie._checkpoints[trie._checkpoints.length - 1] = root;
```

![](https://i.imgur.com/I9ScT1J.png)  

We try to encapsulate everything that manipulates the stateTrie in these functions.  
Runblock takes a block, root, cb

### Runs Block
* Runs Tx in the Block
* Rewards the coinbase
* Generates/Checks Blooms
* Generates/Checks RecieptTries

### Run Tx
* Checks the sending account balance
* increments the nonce
* Subtracts the TxFee
* exposes a onTx hook

### Run Call
* Loads the receiving account
* runs runCode or runPreComiled
* creates new accounts
* transfers the `value`
* handles suicides
* handle OOG

### Run Code
* Runs the contract code
* make calls back to runCal
* exposes a onStep hook

![](https://i.imgur.com/phPBfRa.jpg)  

### Network Definitions

There are four basic parts to a definition.
1) Meta; The meta contains the metainformation. Right now that is just the capability name  and version number
2) offsets;  is just an hash, or an array of offsets and their corresponding message names
3) Send; send definitions is a hash defining functions for forming each of the defined messages
4) Lastly Parse; parse is also a hash but defining function for parsing each of the message types.


##### Usage
```
ar network = new Ethereum.Network({});

network.on('connect', function () {
  log.info('connection');
});

network.on('eth.status', function (status, peer) {
   peer.eth.getTransactions();
});

network.on('eth.getBlocks, function (hashes, peer) {
  var blocks = blockchain.getBlocks(hashes);
  peer.eth.blocks(blocks)
});

//wisper
network.on('shh.status', function (status, peer) { });

```

![](https://i.imgur.com/Rs1zftT.png)  

since ethereumjs-lib implements everything that is in the yellow paper, node-ethereum does everything else. It takes care of setting up and initiating all the underlying modules. 

![](https://i.imgur.com/6X5pXze.png)   



