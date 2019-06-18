You're probably wondering why we decided to use Typescript to write contracts. While this was the original planning we eventually deviated from this. In this page we will explain why and how we overcame the chalanges of using typescript as smart contract language.

### Whats wrong with Solidity?
After our first research we unanimously decided to use Solidity as our smart contracting language as it was perfect for this. It offers great helping functions and provides the exact data type one needs to write smart contracts. When we started on implementing however we quickly found out that we needed to implement the Solidity Engine as well. There were many packages for different programming languages for the implementation of the Solidity engine. The problem however was that all of these packages were specifically build for communication blockchain.

This gave us two options:
* Reverse engineer the logic of a solidity engine implementation.
* Write our own smart contract implementation.

### Reverse engineering
Of course we started on reverse engineering of some existing solidity engine packages. We wanted to use solidity because we concluded from our research that it would be the perfect smart contract language for us. The logic of these packages however turned out to be very complex. VERY COMPLEX. After a week of forking, reverse engineering and tweaking we eventually decided that it couldn't be done within the time we had left. These implementations were written by people how had done there thesis on blockchain technologies or by companies which were specialised in it. If we were ever going to acieve something close to a useable product it would take months. 

### Own implementation
We decided we needed an alternative. After some brainstorming with our teacher, Jeffrey Cornelissen, we concluded that we would write the contracts in typescript. We would make our own smart contract engine node specifically for the Blockr blockhain. 

