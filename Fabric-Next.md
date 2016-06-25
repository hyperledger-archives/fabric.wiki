This page containing a list of high-level items proposed for development of the next generation Fabric. It includes both existing feature enhancements and new features.

The key motivation for the next generation is modularization to achieve plug-ability and concurrency. We want to enable different implementations to plug in at different points, including consensus (both immediate and probabilistic finality), storage (ledger), and membership services. As outlined in the [next consensus architecture](Next-Consensus-Architecture-Proposal), we can achieve concurrency at endorsers and consenters based on the transaction endorsement policy, which allows driving multiple channels of consensus as a service.

##### Peer Network
Conceptually a peer may perform all the functions (submitting, endorsing, ordering, and committing transactions); this is called full peer, or just peer. A partial or light peer may perform a specific task like consensus (ordering transactions) or a combination of submitting, endorsing, or committing transactions. A member of a network generally owes a peer and/or some light peers. Currently we have 2 types of peers: Validating peer (VP) and none-validating peer (NVP). We may roughly think of VP as a full peer and NVP as a light peer with submitting and committing tasks.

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


