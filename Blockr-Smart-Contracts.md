Smart Contract implementation by:  
_**Tom Valkenburg, Willem Stas, Rik van Maaren, Ruud Schouten, Joel Castillo Guerra, Thomas van Zadelhoff & Lorenso D'Agostino**_

### Table of Contents  
- [Creating a new smart contract](Creating-a-new-smart-contract) 
- [Executing a method](Executing-a-method) 
- [Fetch contract details Flow](Fetch-contract-details-Flow)  
- [JSON Format](JSON-Format)  
- [Research](Research)  
- [Typescript Smart Contract Conventions](Typescript-Smart-Contract-Conventions)  
- [Why Typescript?](Why-Typescript%3F)  

### IPFS Review Case
To combine the efforts of the all groups (the refactor- and IPFS group) we decided to make a case which covers all of our developed technologies. The case will be about reviewing files that have been uploaded with IPFS. Once a file is uploaded with IPFS a hash will be returned. This hash can be used in a default smart contract in the wallet that accepts this IPFS hash and list of reviewers that are allowed to review the file. The Smart Contract aspect of this case ensures that only people who are allowed to review a file can review that file. Furthermore, only the owner of the contract who uploaded the file can fetch the given feedback. 
