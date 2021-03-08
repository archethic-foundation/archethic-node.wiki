To support an efficient way of communication between nodes, Uniris Networks Layer leverages few optimizations to support some back pressure and batching requests:

# Stream Multiplexing

TODO

# Message Batching

Multiple can be send to the multiples nodes in a concurrent fashion but avoiding overflow of messages to reduce the overhead of CPU and networking performances.

The concept is to hold some messages in memory during a specify timeframe before to be delivered to the targeting nodes.

However, different implements exist depending on the type of communication:

## Asynchronous messaging

This method of communication is like a notification or broadcast without expecting any result.

```
+----------+--------+---------+           +------------+---------+---------+
|          |        |         |           |            |         |         |
| Message  |  Node1 |  Node 2 |           | Message 2  | Node 1  | Node 2  |
|          |        |         |           |            |         |         |
+----------+--------+----+----+           +-----+------+---------+---------+
                         |                      |
                         |                      |
                 Notify  |                      |   Notify
                         |                      |
                         |                      |
                         |                      |
                     +---+----------------------+--+
                     |                             |
                     |          P2P BATCHER        |
                     |                             |
                     +----------------+------------+
                                      |
                                      |
                                      |   Hold messages until the timeframe window is reached
                                      |
                         +--------+---+-------+-----------+
                         |        |           |           |
                         | Node 1 | Message 1 | Message 2 |
                         |        |           |           |
                         +--------+-----------+-----------+
                         |        |           |           |
                         | Node 2 | Message 1 | Message 2 |
                         |        |           |           |
                         +---+----+-----------+------+----+
                             |                       |
                             |                       |
                             |                       |
                             |                       |
                             |                       | Messages are send in packet
                             |                       |
                        +----+------------+     +----+------------+
                        |                 |     |                 |
                        |  Node1 request  |     |  Node2 request  |
                        |                 |     |                 |
                        |   Message1      |     |   Message1      |
                        |   Message2      |     |   Message2      |
                        |                 |     |                 |
                        +-----------------+     +-----------------+
```

## Synchronous messaging

This method of communication expects a response but to be efficient, the P2P batcher does not send request to all the nodes targeted but to the closest ones thanks to the network patch algorithm.

```
+----------+--------+---------+           +------------+---------+---------+
|          |        |         |           |            |         |         |
| Message  |  Node1 |  Node 2 |           | Message 2  | Node 2  | Node3   |
|          |        |         |           |            |         |         |
+----------+--------+----+----+           +-----+------+---------+---------+
                         |                      |
                         |                      |
                Request  |                      |   Request
                         |                      |
                         |                      |
                         |                      |
                     +---+----------------------+--+
                     |                             |
                     |          P2P BATCHER        |
                     |                             |
                     +----------------+------------+
                                      |
                          +-----------+--------------------+-----------+
                          |           |                    |           |
Group nodes bymessage     | Message 1 |    Node1,Node2     | Client 1  |
                          |           |                    |           |
                          +-----------+--------------------+-----------+
                          |           |                    |           |
                          | Message 2 |   Node 2, Node3    | Client 2  |
                          |           |                    |           |
                          +-----------+--------------------+-----------+
                                      |
                                      |
                                      |
                          +-----------+--------------------+-----------+
                          |           |                    |           |
Nodes are sorted based    | Message 1 |    Node2,Node1     | Client 1  |
 on their locality        |           |                    |           |
                          +-----------+--------------------+-----------+
                          |           |                    |           |
                          | Message 2 |   Node 2, Node3    | Client 2  |
                          |           |                    |           |
                          +-----------+----+---------------+-----------+
                                           |
                                           |
    Message are grouped by the closest     |
       node while keeping a reference      |
          to the rest                      |
                                           |
  +----------+-----------+-----------------+-----------+--------------------+
  |          |           |                             |                    |
  |          | Message 1 |  Message 1 Client: Client1  | Rest:              |
  |  Node 2  |           |                             |                    |
  |          | Message 2 |  Message 2 Client: Client2  |  Message 1: Node2  |
  |          |           |                             |  Message 2: Node3  |
  +------+---+-----------+-----------------------------+--------------------+
         |
         |
         |      Messages are sent in packet. If it's the success the clients will be notified
         |
         |      +----------------+        Otherwise we repeat this operation with the rest of nodes
         |      |                |                 by messages:
         |      | Node 2 request |
         |      |                |
         +------+----------------+           +-----------+----------------------+
                |                |           |           |                      |
                |  Message 1     |           | Node3     |  Message 2 Client: 2 |
                |  Message 2     |           |           |                      |
                |                |           +-----------+----------------------+
                +----------------+           |           |                      |
                                             |  Node 1   |  Message 1 Client: 1 |
                                             |           |                      |
                                             +-------+---+-------------+--------+
                                                     |                 |
                                                     |                 |
                                                     |                 |
                                                     |                 |
                                          +----------+-----+    +------+---------+
                                          |                |    |                |
                                          | Node 3 request |    | Node 1 request |
                                          |                |    |                |
                                          +----------------+    +----------------+
                                          |                |    |                |
                                          |   Message 2    |    |   Message 1    |
                                          |                |    |                |
                                          +----------------+    +----------------+
```