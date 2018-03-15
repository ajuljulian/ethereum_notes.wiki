# Notes about Ethereum

## Geth

Geth is the Go language implementation of the Ethereum command line interface.

#### Installing through brew
`> brew install geth`

#### Location of Ethereum node on my mac
`~/Library/Ethereum`

#### Exporting geth config in TOML format
`> geth dumpconfig`

#### Create TOML file by overriding some of the params
`> geth --opt1 --opt2 --opt3 dumpconfig > test.toml`<br>
`> geth --config test.toml`

#### Starting geth...
1. Start geth pointing to the rinkeby network.  
1. Enable JSON-RPC on localhost port 8545
1. Enable the web3, eth, net, personal APIs
1. Point to the specified data directory

`> geth --rinkeby --rpc --rpcaddr "localhost" --rpcport "8545" --rpcapi "web3,eth,net,personal" --rpccorsdomain "*" --verbosity "0" --datadir "~/Development/ethereum/data"`

#### Start geth and connect to javascript console (type 'exit' to get out)
`> geth --rinkeby --rpc --rpcaddr "localhost" --rpcport "8545" --rpcapi "web3,eth,net,personal" --rpccorsdomain "*" --verbosity "0" --datadir "~/Development/ethereum/data" console`

#### Preload javascript while connecting to javascript console
`> geth --identity "MyTestNode" --rinkeby --verbosity "0" --datadir "~/Development/ethereum/data" --preload "./scripts/utils.js”  console`

#### Execute javascript then exit
`> geth --identity "MyTestNode" --rinkeby --verbosity "0" --datadir "~/Development/ethereum/data" --exec "personal.listAccounts" console`

#### Attach to existing geth instance
`> geth --datadir "./data" --rinkeby attach `

#### Create new account (creates entry under data/keystore)
`> geth --rinkeby --datadir "~/Development/ethereum/data" account new`

#### List accounts
`> geth --rinkeby --datadir "~/Development/ethereum/data" account list`

#### Attach to geth instance run by Ethereum wallet
`> geth --datadir "~/Library/Ethereum" --rinkeby attach "~/Library/Ethereum/geth.ipc"`

#### Start geth instance and run script that requires account to be unlocked
`> geth --identity "MyTestNode" --rinkeby --verbosity "0" --datadir "~/Development/ethereum/data"  --exec "loadScript('./scripts/unlock-needed.js')" --unlock "0” console`

#### Start RPC and enable "eth" object
`console> admin.startRPC("localhost", 8545, "eth”)`

### Compile and deploy contract using geth
`> echo "var tokenOutput=`solc --optimize --combined-json abi,bin,interface contracts/token.sol`" > contracts/token.js`

`console> loadScript('contracts/token.js')`

`console> var tokenContractAbi = tokenOutput.contracts['contracts/token.sol:token'].abi`

`console> var tokenContract = eth.contract(JSON.parse(tokenContractAbi))`

`console> var tokenBinCode = "0x" + tokenOutput.contracts['contracts/token.sol:token'].bin`

`console> miner.start(1)`

`console> personal.unlockAccount(eth.accounts[0])`

`console> var deployTransactionObject = { from: eth.accounts[0], data: tokenBinCode, gas: 1000000 };`

`console> var token = tokenContract.new(10000, deployTransactionObject)`

`console> eth.getTransactionReceipt(token.transactionHash);`


### Geth JSON-RPC APIs

#### list accounts

`console> personal.listAccounts`

#### create new account (remove by deleting the corresponding key from the keystone)
`console> personal.newAccount(“pass123”) <- pass123 is the password.  Remove by deleting the corresponding key from the keystore.`

`console> admin.nodeInfo`

`console> admin.datadir`

`console> admin.peers`

`console> admin.peers.length`

#### miner object (note: you cannot mine on rinkeby)
`console> miner.start(num_threads)`

`console> miner.stop()`

`console> miner.setEtherbase(addr) <- address to receive reward`

`console> miner.setGasPrice(num)`

`console> miner.setExtra(data)`
