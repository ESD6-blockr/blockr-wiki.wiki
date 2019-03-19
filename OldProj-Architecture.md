This page describes the existing Blockr architecture before any refactoring.

## Current architecture
![Architecture diagram](https://i.imgur.com/i80obfZ.png)

## The architecture contains the following components:
- P2P (peer-to-peer), this is a central registry that is connects validators with eachother.
- Backup-validator, central validator that saves validation data (transactions, wallets, blocks) in MongoDB. 
- Main-validators, responsible for validating the blockchain, transactions and deciding the winning block via proof-of-stake.
- Models, contains block, blockHeader, state and transaction models which are used by the validators.
