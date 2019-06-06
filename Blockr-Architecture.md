This page describes the revised architecture for the Blockr blockchain.

## Revised Architecture
![Architecture diagram](https://i.imgur.com/kfI6129.png)

### Components
- Data-access layer, retrieves data from the MongoDB instance running with the validator. Will be converted to TypeScript.
- Validator, will be converted to TypeScript.
- P2P - Small changes to node connection checks to reduce load and use database instead of in-memory.
- Public-API - API for blockchain actions (eg. create transaction) running with every validator instance. 
- Models, Universal models used by multiple components. Will be converted to TypeScript.
- Wallet, new web-application in Node Electron which will replace the existing validator UI.