This page describes the revised architecture for the Blockr blockchain.

## Revised Architecture
![Architecture diagram](https://i.imgur.com/2PuxR1D.png)

### Components
- Data-access layer, will be converted to TypeScript.
- Validator, will be converted to TypeScript.
- P2P - Small changes to node connection checks to reduce load and use database instead of in-memory.
- Models, will be converted to TypeScript.
- Wallet, new web-application in Node Electron which will replace the existing validator UI.