This page describes the existing architecture before any refactoring took place.

## Current architecture
![Architecture diagram](https://i.imgur.com/i80obfZ.png)

## Relevant architecture components

### Main blockchain components
- P2P (peer-to-peer), this is a central registry that is connected validators with each other.
- Backup-validator, a central validator that saves validation data (transactions, wallets, blocks) in MongoDB. 
- Main-validators, responsible for validating the blockchain, transactions and deciding the winning block via proof-of-stake.
- Models, contains a block, blockHeader, state and transaction models which are used by the validators.

### Additional components
- Quiz,
- Wallet,

## Irrelevant architecture components
- Explorer,
- Shop, 
