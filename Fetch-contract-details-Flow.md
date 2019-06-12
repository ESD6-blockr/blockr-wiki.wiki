![](https://github.com/ESD6-blockr/blockr-smart-contracts/blob/master/wiki/contract_ophalen.jpeg)
{VERBETER PLAATJE NOG} In this image the fetching of contract details is explained.

### Flow clarification
When a user looks in his wallet he will find a list of contracts that are related to him. This will be stored in the wallet based on smart contract transactions stored in the validator. The smart contracts in the wallet will only consist of a Smart contract ID. If a user wants to view smart contract details or execute a function on a smart contract he selects the smart contract ID.

To fetch the details of the Smart Contract belonging to this ID the wallet send a request with this ID to the SCE. The SCE then determines wath to do with this request. It will conclude that Smart Contract details are being request. To get this data the SCE will communicate with the Validator which fetches the smart contract from the blockchain using the ID and sends it back to the SCE. The SCE will now decompile the received contract and analyze which methods can be executed on this contract and which parameters are expected by these methods.

This will be send back to the wallet which will now load a new screen where input fields will be generated to execute methods.