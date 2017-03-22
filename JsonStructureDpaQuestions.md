# JSON STRUCTURE for DPA

Some points to reclect on more.

Q1:

... It is possible dynamically set properties of the responses ...

- required at all?
- shouldn't be just a matter of static configuration of serializer component?

Q2:

**ver** (optional) is identification of expected parser. The daemon may used it to select appropriate serializer component.
**rtopic** (optional) is string to be used to address JsonResponse. For example to form a topic in case of MQTT messaging.

```json
{
  "ctype": "dpa",
  "dpa": {
     "mid": "|MID|",
     "ver": "|VER|",
     "rtopic": "|RTOPIC|"
     "type": "|DPA|"
     "|DPA|": {
     } 
  }
}
```

Q3:

- distinguish asynchronous packets coming from IQRF network

Q4:

- list possible values of status for json response

Q5:

- describe properties items, specify formats
