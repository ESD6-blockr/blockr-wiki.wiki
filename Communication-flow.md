This page describes the communication between components for the existing Bluckur blockchain.

## Current communication architecture
![Architecture diagram](https://i.imgur.com/qcTyZBe.png)

### Main communication between components
- P2P (peer-to-peer), this is a central registry that connects peers (in this case the validators) with each other.
- Validators, JavaScript application with UI to handle operations on the blockchain, there are two types of validators:
   * Backup-validator, a central validator that saves validated data (transactions, wallets, blocks) in MongoDB. Requires isBackup variables to be set to true. Maximum of one active backup-validator.
   * Main-validators, responsible for validating the blockchain, transactions and deciding the winning block via proof-of-stake. LevelDB is used to fetch the blockchain, blocks and state. Also used for adding/updating/deleting blocks and state.
- Models, contains a block, blockHeader, state and transaction models which are used by the validators.
- Database, picks which database will be used for a validator based on the isBackup boolean.

## Communication flow

### Blockchain startup flow
![Startup flowchart](https://drive.google.com/uc?export=view&id=1X8NX5lti9RBGumTtMK5ZcbkIvXTQfUxO)

### Transaction flow

*Add transaction sequence diagram*