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
