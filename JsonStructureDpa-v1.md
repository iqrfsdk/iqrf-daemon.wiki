# JSON STRUCTURE for DPA
*under construction*

This message category is used for the main purpose of the daemon: Performing DPA requests and getting back DPA responses. 

So there are two basic types of messages:

- **JsonDpaRequest** sent from a sender to the daemon.
- **JsonDpaResponse** sent from the daemon to the sender as the direct reply to the JsonDpaRequest or as an asynchronous JsonDpaResponse.

## Data types

Used data types follows generic [JSON](http://json.org/) syntax. The only specialty is coding of numbers in hexadecimal representation. JSON doesn't support hexadecimal so the data has to be presented as strings with variable length depending on passed type. The strings can contain the only characters **[0-9,a-f,A-F]** (case insensitive) and separators as declared bellow.

These names of data types are defined:

- **INT** integer value
- **BOOL** boolean value
- **FLOAT** float value 
- **STRING** generic string value
- **BYTE** Byte value coded as 2 hexadecimal characters, e.g `1f`
- **WORD** Word (16 bits) value coded as 4 hexadecimal characters, e.g `a41f`
- **BINARY** binary data coded as a variable number of 2 character pairs separated by space or dot, e.g. `00.00.06.03.ff.ff` is equivalent to `00 00 06 03 ff ff`
- **TIMESTAMP** TODO format.

## Message declarations
The messages consists prom parameters declared as:
`"parameter": "<data-type>"` where `data-type` is specified by previous chapter.

Message declaration:

```json
{
  "ctype": "<STRING>",
  "type": "<STRING>",
  "node": "<INT>",
  "pnum": "<BYTE>",
  "[hwpid]": "<WORD>",
  "value": "<FLOAT>",
  "flag": "<BOOL>",
  "data": "<BINARY>",
}

```

The parameters can be mandatory or optional. If the parameter is optional in the message declaration it is wrapped by `[] ` brackets - `[hwpid]` declared above. 

If a parameter is optional and it is present in the JsonDpaRequest then it must be repeated in the matching JsonDpaResponse.

Valid message instance  of the declaration above:
```json
{
  "ctype": "dpa",
  "type": "something",
  "node": 1,
  "pnum": "0a",
  "hwpid": "ffff",
  "value": 25.1,
  "flag": true,
  "data": "00.00.06.03.ff.ff",
}

```
`ctype` must be: `"dpa"` here.
`hwpid` is there, but can be ommitted as it is just optional.

Note there is a little trick to satisfy embedded JSON format syntax check of MarkDown used in this document. Compare declaration: `"node": "<INT>"` and the instance: `"node": 1`. Value 1 is JSON number, so it is not quoted by `""`, however `"<INT>"` is. So don't be perplexed by it.

## Common parameters
The parameters described in this chapter are common and used in more message types. The parameters special for a particular message type are described in following chapters.

- `"ctype": "<STRING>"`
 defines the category. It has to be `dpa` 

- `"type": "<STRING>"` 
 is a type of the DPA message and it is the key identification of an expected structure of the rest of the message. If received as  a JsonDpaRequest the daemon passes the message to a parser component configured for the receiving channel to get the DPA request to be sent to IQRF network. If sent from the daemon as a JsonDpaResponse it plays the same role for the addressee of the message.

- `"msgid": "<STRING>"`
 is the message identification unique for a sender. If used in JsonDpaRequest, it is repated in the counterpart JsonDpaResponse. Then it can be used by the sender to match outgoing and incoming messages.

- `"node": "<INT>"`
 is the node number as defined in "foursome"

- `"pnum": "<BYTE>"`
 is periphery number as defined in "foursome"

- `"pcmd": "<BYTE>"`
 is periphery command as defined in "foursome"

- `"hwpid": "<WORD>"`
 is hardware profile identification as defined in "foursome". It can be optional, in this case the default value is `ffff`

- `"rcode": "<BYTE>"`
 is the response code.

- `"request": "<BINARY>"`
 are bytes to be sent as a DPA request IQRF network.

- `"request-ts": "<TIMESTAMP>"`
 is request sent to IQRF net time-stamp.

- `"response": "<BINARY>"`
 are bytes received as a DPA response from IQRF network.

- `"response-ts": "<TIMESTAMP>"`
 is response received from IQRF net time-stamp.

- `"confirmation": "<BINARY>"`
 are bytes received as a DPA confirmation from IQRF network.

- `"confirmation-ts": "<TIMESTAMP>"`
 is confirmation received from IQRF net time-stamp.

- `"data": "<BINARY>"`
 are bytes forming an optional data part of a DPA if applicable.

- `"cmd": "<STRING>"`
 is a string defining required command to be done. The content is specific to a particular `"type"` parameter.

- `"status": "<STRING>"`
 is a string with textual form of response code returned by a JsonDpaResponse. Possible values are described in dedicated chapter.

- `"timeout": <INT>`
 is the timeout value for DPA request. if zero, the timeout is infinite else it represents time in milliseconds. If omitted the default timer value is used.  

## Messages verbosity
The messages shall be as brief as possible. However sometimes it is required to get more verbose information, e.g. for debugging or statistic information. These parameters can be optionally added to any JsonDpaRequest and get back (must be repeated) required information by JsonDpaResponse. The parameters values are ignored in JsonDpaRequest (can be empty).


```json
{
  "ctype": "dpa",
  "type": "something",
  "node": 1,
  "pnum": "06",
  "pcmd": "03",
  "timeout": 200,
  "request": "",
  "request-ts": "",
  "response": "",
  "response-ts": "",
  "confirmation": "",
  "confirmation-ts": ""
}

```

Is responded:

```json
{
  "ctype": "dpa",
  "type": "std-prf-ledr",
  "node": 1,
  "cmd": "PULSE",
  "timeout": 200,
  "request": "00.00.06.03.ff.ff",
  "request-ts": "1234567456.456",
  "response": "00.00.06.83.00.00.00.2c",
  "response-ts": "1234567456.511",
  "confirmation": "00.00.06.03.ff.ff.ff.2e.0a.04.00",
  "confirmation-ts": "1234567456.500"
}

```

Note the encoders verbosity can be configurable and the information can be sent by default for all JsonDpaResponse.


## Response codes

The response code is passed by `"rcode": <WORD>` as a number or by `"status": <STRING>` in the textual representation. The textual form comes from DPA.h declarations with some additions:

| NUMBER | STRING | Comment |
| --- | --- | --- |
| -2 | ERROR_PROMISE_TIMEOUT | not used in rtype |
| -1 | ERROR_TIMEOUT | not used in rtype |
| 0 | STATUS_NO_ERROR | |
| 1 | ERROR_FAIL | |
| 2 | ERROR_PCMD | |
| 3 | ERROR_PNUM | |
| 4 | ERROR_ADDR | |
| 5 | ERROR_DATA_LEN | |
| 6 | ERROR_DATA | |
| 7 | ERROR_HWPID | |
| 8 | ERROR_NADR | |
| 9 | ERROR_IFACE_CUSTOM_HANDLER | |
| 0xA | ERROR_MISSING_CUSTOM_DPA_HANDLER | |
| 0xB ... 0x1F| ... | not used as response code |
| 0x20 ... 0x3F | ERROR_USER_... | depends on user implementation |
| [0x40 ... 0xFF] | ... | not used as response code |

## Predefined generic types
These types can hold any DPA messages:

### raw
This is the most generic type. It can hold any DPA messages.

JsonDpaRequest:

```json
{
  "ctype": "dpa",
  "type": "raw",
  "request": "<BINARY>"
}

```

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "raw",
  "response": "<BINARY>"
}

```

### raw-hd

This is more detailed generic type to hold DPA message. It has per-parsed DPA message header:


JsonDpaRequest:
```json
{
  "ctype": "dpa",
  "type": "raw-hd",
  "node": "<INT>",
  "pnum": "<BYTE>",
  "pcmd": "<BYTE>",
  "[data]": "<BINARY>"
}

```

JsonDpaResponse:
```json
{
  "ctype": "dpa",
  "type": "raw-hd",
  "node": "<INT>",
  "pnum": "<BYTE>",
  "pcmd": "<BYTE>",
  "rcode": "<WORD>",
  "dpa": "<BYTE>",
  "[data]": "<BINARY>"
}

```

## Predefined standard perifery types
This is a family of types holding DPA messages for standard periferies. Usage of these types simplifies encoding and parsing of binary data transported from or to IQRF network. Note it is not mandatory to use them and it is possible to transfer DPA messages in their generic **raw** or **raw-hd** form. 

### std-per-thermometer

This is the type to communicate with the standard perifery **thermometer**.

JsonDpaRequest:
```json
{
  "ctype": "dpa",
  "type": "std-per-thermometer",
  "node": "<INT>",
  "cmd": "READ"
}

```

JsonDpaResponse:
```json
{
  "ctype": "dpa",
  "type": "std-per-thermometer",
  "node": "<INT>",
  "cmd": "READ",
  "temperature": "<FLOAT>",
  "status": "<STRING>"
}

```
**cmd**
Is command string:
- READ

**temperature**
Is the measured temperature value in Celsius degrees.

### std-per-ledg & std-per-ledr

It controls LEDG, LEDR

JsonDpaRequest:
```json
{
  "ctype": "dpa",
  "type": "<STRING>",
  "node": "<INT>",
  "cmd": "READ"
}

```

JsonDpaResponse:
```json
{
  "ctype": "dpa",
  "type": "std-per-ledg",
  "node": "<INT>",
  "cmd": "READ",
  "status": "<STRING>"
}

```

**type**
- std-per-ledg
- std-per-ledr

**cmd**
Is command string:
- OFF
- ON
- GET
- PULSE


### std-per-frc
Is for FRC commands. Not all features of FRC is implemented to JsonMessages

JsonDpaRequest:
```json
{
  "ctype": "dpa",
  "type": "std-per-frc",
  "cmd": "<STRING>",
  "[frc-cmd]": "<STRING>",
  "[frc-type]": "<STRING>",
  "[frc-user]": "<INT>"
}

```

JsonDpaResponse:
```json
{
  "ctype": "dpa",
  "type": "std-per-frc",
  "cmd": "<STRING>",
  "[frc-cmd]": "<STRING>",
  "[frc-type]": "<STRING>",
  "[frc-user]": "<INT>",
  "values": "<BINARY>",
  "status": "<STRING>"
}

```
The message has to have predefined **frc-cmd** or the pair **frc-type** and **frc-user** fro user -defined FRC commands. If defined **frc-cmd** the pair **frc-type** and **frc-user** in case are ignored and may be omitted

**cmd**
Is command string:
- SEND
- EXTRARESULT
- SEND_SELECTIVE
- SET_PARAMS


**frc-cmd**
Is predefined FRC command:
- Prebonding
- UART_SPI_data
- AcknowledgedBroadcastBits
- Temperature
- AcknowledgedBroadcastBytes
- MemoryRead
- MemoryReadPlus1
- FrcResponseTime

**frc-type**
Is FRC type:

- GET_BIT2
- GET_BYTE
- GET_BYTE2

**frc-user**
Number defining user FRC. Starts from zero and it is added to user spans as defined in FRC doc [TODO]

**values**
Returned data


### std-per-io
Is for IO messages. Just single I/O pin can be controlled for now. Not all features of IO is implemented to JsonMessages.

JsonDpaRequest:
```json
{
  "ctype": "dpa",
  "type": "std-per-io",
  "node": "<INT>",
  "cmd": "<STRING>",
  "port": "<STRING>",
  "bit": "<INT>",
  "[inp]": "<BOOL>",
}

```

JsonDpaResponse:
```json
{
  "ctype": "dpa",
  "type": "std-per-io",
  "node": "<INT>",
  "cmd": "<STRING>",
  "port": "<STRING>",
  "bit": "<INT>",
  "[inp]": "<BOOL>",
  "[val]": "<BOOL>",
  "status": "<STRING>"
}

```

**cmd**
Is command string:
- DIRECTION
- SET
- GET

**port**
It defines port:
- PORTA
- PORTB
- PORTC
- PORTE
- WPUB
- WPUE

**bit**
It defines bit 0-7

**inp**
If true it is input else output. It is used with command DIRECTION 

**val**
Holds pin state. It is used with command SET and GET

### std-per-os
Is for OS messages. Just a prototype now without functionality

JsonDpaRequest:
```json
{
  "ctype": "dpa",
  "type": "std-per-os",
  "node": "<INT>",
  "cmd": "<STRING>",
}

```

JsonDpaResponse:
```json
{
  "ctype": "dpa",
  "type": "std-per-os",
  "node": "<INT>",
  "cmd": "<STRING>",
  "status": "<STRING>"
}

```

**cmd**
Is command string:
- READ
- RESET
- READ_CFG
- RFPGM
- SLEEP
- BATCH
- SET_USEC
- SET_MID
- RESTART
- WRITE_CFG_BYTE
- LOAD_CODE
- WRITE_CFG


## Predefined standard device types
TODO
