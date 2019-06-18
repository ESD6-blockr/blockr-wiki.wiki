This page describes how and why IPFS is used in the context of the Blockr application.

# Context
In the chapter **[Blockr Feedback](https://github.com/ESD6-blockr/blockr-wallet/wiki/Feedback)** it is described that files need to be uploaded for users to give feedback to them.

After some research for a decentralized file storage solution, the choice has fallen on **[IPFS](http://ipfs.io)**. IPFS is a decentralized file storage solution: instead of having one servers where all files are stored, you have a network of peers that all store copies of (the same) files. 

A more detailed description on how this works can be found on their website ([here](http://ipfs.io)).

The network has been implemented in two ways:
* [Private network setup](https://github.com/ESD6-blockr/blockr-ipfs)
* [Blockr IPFS API](https://github.com/ESD6-blockr/blockr-ipfs-api)
   * This also implements a PoC of version control (currently integrated on the develop branch)

Each of these implementations has documentations ready on either their README.md (private network) or in the code (API).

# Possible improvements
* So far the IPFS API only supports PDF files (base64 encoded strings). In the future it may be desirable to use different file types for reports (.doc, .docx, .png for diagrams).
* There is an [issue](https://github.com/ESD6-blockr/blockr-ipfs/issues/2) on the private network when reusing a swarm.key 
This means there is currently an issue when deploying more nodes of a private network.
* Implement some form of GDPR proof solution (it is possible to unpin & remove files on IPFS as seen [here](https://docs.ipfs.io/reference/api/http/#api-v0-pin-rm))
