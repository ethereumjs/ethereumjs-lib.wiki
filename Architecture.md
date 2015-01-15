![](https://i.imgur.com/8rRNz8V.png)

Ethereumjs-lib implements most everything covered in the yellow paper. Here are the core modules.  Tries, RLP and secp256k1 were implemented for  Ethereum but are independent modules. Blooms are also a candidate for separation. The general pattern to follow is to implement everything together then pull out the modules that could be used independently as needed.


![](http://24.media.tumblr.com/7c828dd2bb44f0f48e22e9a350f2c112/tumblr_n6hqg5gtX61s373hwo1_500.gif)  

And there are only going to be more things added in the future.  So I think its fairly important to have a good structure to build form.

![](https://i.imgur.com/GfvykLA.png)
Scema Definition Provide
* Basic Validation, Don’t Validate Against the state
* Serialization
* an easy to access different properties of each object

Blockchain is kinda like an ORM, 
* provides lookup operation for blocks.
* keeps track of meta information


# Merkle-Patricia-Trie Checkpoints; What we want

```var trie = new Trie();
trie.checkpoint();  
  //save some stuff   
  trie.checkpoint();   
    //save more stuff   
    ….   
  trie.revert();   
trie.revert(); //at the same state we started```  

![](https://i.imgur.com/nWt2fJV.jpg)  

![](https://i.imgur.com/daGwDJi.png)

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

### node-ethereum Overview
![](https://i.imgur.com/6X5pXze.png)   
since ethereumjs-lib implements everything that is in the yellow paper, node-ethereum does everything else. It takes care of setting up and initiating all the underlying modules. 


![](https://i.imgur.com/Rs1zftT.png)