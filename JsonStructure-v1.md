# JSON STRUCTURE
*under construction*

It is description of JSON messages used for communication with IQRF daemon. 

The messages are divided to these categories:

- dpa
- sched
- config
- stat

The daemon supports flexible configuration and thus it is possible to register other user specific 
categories together with appropriate serialize component.

```json
{
  "ctype": "dpa",
  "...": "..."
}
```
See detailed description of the categories at:
[Dpa category description](JsonStructureDpa-v1.md)
TODO
