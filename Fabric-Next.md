***Status: Draft (not ready for review)***

This page containing a list of high-level items proposed for development of the next generation Fabric. It includes both existing feature enhancements and new features.

The key motivation for the next generation is modularization to achieve plug-ability and concurrency. As outlined in the [next consensus architecture](Next-Consensus-Architecture-Proposal) and the [next ledger structure](Next-Ledger-Architecture-Proposal), we want to enable different implementations to plug in at different points, including consensus, storage, and membership services. We can achieve concurrency at endorsers and consenters based on the transaction endorsement policy, which allows driving multiple channels of consensus as a service.

##### Deployment Scenarios
The new architecture offers great flexibility in deployments. As the current generation, the simple 1 peer development environment, where a developer may quickly iterate over edit-compile-debug of the fabric code or a chaincode, is still intact. What change are the varieties of network deployment options, from a simple network of a few peers to a complex hundred of peers with different configurations.

Conceptually a peer may perform all the functions (submitting, endorsing, ordering, and committing transactions); this is called full peer, or just peer. A partial or light peer may perform a specific task like consensus (ordering transactions) or a combination of submitting, endorsing, or committing transactions. A member of a network generally owes a peer and/or some light peers. Currently we have 2 types of peers: Validating peer (VP) and none-validating peer (NVP). We may roughly think of VP as a full peer and NVP as a light peer with submitting and committing tasks.

So a simple network could be made up of several full peers, where each peer owed by a member with unique enrollment identity in a permissioned network using PBFT consensus. Building on this, a member may add more submitting peers and/or committing peers to increase availability of transaction processing capacity. As described in the [next consensus architecture](Next-Consensus-Architecture-Proposal), submitting peer distributes the transaction requests from the application (client) to the endorsers according to the transaction endorsement policy. 

A member may wish to deploy multiple peers for both scalability and high availability but 1 vote in any response to membership query.

##### Chaincode
1. Life-cycle management [issue 1127](https://github.com/hyperledger/fabric/issues/1127): A chaincode begins life at deployment and ends at termination (out of service). Along this timeline, there might be several upgrades either to fix bugs or to amend functions. We have implemented deployment (via Deploy Transaction) but have not done (completed) upgrade and terminate. Upgrading of a chaincode is not only involved code changes but also data (and potentially security) migration.
1. Access control: Who may call a function of a chaincode
1. Calling another chaincode:

##### Membership Services
1. TCert attribute:
1. Decentralization:
1. Key rotation
1. HSM support

##### Ledger

##### Consensus


