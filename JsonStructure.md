# JSON STRUCTURE

It is description of JSON messages used for communication with IQRF daemon. 

There are two basic types of messages:

- **JsonRequest** sent from a sender to the daemon
- **JsonResponse** sent from the daemon to the sender in most cases as direct reply of a JsonRequest

Descriptive form

```json
{
  "ctype": "|CTYPE|",
  "|CTYPE|": {
  }
}
```

Packed form

```json
{
  "|CTYPE|": {
  }
}
```

**ctype** is rudimentary division of the messages to these categories:

- dpa
- sched
- config
- stat

The daemon supports flexible configuration and thus it is possible to register other user specific 
categories together with appropriate serialize component. That is why the messages are completely 
encapsulated on this level even though there may be some possible overlaps of items, e.g. "mid" 
as a message identification. On the other hand it allows to handle the "mid" in a different way 
in categories.

Packed form is preferable one.
