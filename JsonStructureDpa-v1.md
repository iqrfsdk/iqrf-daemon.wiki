# JSON STRUCTURE for DPA

*This document is draft under construction*

This message category is used for the main purpose of the daemon: 
Performing DPA requests and getting back DPA responses.

The messages of this category are generally called **JsonDpaMessage** and can 
be referred as:

- **JsonDpaRequest** is sent from a sender to the daemon.
- **JsonDpaResponse** is sent from the daemon to the sender as the direct 
reply to the JsonDpaRequest or as an asynchronous JsonDpaResponse.

**If there is an optional parameter and it is present in the JsonDpaRequest 
then it must be repeated in the matching JsonDpaResponse.**

## Common parameters

The parameters described in this chapter are common and used in more message types. 
The parameters special for a particular message type are described in following chapters.

- `"ctype": "<STRING>"`
 defines the category. It has to be `dpa` here.

- `"type": "<STRING>"` 
 is a type of the DPA message and it is the key identification of an expected structure of 
 the rest of the message. If received as a JsonDpaRequest the daemon passes the message to 
 a parser component configured for the receiving channel to get the DPA request to be sent 
 to IQRF network. If sent from the daemon as a JsonDpaResponse it plays the same role for 
 the addressee of the message.

- `"msgid": "<STRING>"`
 is the message identification unique for a sender. If used in JsonDpaRequest, it is repated 
 in the counterpart JsonDpaResponse. Then it can be used by the sender to match outgoing and 
 incoming messages.

- `"nadr": "<INT>"`
 is the node address as defined in "foursome".

- `"pnum": "<BYTE>"`
 is periphery number as defined in "foursome".

- `"pcmd": "<BYTE>"`
 is periphery command as defined in "foursome".

- `"hwpid": "<WORD>"`
 is hardware profile identification as defined in "foursome". It can be optional, in this case 
 the default value is `ffff`.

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
 is a string defining required command to be done. The content is specific to a particular 
 `"type"` parameter.

- `"status": "<STRING>"`
 is a string with textual form of response code returned by a JsonDpaResponse. Possible 
 values are described in dedicated chapter.

- `"timeout": <INT>`
 is the timeout value for DPA request. if zero, the timeout is infinite else it represents 
 time in milliseconds. If omitted the default timer value is used.

## Messages verbosity

The messages shall be as brief as possible. However sometimes it is required to get more 
verbose information, e.g. for debugging or statistic information. These parameters can 
be optionally added to any JsonDpaRequest and get back (must be repeated) required 
information by JsonDpaResponse. The parameters values are ignored in JsonDpaRequest 
(can be empty).

```json
{
  "ctype": "dpa",
  "type": "something",
  "nadr": 1,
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
  "nadr": 1,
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

Note the encoders verbosity can be configurable and the information can be sent by 
default for all JsonDpaResponse.

## Response & status codes

The response code is passed by `"rcode": <WORD>` as a number or by `"status": <STRING>` 
in the textual representation. The textual form comes from DPA.h declarations with 
some additions:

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
  "msgid": "1",
  "timeout": "1000",
  "request": "<BINARY>",
  "request-ts": "",
  "confirmation": "",
  "confirmation-ts": "",
  "response": "",
  "response-ts": ""
}
```

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "raw",
  "msgid": "1",
  "timeout": "1000",
  "request": "<BINARY>",
  "request-ts": "<TIMESTAMP>",
  "confirmation": "<BINARY>",
  "confirmation-ts": "<TIMESTAMP>",
  "response": "<BINARY>",
  "response-ts": "<TIMESTAMP>",
  "status": "<STRING>"
}
```

### raw-hdp

This is more detailed generic type to hold DPA message. It has per-parsed DPA message header:

JsonDpaRequest:

```json
{
  "ctype": "dpa",
  "type": "raw-hdp",
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "pnum": "<BYTE>",
  "pcmd": "<BYTE>",
  "hwpid": "<WORD>",
  "[req-data]": "<BINARY>",
  "request": "",
  "request-ts": "",
  "confirmation": "",
  "confirmation-ts": "",
  "response": "",
  "response-ts": ""
}
```

**Empty "" fields in JsonDpaRequest are optional and if present they are repeated and filled 
in JsonDpaResponse.**

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "raw-hd",
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "pnum": "<BYTE>",
  "pcmd": "<BYTE>",
  "hwpid": "<WORD>",
  "rcode": "<BYTE>",
  "dpaval": "<BYTE>",
  "[res-data]": "<BINARY>",
  "request": "<BINARY>",
  "request-ts": "<TIMESTAMP>",
  "confirmation": "<BINARY>",
  "confirmation-ts": "<TIMESTAMP>",
  "response": "<BINARY>",
  "response-ts": "<TIMESTAMP>",
  "status": "<STRING>"
}
```

## Predefined standard perifery types

This is a family of types holding DPA messages for standard periferies. Usage of these 
types simplifies encoding and parsing of binary data transported from or to IQRF network. 
Note it is not mandatory to use them and it is possible to transfer DPA messages in their 
generic **raw** or **raw-hdp** form.

### std-per-thermometer

This is the type to communicate with the standard perifery **thermometer**.

JsonDpaRequest:

```json
{
  "ctype": "dpa",
  "type": "std-per-thermometer",
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "cmd": "READ",
  "hwpid": "<WORD>",
  "request": "",
  "request-ts": "",
  "confirmation": "",
  "confirmation-ts": "",
  "response": "",
  "response-ts": ""
}
```
 
**Empty "" fields in JsonDpaRequest are optional and if present they are repeated and filled 
in JsonDpaResponse.**

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "std-per-thermometer",
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "cmd": "READ",
  "hwpid": "<WORD>",
  "rcode": "<BYTE>",
  "dpaval": "<BYTE>",
  "temperature": "<FLOAT>",
  "request": "<BINARY>",
  "request-ts": "<TIMESTAMP>",
  "confirmation": "<BINARY>",
  "confirmation-ts": "<TIMESTAMP>",
  "response": "<BINARY>",
  "response-ts": "<TIMESTAMP>",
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
  "type": "std-per-ledg",
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "cmd": "READ",
  "hwpid": "<WORD>",
  "request": "",
  "request-ts": "",
  "confirmation": "",
  "confirmation-ts": "",
  "response": "",
  "response-ts": ""
}
```

**Empty "" fields in JsonDpaRequest are optional and if present they are repeated and filled 
in JsonDpaResponse.**

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "std-per-ledg",
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "cmd": "READ",
  "hwpid": "<WORD>",
  "rcode": "<BYTE>",
  "dpaval": "<BYTE>",
  "[led-state]": "<STRING>",
  "request": "<BINARY>",
  "request-ts": "<TIMESTAMP>",
  "confirmation": "<BINARY>",
  "confirmation-ts": "<TIMESTAMP>",
  "response": "<BINARY>",
  "response-ts": "<TIMESTAMP>",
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

**led-state**
Is string with the led state :
- off
- on

### std-per-frc

Is for FRC commands. Not all features of FRC is implemented to JsonMessages

JsonDpaRequest:

```json
{
  "ctype": "dpa",
  "type": "std-per-frc",
  "msgid": "1",
  "timeout": "1000",
  "cmd": "<STRING>",
  "hwpid": "<WORD>",
  "[frc-cmd]": "<STRING>",
  "[frc-type]": "<STRING>",
  "[frc-user]": "<INT>",
  "[user-data]": "<BINARY>",
  "request": "",
  "request-ts": "",
  "confirmation": "",
  "confirmation-ts": "",
  "response": "",
  "response-ts": ""
}
```

**Empty "" fields in JsonDpaRequest are optional and if present they are repeated and filled 
in JsonDpaResponse.**

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "std-per-frc",
  "msgid": "1",
  "timeout": "1000",
  "cmd": "<STRING>",
  "hwpid": "<WORD>",
  "rcode": "<BYTE>",
  "dpaval": "<BYTE>",
  "[frc-cmd]": "<STRING>",
  "[frc-type]": "<STRING>",
  "[frc-data]": "<INT>",
  "values": "<BINARY>",
  "request": "<BINARY>",
  "request-ts": "<TIMESTAMP>",
  "confirmation": "<BINARY>",
  "confirmation-ts": "<TIMESTAMP>",
  "response": "<BINARY>",
  "response-ts": "<TIMESTAMP>",
  "status": "<STRING>"
}
```

The message has to have predefined **frc-cmd** or the pair **frc-type** and **frc-user** 
for user-defined FRC commands. If defined **frc-cmd** the pair **frc-type** and **frc-user** 
in case are ignored and may be omitted.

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
Number defining user FRC. Starts from zero and it is added to user spans as defined in 
FRC doc [TODO]

**values**
Returned data

### std-per-io

Is for IO messages. Just single I/O pin can be controlled for now. Not all features of IO 
is implemented to JsonMessages.

JsonDpaRequest:

```json
{
  "ctype": "dpa",
  "type": "std-per-io",
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "cmd": "<STRING>",
  "hwpid": "<WORD>",
  "port": "<STRING>",
  "bit": "<INT>",
  "[inp]": "<BOOL>",
  "request": "",
  "request-ts": "",
  "confirmation": "",
  "confirmation-ts": "",
  "response": "",
  "response-ts": ""
}
```

**Empty "" fields in JsonDpaRequest are optional and if present they are repeated and filled 
in JsonDpaResponse.**

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "std-per-io",
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "cmd": "<STRING>",
  "hwpid": "<WORD>",
  "rcode": "<BYTE>",
  "dpaval": "<BYTE>",
  "port": "<STRING>",
  "bit": "<INT>",
  "[inp]": "<BOOL>",
  "[val]": "<BOOL>",
  "request": "<BINARY>",
  "request-ts": "<TIMESTAMP>",
  "confirmation": "<BINARY>",
  "confirmation-ts": "<TIMESTAMP>",
  "response": "<BINARY>",
  "response-ts": "<TIMESTAMP>",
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
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "cmd": "<STRING>",
  "hwpid": "<WORD>"
}
```

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "std-per-os",
  "msgid": "1",
  "timeout": "1000",
  "nadr": "<WORD>",
  "cmd": "<STRING>",
  "hwpid": "<WORD>",
  "rcode": "<BYTE>",
  "dpaval": "<BYTE>",
  ...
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
