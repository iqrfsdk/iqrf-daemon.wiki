# JSON STRUCTURE DPA

This category is used for main purpose of the daemon: performing DPA requests and getting back DPA responses. It is possible dynamically set properties of the responses. *TODO: required at all? Shouldn't be just a matter of static configuration of serializer component?*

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
**mid** (optional) is the message id unique for a sender. If used in JsonRequest, it is repated by counterpart JsonResponse.
**ver** (optional) is identification of expected parser. The daemon may used it to select appropriate serializer component.
**rtopic** (optional) is string to be used to address JsonResponse. For example to form a topic in case of MQTT messaging.  
**type** (mandatory) is type of DPA message:

- dpareq
- dpares
- propreq
- propres

## dpareq
It is JsonRequest used to send DPA request to the daemon. The daemon parse the content and execute the DPA request.
 
```json
{
  "ctype": "dpa",
  "dpa": {
    "type": "dpareq"
    "dpareq": {
      "ptype": "|PERF|"
      "|PERF|": {
        "...": "..."
      }
      "props": {
      } 
    } 
  }
}
```
**ptype** (mandatory) is perifery(device) specification and perifery specific data.
**props** (optional) is properties set use for this particular request. See description in dedicated chapter bellow.

### ptype

The item **ptype** differentiates required periphery. Underlying object is specific for the periphery and depends on the implementation. The daemon support adopting and thus enlarging specific Serializer component. In this way it is possible to add user specific periphery or modify existing one.  

Predefined suported perf (standard peripheries):

- Raw
- Thermometer
- LedG
- LedR
- Frc
- Io
- Os

**Raw** is used for unspecified periphery. It passes just raw DPA message to be executed.


```json
{
  "ctype": "dpa",
  "dpa": {
    "type": "dpareq"
    "dpareq": {
      "ptype": "Raw"
      "Raw": {
        "Request": "00 00 06 03 ff ff"
      }
      "props": {
        "timeout": 200
      } 
    } 
  }
}
```
**Thermometer** is used for Thermometer periphery

```json
{
  "ctype": "dpa",
  "dpa": {
    "type": "dpareq"
    "dpareq": {
      "ptype": "Thermometer"
      "Thermometer": {
        "Addr": 0,
        "Comd": "READ"        
      }
    } 
  }
}
```
TODO others

## dpares
It is JsonResponse used to send DPA response from the daemon. It can be a DPA response to a previous DPA request or asynchronous DPA response from IQRF network.
TODO distinguish asynchronous

```json
{
  "ctype": "dpa",
  "dpa": {
    "type": "dpares"
    "dpares": {
      "status": "OK"
      "ptype": "|PERF|"
      "|PERF|": {
        "...": "..."
      }
    } 
  }
}
```

**status** is result of response TODO list possible values
**ptype** differentiates the periphery. Underlying object is specific for the periphery and depends on the implementation. It differs from original request as it obviously holds some data to be returned. It is possible to influence detailness of response parameters via properties (see bellow). For example:

This JsonRequest
```json
{
  "ctype": "dpa",
  "dpa": {
    "type": "dpareq"
    "dpareq": {
      "status": "OK"
      "ptype": "Thermometer"
      "Thermometer": {
        "Addr": 0,
        "Comd": "READ",
      }
      "props": {
        "timeout": 200
        "retRawReq": true,
        "retRawResp": true,
      } 
    } 
  }
}
```

is responded by this JsonResponse:
```json
{
  "ctype": "dpa",
  "dpa": {
    "type": "dpareq"
    "dpareq": {
      "status": "OK"
      "ptype": "Thermometer"
      "Thermometer": {
        "Addr": 0,
        "Comd": "READ",
        "Temperature": 23.0        
      }
      "props": {
        "timeout": 200
        "rawReq": 00 00 0a 00 ff ff,
        "rawResp": 00 00 0a 80 00 00 00 00 17 70 01
      } 
    } 
  }
}
```

## propreq
It is JsonRequest used to send to daemon to set default properties of returned DPA responses.
TODO: required at all? Shouldn’t be just a matter of static configuration of parsers/encoders?
```json
{
  "ctype": "dpa",
  "dpa": {
     "type": "propreq"
     "props": {
       "timeout": 300,
       "echoprops": false,
       "retRawReq": false,
       "retRawResp": false,
       "retRawConfirm": false,
       "retTimestampReqIn": false,
       "retTimestampReqOut": false,
       "retTimestampResIn": false,
       "retTimestampResOut": false,
       "retTimestampConf": false,
       "timeFormat": "yy.mm.dd hh:mm:ss",
       "rawFormat": "xx.",
     } 
  }
}
```

TODO describe properties items, specify formats

## propres
It is JsonResponse used to send from daemon to return effective set of default properties of returned DPA responses.

```json
{
  "ctype": "dpa",
  "dpa": {
     "type": "propres"
     "props": {
       "retRawReq": false,
       "retRawResp": false,
       "retRawConfirm": false,
       "retTimestampReqIn": false,
       "retTimestampReqOut": false,
       "retTimestampResIn": false,
       "retTimestampResOut": false,
       "retTimestampConf": false,
       "timeFormat": "yy.mm.dd hh:mm:ss",
       "rawFormat": "xx.",
     } 
  }
}
```

## Error handling
Incoming JsonRequests are handled by Serializers (parsers) in the hiearchical way.
- Category (dpa)
	- type (dpareq)
		- ptype (thermometer)

A parse error is responded on the layer above and returned to the sender with the item **parseError**. For example:

An error in the Category level:
```json
{
  "ctype": "dpb",
  "parseError": "Unknown category type: dpb"
}
```
An error in the message type level:

```json
{
  "ctype": "dpa",
  "dpa": {
    "type": "dpbreq"
  	"parseError": "Unknown message type: dpbreq"
  }
}
```
An error in the periphery level:

```json
{
  "ctype": "dpa",
  "dpa": {
    "type": "dpareq"
    "dpareq": {
      "ptype": "Fhermometer"
      "parseError": "Unknown periphery type: Fhermometer"
    }
  }
}
```

## TODO alternative
It seems there is a lot of redundancies in the proposed JsonStructure, mostly these **type** items. It is for FFS to verify if it is possible and applicable by JSON parser and from performance POV (a lot of textual comparisons?) to use a simpler form:

```json
{
  "dpa": {
    "dpareq": {
      "status": "OK"
      "Thermometer": {
        "Addr": 0,
        "Comd": "READ",
        "Temperature": 23.0        
      }
      "props": {
        "timeout": 200
        "rawReq": 00 00 0a 00 ff ff,
        "rawResp": 00 00 0a 80 00 00 00 00 17 70 01
      } 
    } 
  }
}
```
