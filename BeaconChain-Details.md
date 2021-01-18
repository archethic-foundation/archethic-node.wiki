Uniris's BeaconChain behaves a bit differently than the Uniris's TransactionChain as its main purpose is to gather information from shards and try to re-synchronize in a single accessible synthesis. 

To provide a scalable way to inform and gather information, new consensus and data structure must be defined.

# Data Structure

The normal transaction's data structure is not relevant for this kind of need (no need origin signature, no need proof of work, etc...), so a specific data structure is defined for BeaconChain purpose.

In fact to efficiently store and transmit those information during the day, the beacon chain is based on the principle of `Slot` (think of it like block) which will gather the transaction information for a given time interval.

```
+-----------------------------------+
|                                   |
|           Beacon Slot             |
|         2020/10/09 2:00           | ---> Represents a Beacon Slot regarding the interval 2020/10/09 2:00 for the subset "01"
|              "01"                 |
+-----------------+-----------------+
|                 |                 |
|    Signature    |  Previous Hash  | ---> Signature: Signature of the hash of the current slot
|                 |                 | ---> Previous Hash: Hash of the previous slot
+-----------------+-----------------+
|                                   |
|   Transaction #1 2020/10/09 1:54  | ---> Transaction information (Address, Timestamp, etc..)
|                                   |
+-----------------------------------+
|                                   |
|   Transaction #2 2020/10/09 1:55  |
|                                   |
+-----------------------------------+
|                                   |
|   Node availability: 110011011    | ---> P2P view of the nodes starting by the subset (i.e "01")
|                                   |
+-----------------------------------+
|                                   |
|   Node metrics: 10Mb/s,9.Mb/s     | ---> P2P latencies of the nodes starting by the subset (i.e "01")
|                                   |
+-----------------------------------+
|                                   |
|   Involved nodes: 11011           | ---> Involved nodes in the beacon storage pool to provide signatures
|                                   |
+-----------------------------------+
|       Validation Signatures       | ---> Signatures: signature for all the involved nodes to ensure the validity of the beacon slot content
+--------+--------+--------+--------+
|        |        |        |        |
| Sig #1 | Sig #2 | Sig #3 | Sig #4 |
|        |        |        |        |
+--------+--------+--------+--------+
```

# Information gathering

## P2P View and latencies

Coming soon...
 
## Time synchronization

Coming soon...

# Consensus & Validation Workflow

To ensure a synchronized view and cryptographic valid synthesis, a consensus based on the ARCH consensus is defined but differs from the transaction chain validation workflow.

Given a set of nodes `N`, those `N` nodes will exchange between each other about their beacon slot hash information (`H`) with their given signature (`S`)

If all the hashes validate the slot of the current node (`Si`) and if the signatures are valid, then the `Si` will notify the pool of storage nodes for the daily summary

A resolution phase can be initiated if some conflicts are found. `Si` will request the conflicting node the detail of its Slot to diff the changes.

### Missed Transactions

In the case of added transactions, `Si` can request the storage nodes of the added transaction's address to check if the transaction exists and if the timestamp is right, as to check if the beacon slot should receive this information after mining (election verification). 

If the transaction information is correct, `Si` can add it to its slot, and re-notify `N` about the changes (`H` + `S`).
Otherwise the conflict node will not by included inside the involved nodes as it notified an invalid beacon slot information (`Malicious Node Detection`)

# Summary push

Once the beacon storage nodes for a given slot are sync and notify the storage nodes for the daily summary, its storage nodes should ensure the received beacon slot is valid.

Few checks can be performed:
- Ensure the previous hash and signature is valid
- Ensure the atomic commitment is respected (all validation signed used the same content and fetch the public keys from the involved nodes)

If the beacon slot received already exists, the longest chain of validation will be use. (as more validation matters the most)

Summary Storage Pools will gather beacon slots to store locally with a TTL defined (ie. 1 week) to not overload the nodes during time. 
A dedicated table can be use for this specific purpose.
By keeping those few times, the `Prediction` module would have data to work on.