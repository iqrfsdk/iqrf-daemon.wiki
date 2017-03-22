# JSON STRUCTURE for DPA

Some points to reflect on more.

## Q1:

... It is possible dynamically set properties of the responses ...

- required at all?
- shouldn't be just a matter of static configuration of serializer component?

## Q2:

**ver** (optional) is identification of expected parser. The daemon may used it to select appropriate serializer component.
**rtopic** (optional) is string to be used to address JsonResponse. For example to form a topic in case of MQTT messaging.

```json
{
  "ctype": "dpa",
  "dpa": {
     "mid": "|MID|",
     "ver": "|VER|",
     "rtopic": "|RTOPIC|",
     "type": "|DPA|",
     "|DPA|": {
     } 
  }
}
```

## Q3:

- distinguish asynchronous packets coming from IQRF network

## Q4:

- list possible values of status for json response

## Q5:

- describe properties items, specify formats

## Q6:

- descriptive vers. packed form - is it necessary to support both? The packed one is preferred, however desciptive may be simpler to parse

## Q7:

Properties must not be the special JSON object in response. Lets have:

```json
{
  "dpa": {
    "mid": 2,
    "dpaReq": {
      "thermometer": {
        "addr": 0,
        "cmd": "READ",
        "hwpid": "0xffff"
      },
      "props": {
        "timeout": 200,
        "retRawReq": true,
        "retRawResp": true
      } 
    }
  }
}
```
Possible response

```json
{
  "dpa": {
    "mid": 2,
    "dpaResp": {
      "status": "ok",
      "thermometer": {
        "addr": 0,
        "cmd": "READ",
        "hwpid": "0xffff",
        "temperature": 23.0
      },
      "props": {
        "timeout": 200,
        "rawReq": "00.00.0a.00.ff.ff",
        "rawResp": "00.00.0a.80.00.00.00.00.17.70.01"
      } 
    } 
  }
}
```
Or

```json
{
  "dpa": {
  "mid": 2,
    "dpaResp": {
      "status": "ok",
      "thermometer": {
        "addr": 0,
        "cmd": "READ",
        "hwpid": "0xffff",
        "temperature": 23.0,
        "timeout": 200,
        "rawReq": "00.00.0a.00.ff.ff",
        "rawResp": "00.00.0a.80.00.00.00.00.17.70.01"
      }
    } 
  }
}
```

