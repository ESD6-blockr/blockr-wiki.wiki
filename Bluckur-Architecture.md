This page describes the architecture of the existing Bluckur application.

## Current architecture
![Architecture diagram](https://i.imgur.com/qcTyZBe.png)

## Relevant architecture components

### Main blockchain components
- P2P (peer-to-peer), this is a central registry that connects peers (in this case the validators) with each other.
- Validators, JavaScript application with UI to handle operations on the blockchain, there are two types of validators:
   * Backup-validator, a central validator that saves validated data (transactions, wallets, blocks) in MongoDB. Requires isBackup variables to be set to true. Maximum of one active backup-validator.
   * Main-validators, responsible for validating the blockchain, transactions and deciding the winning block via proof-of-stake. LevelDB is used to fetch the blockchain, blocks and state. Also used for adding/updating/deleting blocks and state.
- Models, contains a block, blockHeader, state and transaction models which are used by the validators.
- Database, picks which database will be used for a validator based on the isBackup boolean.

### Additional components
- Quiz, REST API for retrieving questions that reward experience points to employees. This API will be rewritten in .NET Core to improve speeds and reliability in a Docker environment.
- Wallet, mobile applications (iOS/Android) that allow employees to manage their wallets. These are not functioning and will be replaced by a new wallet application.

## Irrelevant architecture components
- Explorer, API for transactions and blocks. Not functioning and will be replaced by a new endpoints.
- Shop, Angular web-application for a shop where employees can spend coins earned by mining. The shop is not functioning and will not be replaced because it is no longer relevant to the assignment.
