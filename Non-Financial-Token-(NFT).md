# NFT (Non Financial Token)

Non financial transactions are huge part of the transactions today and was the humanity’s oldest way to exchange good and services.
NFTs are unitis of value whose value exists only between a sender and a receiver.

- a neighbor is lending his drill agains one hour of gardening
- a country that organizes elections want to offer discount on public services to voters
- a town want to provide local money to maintain center town life and shops profitability
- they can be assimilated to ERC20 Tokens on Ethereum Blockchain
- or in the case of blockchain such as Uniris, each user who make the ecosystem live will be able to obtain vouchers to pay for miners or as a bonus for email storage and thus increase the volicity of the system.

## Send a NFT

Our transaction data structure support this feature natively.
- Data
  - Ledger
    - NFT (Transfers)

Because Uniris rely on an UTXO model, the integration is seamless without to require additional job (no need to execute smart contracts or VMs), which make the transfert really fast and will shine with DeFi or other assets exchanges.

As any transaction contains its last balance of assets (into the ValidationStamp): UCOs, NFTs, Stocks

## Create and initialize a NFT

To be able to define a NFT, a specific transaction type "NFT" is created to help the miners to identify the behavior to apply on top of this transactions.
This transaction requires a specific information in the **Data/Content** part of the transaction:
```
# Required by the miners to allocate the funds (UTXO)
# XXX represents the number of tokens to allocate
initial supply: XXX

# Use for client applications to display nicely the name of the token
name: My NFT

# More additional informations (free)
```

Once mined, this specific transaction chain will contain a transaction with an unspent outputs of `XXX` NFTs be able to be distributed.
(aka `totalSupply` method in ERC20 token)

Once distributed to an wallet (address or smart contract), based on the UTXO, this address will be able to spend them or to keep them.
(aka `transfer` method in ERC20 token)

Because of the nature of transaction chain and UTXO model, every one is able to identify which is the balance of a specific token (aka. `balanceOf`method in ERC20 token)

