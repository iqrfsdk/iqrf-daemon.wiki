# JSON STRUCTURE for DPA
*under construction*

This category is used for main purpose of the daemon: performing DPA requests and getting back DPA responses. 
It is possible dynamically set properties of the responses.

Descriptive form

```json
{
  "ctype": "dpa",
  "dpa": {
     "mid": "|MID|",
     "type": "|DPA|",
     "|DPA|": {
     } 
  }
}
```

Packed form

```json
{
  "dpa": {
     "mid": "|MID|",
     "|DPA|": {
     } 
  }
}
```

**mid** (optional) is the message id unique for a sender. If used in JsonRequest, it is repated by counterpart JsonResponse.
**type** (mandatory) is type of DPA message:

- dpaReq
- dpaResp
- propReq
- propResp


## dpaReq
It is JsonRequest used to send DPA request to the daemon. The daemon parse the content and execute the DPA request.

Descriptive form
 
```json
{
  "ctype": "dpa",
  "dpa": {
    "mid": "|MID|",
    "type": "dpaReq",
    "dpaReq": {
      "ptype": "|PERF|",
      "|PERF|": {
        "...": "..."
      },
      "props": {
      } 
    } 
  }
}
```

Packed form

```json
{
  "dpa": {
    "mid": "|MID|",
    "dpaReq": {
      "|PERF|": {
        "...": "..."
      },
      "props": {
      } 
    } 
  }
}
```

**ptype** (mandatory) is perifery(device) specification and perifery specific data.
**props** (optional) is properties set use for this particular request. See description in dedicated chapter bellow.


### ptype

The item **ptype** differentiates required periphery. Underlying object is specific for the periphery or device 
and depends on the implementation. The daemon support adopting and thus enlarging specific Serializer component. 
In this way it is possible to add user specific periphery, device or modify existing one.  

Predefined supported perf (standard peripheries):

- Raw
- Thermometer
- LedG
- LedR
- Frc
- Io
- Os

**Raw** is used for unspecified periphery. It passes just raw DPA message to be executed.


## dpaResp

It is JsonResponse used to send DPA response from the daemon. It can be a DPA response to a previous DPA request 
or asynchronous DPA response from IQRF network.

Descriptive form

```json
{
  "ctype": "dpa",
  "dpa": {
    "mid": "|MID|",
    "type": "dpaResp",
    "dpaResp": {
      "status": "|STATUS|",
      "ptype": "|PERF|",
      "|PERF|": {
        "...": "..."
      }
    } 
  }
}
```

Packed form

```json
{
  "dpa": {
    "mid": "|MID|",
    "dpaResp": {
      "status": "|STATUS|",
      "|PERF|": {
        "...": "..."
      }
    } 
  }
}
```

**status** is result of response
**ptype** differentiates the periphery. Underlying object is specific for the periphery and depends on the implementation. It differs from original request as it obviously holds some data to be returned. It is possible to influence detailness of response parameters via properties (see bellow).


## propReq

It is JsonRequest used to send to daemon to set default properties of returned DPA responses.

Descriptive form

```json
{
  "ctype": "dpa",
  "mid": "|MID|",
  "dpa": {
     "type": "propReq",
     "props": {
       "timeout": "|TIMEOUT|",
       "echoprops": "|ECHOPROPS|",
       "retRawReq": "|RETRAWREQ|",
       "retRawResp": "|RETRAWREQ|",
       "retRawConfirm": "|RETRAWCONFIRM|",
       "retTimestampReqIn": "|RETTIMESTAMPREQIN|",
       "retTimestampReqOut": "|RETTIMESTAMPREQOUT|",
       "retTimestampRespIn": "|RETTIMESTAMPRESPIN|",
       "retTimestampRespOut": "|RETTIMESTAMPRESPOUT|",
       "retTimestampConf": "|RETTIMESTAMPCONFIRM|",
       "timeFormat": "|TIMEFORMAT|",
       "rawFormat": "|RAWFORMAT|"
     } 
  }
}
```

Packed form

```json
{
  "dpa": {
    "mid": "|MID|",
    "propReq": {
      "props": {
         "timeout": "|TIMEOUT|",
         "echoprops": "|ECHOPROPS|",
         "retRawReq": "|RETRAWREQ|",
         "retRawResp": "|RETRAWREQ|",
         "retRawConfirm": "|RETRAWCONFIRM|",
         "retTimestampReqIn": "|RETTIMESTAMPREQIN|",
         "retTimestampReqOut": "|RETTIMESTAMPREQOUT|",
         "retTimestampRespIn": "|RETTIMESTAMPRESPIN|",
         "retTimestampRespOut": "|RETTIMESTAMPRESPOUT|",
         "retTimestampConf": "|RETTIMESTAMPCONFIRM|",
         "timeFormat": "|TIMEFORMAT|",
         "rawFormat": "|RAWFORMAT|"
      }  
    }
  }
}
```

## propResp

It is JsonResponse used to send from daemon to return effective set of default properties of returned DPA responses.

Decriptive form

```json
{
  "ctype": "dpa",
  "dpa": {
    "mid": "|MID|",
    "type": "propResp",
    "props": {
       "retRawReq": "|RETRAWREQ|",
       "retRawResp": "|RETRAWREQ|",
       "retRawConfirm": "|RETRAWCONFIRM|",
       "retTimestampReqIn": "|RETTIMESTAMPREQIN|",
       "retTimestampReqOut": "|RETTIMESTAMPREQOUT|",
       "retTimestampRespIn": "|RETTIMESTAMPRESPIN|",
       "retTimestampRespOut": "|RETTIMESTAMPRESPOUT|",
       "retTimestampConf": "|RETTIMESTAMPCONFIRM|",
       "timeFormat": "|TIMEFORMAT|",
       "rawFormat": "|RAWFORMAT|"
    } 
  }
}
```

Packed form

```json
{
  "dpa": {
    "mid": "|MID|",
    "propResp": {
      "props": {
       "retRawReq": "|RETRAWREQ|",
       "retRawResp": "|RETRAWREQ|",
       "retRawConfirm": "|RETRAWCONFIRM|",
       "retTimestampReqIn": "|RETTIMESTAMPREQIN|",
       "retTimestampReqOut": "|RETTIMESTAMPREQOUT|",
       "retTimestampRespIn": "|RETTIMESTAMPRESPIN|",
       "retTimestampRespOut": "|RETTIMESTAMPRESPOUT|",
       "retTimestampConf": "|RETTIMESTAMPCONFIRM|",
       "timeFormat": "|TIMEFORMAT|",
       "rawFormat": "|RAWFORMAT|"
      }
    }  
  }
}
```

## Error handling

Incoming JsonRequests are handled by Serializers (parsers) in the hiearchical way.

- category type (dpa)
	- message type (dpareq)
		- periphery/device type (thermometer)

A parse error is responded on the layer above and returned to the sender with the item **parseError**.

### Category level

```json
{
  "dpb": {
    "parseError": "|PARSEERROR|"
  }
}
```

### Message type level

```json
{
  "dpa": {
  "dpbReq": {
      "parseError": "|PARSEERROR|"
    }
  }
}
```

### Periphery level

```json
{
  "dpa": {
    "dpaReq": {
      "Fhermometer": {
        "parseError": "|PARSEERROR|"
      }
    }
  }
}
```

See JsonStructureDpaExamples.md for actual examples.

