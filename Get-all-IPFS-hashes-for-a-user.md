![](https://github.com/ESD6-blockr/blockr-smart-contracts/blob/master/wiki/GetAllIPFSHashes.png)
_Firgure 01: Flow visualisation_

# The purpose
In order to get all the IPFS files for a specific user, you first need to get all the hashes saved in the contracts on the validator. Here we will look at the flow for getting an array with hashes for a specific user. 
# Flow
We start at the wallet, from here a get request for the hashes is send to the smart contract engine (SCE), this get request also includes an identification for the user. After this the SCE does a get request to the validator for all the smart contracts that are linked with the users identification. The validator returns all smart contracts related to the user to the SCE. The SCE executes the getIPFSHash() method for each smart contract. After all the hashes are collected by the SCE, they get put in an array and returned to the wallet. 
