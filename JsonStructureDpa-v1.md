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

- `"nadr": "<STRING>"`
 is the node address as defined in "foursome".

- `"pnum": "<STRING>"`
 is periphery number as defined in "foursome".

- `"pcmd": "<STRING>"`
 is periphery command as defined in "foursome".

- `"hwpid": "<STRING>"`
 is hardware profile identification as defined in "foursome". It can be optional, in this case 
 the default value is `ffff`.

- `"rcode": "<BYTE>"`
 is the response code.

- `"request": "<BINARY>"`
 are bytes to be sent as a DPA request IQRF network.

- `"request_ts": "<TIMESTAMP>"`
 is request sent to IQRF net timestamp.

- `"response": "<BINARY>"`
 are bytes received as a DPA response from IQRF network.

- `"response_ts": "<TIMESTAMP>"`
 is response received from IQRF net timestamp.

- `"confirmation": "<BINARY>"`
 are bytes received as a DPA confirmation from IQRF network.

- `"confirmation_ts": "<TIMESTAMP>"`
 is confirmation received from IQRF net timestamp.

- `"data": "<BINARY>"`
 are bytes forming an optional data part of a DPA if applicable.

- `"cmd": "<STRING>"`
 is a string defining required command to be done. The content is specific to a particular 
 `"type"` parameter.

- `"status": "<STRING>"`
 is a string with textual form of response code returned by a JsonDpaResponse. Possible 
 values are described in dedicated chapter.

- `"timeout": "<INT>"`
 is the timeout value for DPA request. if zero, the timeout is infinite else it represents 
 time in milliseconds. If omitted the default timer value is used.

## Messages verbosity

The messages shall be as brief as possible. However sometimes it is required to get more 
verbose information, e.g. for debugging or statistic information. These parameters can 
be optionally added to any JsonDpaRequest and get back (must be repeated) required 
information by JsonDpaResponse. The parameters values are ignored in JsonDpaRequest 
(can be empty).

If the parameter is optional in the message declaration it is wrapped by `[]` brackets. 

```json
{
  "ctype":"dpa",
  "type":"<STRING>",
  "msgid":"<STRING>",
  "[timeout]":"<INT>",
  "request":"<BINARY>",
  "[request_ts]":"",
  "[confirmation]":".",
  "[confirmation_ts]":"",
  "[response]":".",
  "[response_ts]":""
}
```

Is responded:

```json
{
  "ctype": "dpa",
  "type": "<STRING>",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "request": "<BINARY>",
  "[request_ts]": "<TIMESTAMP>",
  "[confirmation]": "<BINARY>",
  "[confirmation_ts]": "<TIMESTAMP>",
  "[response]": "<BINARY>",
  "[response_ts]": "<TIMESTAMP>",
  "status": "STATUS_NO_ERROR"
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
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "request": "<BINARY>",
  "[request_ts]": "",
  "[confirmation]": "",
  "[confirmation_ts]": "",
  "[response]": "",
  "[respons_ts]": ""
}
```

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "raw",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "request": "<BINARY>",
  "[request_ts]": "<TIMESTAMP>",
  "[confirmation]": "<BINARY>",
  "[confirmation_ts]": "<TIMESTAMP>",
  "[response]": "<BINARY>",
  "[response_ts]": "<TIMESTAMP>",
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
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "nadr": "<STRING>",
  "pnum": "<STRING>",
  "pcmd": "<STRING>",
  "[hwpid]": "<STRING>",
  "[rcode]": "",
  "[req_data]": "<BINARY>",
  "[request]": "",
  "[request_ts]": "",
  "[confirmation]": "",
  "[confirmation_ts]": "",
  "[response]": "",
  "[response_ts]": ""
}
```

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "raw-hdp",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "nadr": "<STRING>",
  "pnum": "<STRING>",
  "pcmd": "<STRING>",
  "[hwpid]": "STRING>",
  "[rcode]": "<BYTE>",
  "dpaval": "<BYTE>",
  "[res_data]": "<BINARY>",
  "[request]": "<BINARY>",
  "[request_ts]": "<TIMESTAMP>",
  "[confirmation]": "<BINARY>",
  "[confirmation_ts]": "<TIMESTAMP>",
  "[response]": "<BINARY>",
  "[response_ts]": "<TIMESTAMP>",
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
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "nadr": "<STRING>",
  "cmd": "read",
  "[hwpid]": "<STRING>",
  "[rcode]": "",
  "[request]": "",
  "[request_ts]": "",
  "[confirmation]": "",
  "[confirmation_ts]": "",
  "[response]": "",
  "[response_ts]": ""
}
```
 
JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "std-per-thermometer",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "nadr": "<STRING>",
  "cmd": "read",
  "[hwpid]": "<STRING>",
  "[rcode]": "<BYTE>",
  "dpaval": "<BYTE>",
  "temperature": "<FLOAT>",
  "[request]": "<BINARY>",
  "[request_ts]": "<TIMESTAMP>",
  "[confirmation]": "<BINARY>",
  "[confirmation_ts]": "<TIMESTAMP>",
  "[response]": "<BINARY>",
  "[response_ts]": "<TIMESTAMP>",
  "status": "<STRING>"
}

```
**cmd**
Is command string:
- read

**temperature**
Is the measured temperature value in Celsius degrees.

### std-per-ledg & std-per-ledr

It controls LEDG, LEDR

JsonDpaRequest:

```json
{
  "ctype": "dpa",
  "type": "std-per-ledg",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "nadr": "<STRING>",
  "cmd": "read",
  "[hwpid]": "<STRING>",
  "[rcode]": "",
  "[request]": "",
  "[request_ts]": "",
  "[confirmation]": "",
  "[confirmation_ts]": "",
  "[response]": "",
  "[response_ts]": ""
}  
```

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "std-per-ledg",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "nadr": "<STRING>",
  "cmd": "read",
  "[hwpid]": "<WORD>",
  "[rcode]": "<BYTE>",
  "dpaval": "<BYTE>",
  "[led_state]": "<STRING>",
  "[request]": "<BINARY>",
  "[request_ts]": "<TIMESTAMP>",
  "[confirmation]": "<BINARY>",
  "[confirmation_ts]": "<TIMESTAMP>",
  "[response]": "<BINARY>",
  "[response_ts]": "<TIMESTAMP>",
  "status": "<STRING>"
}
```

**type**
- std-per-ledg
- std-per-ledr

**cmd**
Is command string:
- off
- on
- get
- pulse

**led_state**
Is string with the led state:
- off
- on

### std-per-frc

Is for FRC commands. Not all features of FRC is implemented to JsonMessages

JsonDpaRequest:

```json
{
  "ctype": "dpa",
  "type": "std-per-frc",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "cmd": "<STRING>",
  "[hwpid]": "<STRING>",
  "[rcode]": "",
  "[frc_cmd]": "<STRING>",
  "[frc_type]": "<STRING>",
  "[frc_user]": "<INT>",
  "[user_data]": "<BINARY>",
  "[request]": "",
  "[request_ts]": "",
  "[confirmation]": "",
  "[confirmation_ts]": "",
  "[response]": "",
  "[response_ts]": ""
}
```

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "std-per-frc",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "cmd": "<STRING>",
  "[hwpid]": "<STRING>",
  "[rcode]": "<BYTE>",
  "dpaval": "<BYTE>",
  "[frc_cmd]": "<STRING>",
  "[frc_type]": "<STRING>",
  "[frc_user]": "<INT>",
  "frc_data": "<BINARY>",
  "[request]": "<BINARY>",
  "[request_ts]": "<TIMESTAMP>",
  "[confirmation]": "<BINARY>",
  "[confirmation_ts]": "<TIMESTAMP>",
  "[response]": "<BINARY>",
  "[response_ts]": "<TIMESTAMP>",
  "status": "<STRING>"
}
```

The message has to have predefined **frc_cmd** or the pair **frc_type** and **frc_user** 
for user-defined FRC commands. If defined **frc_cmd** the pair **frc_type** and **frc_user** 
in case are ignored and may be omitted.

**cmd**
Is command string:
- send
- extraresult
- send_selective
- set_params

**frc_cmd**
Is predefined FRC command:
- Prebonding
- UART_SPI_data
- AcknowledgedBroadcastBits
- Temperature
- AcknowledgedBroadcastBytes
- MemoryRead
- MemoryReadPlus1
- FrcResponseTime

**frc_type**
Is FRC type:

- get_bit2
- get_byte
- get_byte2

**frc_user**
Number defining user FRC. Starts from zero and it is added to user spans as defined in 
FRC [documentation](http://www.iqrf.org/DpaTechGuide/#10.9%20User%20FRC%20Codes).

**frc_data**
Returned data

### std_per_io

Is for IO messages. Just single I/O pin can be controlled for now. Not all features of 
IO is implemented to JsonMessages.

JsonDpaRequest:

```json
{
  "ctype": "dpa",
  "type": "std-per-io",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "nadr": "<STRING>",
  "cmd": "<STRING>",
  "[hwpid]": "<STRING>",
  "[rcode]": "",
  "port": "<STRING>",
  "bit": "<INT>",
  "[inp]": "<BOOL>",
  "[request]": "",
  "[request_ts]": "",
  "[confirmation]": "",
  "[confirmation_ts]": "",
  "[response]": "",
  "[response_ts]": ""
}
```

JsonDpaResponse:

```json
{
  "ctype": "dpa",
  "type": "std-per-io",
  "msgid": "<STRING>",
  "[timeout]": "<INT>",
  "nadr": "<STRING>",
  "cmd": "<STRING>",
  "[hwpid]": "<STRING>",
  "[rcode]": "<BYTE>",
  "dpaval": "<BYTE>",
  "port": "<STRING>",
  "bit": "<INT>",
  "[inp]": "<BOOL>",
  "[val]": "<BOOL>",
  "[request]": "<BINARY>",
  "[request_ts]": "<TIMESTAMP>",
  "[confirmation]": "<BINARY>",
  "[confirmation_ts]": "<TIMESTAMP>",
  "[response]": "<BINARY>",
  "[response_ts]": "<TIMESTAMP>",
  "status": "<STRING>"
}
```

**cmd**
Is command string:
- direction
- set
- get

**port**
It defines port:
- porta
- portb
- portc
- porte
- wpub
- wpue

**bit**
It defines bit 0-7

**inp**
If true it is input else output. It is used with command direction 

**val**
Holds pin state. It is used with command set and get


## Predefined standard device types

**Work in progress!**

### Standard Sensor

The examples bellow are still under discussions. They are rather with "real" values then formal description used in previous chapters. We plan to introduce a repository with standard sensor types and their combination in devices enlisted by producers. Lets consider repository (just for examples bellow - it may be precised later):

**Sensor types**

Sensor  | sid | Value Type | Min | Max | Units
--- | --- | --- | --- | --- | ---
thermometer | 1 | 2 Bytes |  -2,048 | +2,048 | Celsius
CO2 | 2 | 2 Bytes | 0 | 32,768 | ppm 
humidity | 0x80 | 1 Byte | 0 | 118 | % 
... | ... | ... | ... | ... | ... |


**Standard Devices**

Device | HWPID | Manufacturer 
--- | --- | ---
DD-CSE   | 0x0101 | Microrisc
PRO1 | 0x0201 | Protronix
... | ... | ... |

**Sensor Mapping** (relation table between the previous ones)

DEVICE | Bitmap Flag | Sensor | Name 
--- | --- | --- | ---
PRO1   | 1 | thermometer | Temperature1
PRO1   | 2 | CO2 | CO2_1
PRO1   | 4 | humidity | humidity1
... | ... | ... | ...


#### ENUM command

JsonDpaRequest:

```json
{
    "ctype": "dpa",
    "type": "std-sen",
    "nadr": "1",
    "cmd": "ENUM",
    "device": "PRO1"
}

```

JsonDpaResponse:

```json
{
    "ctype": "dpa",
    "type": "std-sen",
    "nadr": "0",
    "cmd": "ENUM",
    "device": "PRO1",
    "sensors": [
        {
            "type": "Temperature",
            "sid": 1
        },
        {
            "type": "CO2",
            "sid": 2
        },
        {
            "type": "Humidity",
            "sid": 128
        }
    ],
    "status": "NO_ERROR"
}

```

#### READ command

JsonDpaRequest:

```json
{
    "ctype": "dpa",
    "type": "std-sen",
    "nadr": "1",
    "cmd": "READ",
    "device": "PRO1",
    "sensors": [
        "Temperature1",
        "CO2_1",
        "Humidity1"
    ]
}

```

JsonDpaResponse:

```json
{
    "ctype": "dpa",
    "type": "std-sen",
    "nadr": "1",
    "cmd": "READ",
    "device": "PRO1",
    "sensors": [
        {
            "name": "Temperature1",
            "value": 3718.8125
        },
        {
            "name": "CO2_1",
            "value": 525.0
        },
        {
            "name": "Humidity1",
            "value": 40.0
        }
    ],
    "status": "ERROR_DATA_LEN"
}

```

#### READT command

JsonDpaRequest:

```json
{
    "ctype": "dpa",
    "type": "std-sen",
    "nadr": "1",
    "cmd": "READT",
    "device": "PRO1",
    "sensors": [
        "Temperature1",
        "CO2_1",
        "Humidity1"
    ]
}

```

JsonDpaResponse:

```json
{
    "ctype": "dpa",
    "type": "std-sen",
    "nadr": "1",
    "cmd": "READ",
    "device": "PRO1",
    "sensors": [
        {
            "type": "Temperature",
            "name": "Temperature1",
            "value": 22.375,
            "units": "Celsius"
        },
        {
            "type": "CO2",
            "name": "CO2_1",
            "value": 50000.0,
            "units": "ppm"
        },
        {
            "type": "Humidity",
            "name": "Humidity1",
            "value": 25.0,
            "units": "%"
        }
    ],
    "status": "NO_ERROR"
}

```

to be continued ...