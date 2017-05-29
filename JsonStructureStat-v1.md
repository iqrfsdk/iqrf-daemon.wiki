# JSON STRUCTURE for Statistics

*This document is draft under construction*

This message category is used to get network statistics and other information from IQRF network.

The messages of this category are generally called **JsonStatMessage** and can be 
referred as:

- **JsonStatRequest** if sent from a sender to the daemon.
- **JsonStatResponse** if sent from the daemon to the sender as the direct reply to the JsonStatRequest.

## Common parameters

The parameters described in this chapter are common and used in more message types. 
The parameters special for a particular message type are described in following chapters.

- `"ctype": "<STRING>"`
 defines the category. It has to be `stat`.

- `"type": "<STRING>"` 
 is a type of the JsonStatMessage and it is the key identification of an expected 
 structure of the rest of the message. If received as a JsonStatRequest the daemon 
 passes the message to a parser component configured for the receiving channel to get 
 the JsonStatRequest to be processed by the daemon. If sent from the daemon as a 
 JsonStatResponse it plays the same role for the addressee of the message.

- `"msgid": "<STRING>"`
 is the message identification unique for a sender. If used in JsonSchedulerMessage, it 
 is repated in the counterpart. Then it can be used by the sender to match outgoing and 
 incoming messages.

- `"naddr": "<STRING>"`
 is the node address as defined in "foursome".



## Stats types

### node-stat

Get statistics for a one particular node identified by ```naddr```.

JsonStatRequest:

```json
{
  "ctype": "stat",
  "type": "node-stat",
  "msgid": "<STRING>",
  "naddr": "<STRING>",
}
```

JsonStatResponse:

```json
{
  "ctype": "stat",
  "type": "node-stat",
  "msgid": "<STRING>",
  "naddr": "<STRING>",
  "stat": "<JSON>"
}
```

Properties from coordinator point of view. JSON format of the ```stat``` attribute collected for node with address ```naddr```:

```
{
  "rx_packets": "<INT>",    // number of packets successfuly received (node - > coord)
  "tx_packets": "<INT>",    // number of packets successfuly transmited (coord -> node)
  "rx_bytes": "<INT>",      // number of bytes successfuly received (node - > coord)
  "tx_bytes": "<INT>",      // number of bytes successfuly transmited (coord -> node)
  "broadcasts": "<INT>",    // number of broadcasts transmitted by the node (and received by coordinator)
  "timeouted": "<INT>",     // number of packets timeouted (coord -> node)
  "RSSI": "<INT>",          // RSSI from the last communication node directly communicating with coordinator (can also be the same node)
  "rx_timestamp": "<INT>",  // unix timestamp of the last successfuly received packet (coord -> node)
  "tx_timestamp": "<INT>"   // unix timestamp of the last successfuly transmited packet (node -> coord)
}
```

### general-stat

Get summary statistics from all the connected nodes.

JsonStatRequest:

```json
{
  "ctype": "stat",
  "type": "general-stat",
  "msgid": "<STRING>"
}
```

JsonStatResponse:

```json
{
  "ctype": "stat",
  "type": "general-stat",
  "msgid": "<STRING>",
  "stat": "<JSON>"
}
```

Properties from coordinator point of view. JSON format of the ```stat``` attribute with statistics collected from all the nodes.

```
{
  "rx_packets": "<INT>",    // number of packets successfuly received (node - > coord)
  "tx_packets": "<INT>",    // number of packets successfuly transmited (coord -> node)
  "rx_bytes": "<INT>",      // number of bytes successfuly received (node - > coord)
  "tx_bytes": "<INT>",      // number of bytes successfuly transmited (coord -> node)
  "broadcasts": "<INT>",    // number of broadcasts transmitted by the node (and received by coordinator)
  "timeouted": "<INT>",     // number of packets timeouted (coord -> node)
}
```

### iqrf-stat

Get IQRF network related stuff.

JsonStatRequest:

```json
{
  "ctype": "stat",
  "type": "iqrf-stat",
  "msgid": "<STRING>"
}
```

JsonStatResponse:

```json
{
  "ctype": "stat",
  "type": "iqrf-stat",
  "msgid": "<STRING>",
  "stat": "<JSON>"
}
```

JSON format of the ```stat``` attribute with the state of IQRF network.

```json
{
  "bonded_nodes": [<STRING>],     // list of bonded nodes
  "discovered_node": [<STRING>],  // list of discovered nodes
  "logical_topology" "<JSON>",      // json record in the format {'node': 'parent', ...}
  "interface_errors": "<INT>",      // number of IQRF interface errors (on SPI or CDC)
}
```

### ping-node

Ping a node identified by ```nadr```.

JsonStatRequest:

```json
{
  "ctype": "stat",
  "type": "ping-node",
  "naddr": "<STRING>",
  "msgid": "<STRING>"
}
```

JsonStatResponse:

```json
{
  "ctype": "stat",
  "type": "ping-node",
  "msgid": "<STRING>",
  "naddr": "<STRING>",
  "result": "<BOOL>"
}
```

Return ```result``` as a true or false depending on node availability.

