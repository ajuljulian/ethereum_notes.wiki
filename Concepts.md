## Difference between read operations and ones that change the state of the blockchain

Consider the following two functions:

`console> token.coinBalanceOf(eth.accounts[0])`

`console> token.sendCoin.sendTransaction(eth.accounts[1], 1000, {from: eth.accounts[0]})`

The first function just checks the balance and, therefore, does not need to get mined.  It can run entirely on the local ethereum node.  As a result, no transaction needs to be created and no gas spent.

The second function sends coins and, therefore, changes the state of the blockchain.  It needs to get mined and will require a transaction to be created and gas to be spent.