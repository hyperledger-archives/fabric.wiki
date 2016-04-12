[Issue #960](https://github.com/hyperledger/fabric/issues/960)

The current implementation of these functions requires a none-validating peer (NVP), which provides transaction, event, and some implicit wallet management APIs. 
![Current SDK](https://github.com/hyperledger/fabric/blob/master/docs/wiki-images/sdk-current.png)

As shown above, the app calls NVP through REST API (eg invoke transaction). The request arrives at the `HTTP` service, which gRPCs to the `devops` service. The `devops` service constructs the transaction, signs it, and gRPCs it to VP (or NVP where it runs on).

To address the above stories, which covers client API, thin client, transaction confidentiality, and wallet management, we may group these functions in an SDK providing native APIs for application to use on 1 side and gRPC to Endorsers (new name for validator without consensus) directly on the other side without having to go through NVP. The key motivation for this design is to reduce the latency going through REST and multiple gRPC hops. Since this model allows the application to use the SDK directly in the same process, it provides better security in managing user-certificate mapping with user-authentication.

The SDK may be predicted as follow:
![Future SDK](https://github.com/hyperledger/fabric/blob/master/docs/wiki-images/sdk-future.png)

Basically this SDK rips out the capabilities from NVP and rolls them into library. Of course with additional work on the wallet management as specified below, but the capabilities on transaction and event handling should stay in tact. The native API layer provide Node.js and Java bindings through gRPC to the SDK library.

The alternative model would be to implement the SDK natively in Node.js and Java and gRPC to the Endorsers. This would avoid an extra hop in gRPC, but the cost of reimplementing the NVP capabilities existing in Go is quite high, especially doing that in 2 languages. Another alternative would be to look into Go binding to Java and JavaScript, which would have to go through C and quite convoluted code.

# Wallet management specification (discussion)
Here we provide an overview of the potential client and server architectures that could leverage our client-sdk. 
We detail fully fledged client architecture, but also thin client architectures where all the transaction management logic is moved to the server.

## Fully fledged client architecture

By ``fully fledged client`` we refer to a client architecture, that enables the
client to:
 * manage its own long-term secrets
 * create and submit transactions to the network of endorsers/consentors
Transaction creation may be performed with the help of an `application` that
constructs transactions of specific type. For example, it can be an application
implementing ripple logic, and would thus deploy, and invoke contracts that
the ripple application understands and handles. Any type of application-level
identity management (if any), or confidentiality would be possible to be handled
by the corresponding application.

Thus, we see two options on how to combine the software provided by the
application (that is to base its functionality on top of OBC), and the
client sdk, that would perform basic transaction creation and submission
for the application. The interface exposed by the client-sdk may also differ
depending on this design.

**Application integrating wallet (key) management component.** In this case, the
application would need to call the client-sdk directly as we see in the
following figure, where the client-sdk would be configured to *look* to a specific
`keystore` where the client-keys are stored, and to do the whole operation of
creating and submitting transactions to the network of Blockchain.
Having already discussed the potential of re-implementing the crypto part of
existing client code in native language, we distinguish between the two scenarios:
 * *Scenario A*, where the application performs **API calls** to a native API,
   that would subsequently use **grpc** to connect to the transaction management
   component (current code, written in Golang).
 * *Scenario B*, where the application performs **API calls** to a native API,
   that incorporates the entire transaction management (and associated calls to
   membership services API) operations.

 Transaction management components would communicate through `grpc` with the
 endorsers who would execute the transaction and add it to the ledger. Notice
 that in both scenarios the database handling and storing the keys and
 credentials of the client, are stored in each application separately, i.e.,
 inside each application's keystore.
 The two scenarios are depicted in the following figure:

<!--![client sdk](https://github.com/hyperledger/fabric/blob/master/docs/wiki-images/client-sdk.png)-->

![Wallet arch with application](https://github.com/hyperledger/fabric/blob/master/docs/wiki-images/obc-appwallet-details.png)

It is important to note, that API calls do not need to be protected as long as
they are within the same process. However, grpc-calls would need to be secured.
That is they would need to run on top of TLS with client- and server- side
authentication. Client-side authentication can be facilitated through the
use of TLS certificates that the application generates at installation time,
and passes on to the transaction management component. Similarly for
server-side authentication a TLS certificate should be generated for
the transaction management component, that would be passed to the Native API/
application.

*TODO:*  we need to clarify the interface of each connection depicted in the
figure above.

Transaction management component of the client is the one accessing the
long-term secrets of the user *implicitly*. In particular, the transaction
management component is responsible for the crypto operations taking place to
prepare or parse a (confidential) transaction. For that this component,
leveraging the membership services client API, would need to access the long-term
secrets of a user, i.e., that user's keystore. Keystores can be application-specific.

**Note:** For performance reasons, (and to avoid to a large extend multiple
communication rounds) the wallet (file) should reside to the same location
as the transaction management component.

**Application connected to a key management component.** In this case, the
application is again integrating the transaction management component (either
by leveraging the existing Golang code, or new native APIs implementing this
logic), but the management of user credentials is done in a central way, i.e.,
by a (local) key manager component. The figure belows demonstrates this
architecture.

![Wallet arch with application](https://github.com/hyperledger/fabric/blob/master/docs/wiki-images/obc-appwallet-details-keymanager.png)

Here the connection between the application and the key-manager, would be done
through grpc calls, and would need to be secured. That is application associated
TLS certificates would need to be issued and added to the set of certificates
trusted by the key manager. Finer-grained access control of enrollment
certificate keys, e.g., on a per application basis  would need to be further
discussed how to achieve it. Perhaps TLS client- and server-side authentication
would suffice.

## Thin (application) client architecture
By ``thin client`` we refer to a client architecture, that enables the
client to:

 * authenticate to the application
 * authorize the application submit transactions on the user's behalf

That is the client side application is the one receiving user commands
using an appropriate interface with the user. The application is then
responsible for performing the mapping between the user request to OBC client
commands. To do so, the architecture depicted in the figure below can be
leveraged:

![Wallet arch with thin application client](https://github.com/hyperledger/fabric/blob/master/docs/wiki-images/obc-appwallet-details-thinclient.png)

Here we again depict the two scenarios listed above. That is, the scenario where
we use the existing Golang transaction processing implementation, and the one
where we re-implement the logic of this component in C.

In both cases, the (thin) application client does not interfere with anything
having to do with OBC. The server side of this application takes care of
everything. Application servers are all accessing the same key-manager through
secured (TLS) connections, that performs all the necessary key-management
operations (key storage, access management to keys, key renewal, etc).

Notice that we are agnostic to the means of authentication between the application client and server, as
this is for the application to decide.

**Q**: Does it make sense to consider that some of membership services APIs
run on the key-manager? E.g., issuing of new TCerts etc? Maybe this is too much.

**Note**: Here we assume that the application is in complete control of the
key manager. In fact the application may be owning a membership service
infrastructure that would issue transaction certificates for the users/clients
of that application. Nevertheless, it may make sense to consider the scenario
where the application uses a key manager that the user is controlling. This is
associated to the discussion performed in the next Section.

## A different (not contradicting) approach

TBD

## Client-SDK API

TBD

