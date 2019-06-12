![](https://github.com/ESD6-blockr/blockr-smart-contracts/blob/master/wiki/json.png)
To execute methods we came up with the following JSON format. It holds three properties: the constructor, the function and the classTemplate.

The classTemplate holds the stringified smart contract class. The constructor holds the values of all the properties when it was last executed. These properties and values are used by the smart contract engine to re-build the state of the smart contract when it was last executed. 

When the smart contract instance has been restored the method that needs to be executed can be retreived from the function property. This holds the name of the function that needs to be executed and the values of its properties.