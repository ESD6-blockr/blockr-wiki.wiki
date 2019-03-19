This page describes the existing Blockr architecture before any refactoring.

## Current architecture
![Architecture diagram](https://i.imgur.com/i80obfZ.png)

## The architecture contains the following components:
- P2P, this is a central registry that is connects validators with eachother.
- Backup-validator, central validator that saves validation data (transactions, wallets, blocks) in MongoDB.
- Main-validators, responsible for validating the blockchain, deciding the winning block via proof-of-stake and transactions.



Miners?
Validaten of transacties kloppen 