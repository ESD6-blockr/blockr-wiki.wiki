## Smart contract creation flow visualisation
![](https://github.com/ESD6-blockr/blockr-smart-contracts/blob/master/wiki/ContractCreation.jpg)
## Uploading a file
Every contract contains a reference to a file, that file can for example be an essay written by a student. This reference is created when uploading a file to IPFS, which will return the file hash that is used as the reference to the file. 
## Uploading a smart contract
A transaction is sent to the validator to start the creation process. This transaction should include two things. First it needs the full smart contract that needs to be uploaded, this contract also includes the file hash received from the IPFS. The second thing needed is the smart contract ID. This ID is later used to save the contract.
When this transaction is received by the validator it forwards the transaction to the smart contract engine (SCE) but instead of sending the full contract it’s converted to bytecode. 
Once this transaction arrives at the SCE it’s time for the engine to execute this contract and return the contract ID and executed bytecode back to the validator.
The validator receives the contract ID and executed bytecode and executes the remaining transactions on the blockchain. After this the validator saves the contract under the ID. 
