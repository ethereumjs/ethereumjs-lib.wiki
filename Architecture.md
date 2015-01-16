# Ethereumjs-lib Architecture

![](http://i.imgur.com/hHA7wbo.png?1)

[ethereumjs-lib](https://github.com/ethereum/ethereumjs-lib) implements most everything covered in the yellow paper. Above are the core modules.  [Tries](https://github.com/wanderer/merkle-patricia-tree), [RLP](https://github.com/wanderer/rlp) and [secp256k1](https://github.com/wanderer/secp256k1-node) were implemented for  Ethereum but are independent modules. Blooms are also a candidate for separation. The general pattern to follow is to implement everything together then pull out the modules that could be used independently as needed.

![Imgur](http://i.imgur.com/GH4r3KH.png?1)   
[`Block`](https://github.com/ethereum/ethereumjs-lib/blob/master/docs/block.md), [`Blockheader`](https://github.com/ethereum/ethereumjs-lib/blob/master/docs/block.md#blockheader), [`Transaction`](https://github.com/ethereum/ethereumjs-lib/blob/master/docs/transaction.md), [`Account`](https://github.com/ethereum/ethereumjs-lib/blob/master/docs/account.md) are Schema Modules. In general they provide  
* Basic Validation, doesn't Validate Against the state
* Serialization
* an easy to access different properties of each object

[`Blockchain`](https://github.com/ethereum/ethereumjs-lib/blob/master/docs/blockchain.md) is kinda like an ORM, 
* provides lookup operation for blocks.
* keeps track of meta information


# [Merkle-Patricia-Trie](https://github.com/wanderer/merkle-patricia-tree) Checkpointing

For an overview on how to use merkle tries see this post. For ethereum we need a checkpoint mechanism for the state. If you are familiar with git you can think of checkpoint as commits. After you make a checkpoint then make some more changes to the trie you should be able to revert back to the checkpoint you made. Ideally we should be able to do the something like the following. 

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

![](http://i.imgur.com/inwmpXh.png?1)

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

# Updating the Sate Overview
![](http://i.imgur.com/i6YGLo7.png?1)

We try to encapsulate everything that manipulates the state trie in the [VM](https://github.com/ethereum/ethereumjs-lib/blob/master/docs/VM.md) functions.  

### [RunBlock](https://github.com/ethereum/ethereumjs-lib/blob/master/docs/VM.md#vmrunblockblock-stateroot-cb)
* Runs each Tx in the Block
* Rewards the coinbase
* Generates/Checks Blooms
* Generates/Checks RecieptTries

### [RunTx](https://github.com/ethereum/ethereumjs-lib/blob/master/docs/VM.md#vmruntxtx-block-cb)
* Checks the sending account balance
* increments the nonce
* Subtracts the TxFee
* exposes a onTx hook

### RunCall
* Loads the receiving account
* runs runCode or runPreComiled
* creates new accounts
* transfers the `value`
* handles suicides
* handle OOG

### [RunCode](https://github.com/ethereum/ethereumjs-lib/blob/master/docs/VM.md#vmruncodeparams-cb)
* Runs the contract code
* make calls back to runCal
* exposes a onStep hook

# Networking 
![](http://i.imgur.com/BsC8N6i.jpg?1) 

Ethereum uses the DEVp2p protocol for it's network. The protocols supports any number of subprotocols. The networking modules handles this by loading subprotocol definitions. The ablity to load definitions at run time allow third party protocols to reuse the p2p network.

# [node-ethereum](https://github.com/ethereum/node-ethereum) Overview  

![](http://i.imgur.com/pZDiwmY.png?1)

since [ethereumjs-lib](https://github.com/ethereum/ethereumjs-lib) implements everything that is in the yellow paper, [node-ethereum](https://github.com/ethereum/node-ethereum) does everything else. It takes care of setting up and initiating all the underlying modules. 

# [node-ethereum](https://github.com/ethereum/node-ethereum) services

![](http://i.imgur.com/CI9et7G.png?1)

[Node-ethereum](https://github.com/ethereum/node-ethereum) provides several services
* networking
* JSON RPC
* Block Processing
* key Management

It also starts two child processes.
* Webfront end server. Which simply servers a single control webpage
* DB server. 

These processes can optional be started independently. Allowing for flexible configuration for the architectural. For example you can start one instance of the db server and have several instances of [node-ethereum](https://github.com/ethereum/node-ethereum) connect to it.

