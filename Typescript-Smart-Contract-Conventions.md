This document describes the conventions that will be used in the Blockr Typescript Smart Contract implementation.

### Conventions
These are the conventions as of `2019-05-16T08:45:48.860Z`:
- Each contract should be a single exported class
- Every contract should have two constructors: an initConstructor and a constructor
- Each method should return something

### Conventions in dept
**Exported class**
For example: `export class SmartContract`

**Two Constructors**  
Because of the fact that contracts need to be rebuild every time it's loaded in a smart contract engine, two constructors are needed. The `initConstructor` will be used to create a project for the first time. The `constructor` will be used each time the contract gets rebuild. Therefore the `constructor` must set all properties of a contract.

**Each method return**
Each method should return a value, success- or fail message.