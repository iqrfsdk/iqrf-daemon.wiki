# JSON STRUCTURE EXAMPLES for DPA
*under construction*

Examples derived from the proposal document JsonStructureDpa.

## Messages examples

message category (ctype) : dpa
message type (type) : dpaReq
periphery/device type (ptype) : raw

```json
{
  "dpa": {
    "mid": 1,
    "dpaReq": {
      "raw": {
        "rawReq": "00.00.06.03.ff.ff"
      },
      "props": {
        "timeout": 200
      } 
    } 
  }
}
```

message category: dpa
message type: dpaResp
periphery/device type: raw

```json
{
  "dpa": {
    "mid": 1,
    "dpaResp": {
      "status": "ok",
      "raw": {
        "rawReq": "00.00.06.03.ff.ff",
        "rawConf": "00.00.06.03.ff.ff.ff.2e.0a.04.00",
        "rawResp": "00.00.06.83.00.00.00.2c"
      },
      "props": {
        "timeout": 200
      } 
    } 
  }
}
```

message category: dpa
message type: dpaReq
periphery/device type: thermometer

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

message category: dpa
message type: dpaResp
periphery/device type: thermometer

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

message category: dpa
message type: propReq

```json
{
  "dpa": {
    "mid": 3,
    "propReq": {
      "props": {
        "timeout": 300,
        "echoProps": false,
        "retRawReq": false,
        "retRawResp": false,
        "retRawConfirm": false,
        "retTimestampReqIn": false,
        "retTimestampReqOut": false,
        "retTimestampResIn": false,
        "retTimestampResOut": false,
        "retTimestampConf": false,
        "timeFormat": "yy.mm.dd hh:mm:ss",
        "rawFormat": "xx."
      } 
    }
  }
}
```

message category: dpa
message type: propResp

```json
{
  "dpa": {
    "mid": 3,
    "propResp": {
      "props": {
        "timeout": 300,
        "echoProps": false,
        "retRawReq": false,
        "retRawResp": false,
        "retRawConfirm": false,
        "retTimestampReqIn": false,
        "retTimestampReqOut": false,
        "retTimestampResIn": false,
        "retTimestampResOut": false,
        "retTimestampConf": false,
        "timeFormat": "yy.mm.dd hh:mm:ss",
        "rawFormat": "xx."
      } 
    }
  }
}
```

# Handling of the errors

## Category level

```json
{
  "dpb": {
    "parseError": "Unknown category type: dpb"
  }
}
```

## Message type level

```json
{
  "dpa": {
    "dpbReq": {
      "parseError": "Unknown message type: dpbReq"
    }
  }
}
```

## Periphery level

```json
{
  "dpa": {
    "dpaReq": {
      "Fhermometer": {
      	"parseError": "Unknown periphery/device type: Fhermometer"
      }
    }
  }
}
```
