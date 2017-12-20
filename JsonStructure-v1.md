# JSON STRUCTURE

*This document is draft under construction*

It is description of JSON messages used for communication with IQRF daemon.

## Data types

Used data types follows generic [JSON](http://json.org/) syntax. The only speciality is coding 
of numbers in hexadecimal representation. JSON doesn't support hexadecimal so the data has to 
be presented as strings with variable length depending on passed type. The strings can contain 
the only characters **[0-9,a-f,A-F]** (case insensitive) and separators as declared bellow.

These names of the data types are used:

- **INT** integer value
- **BOOL** boolean value
- **FLOAT** float value 
- **STRING** generic string value
- **BYTE** Byte value coded as max. 2 hexadecimal characters, e.g `"1f"` (coded as JSON string)
- **WORD** Word (16 bits) value coded as max. 4 hexadecimal characters, e.g `"a41f"` (coded as JSON string)
- **BINARY** binary data coded as a variable number of 2 character pairs separated by dot 
or space, e.g. `"00.00.06.03.ff.ff"` is equivalent to `"00 00 06 03 ff ff"` (coded as JSON string)
- **TIMESTAMP** YYYY-MM-DDTHH:MM:SS.MS  e.g. `"2017-12-20T20:21:05.123"` (coded as JSON string)

Complex data types:

- **[TYPE]** means the JSON array of "TYPE"
- **{}** generic JSON object

## Message declarations

The messages consists prom parameters declared as:
`"parameter": "<data-type>"` where `data-type` is specified by previous chapter.

Example of a message declaration:

```json
{
  "ctype": "<STRING>",
  "type": "<STRING>",
  "node": "<STRING>",
  "pnum": "<STRING>",
  "[hwpid]": "<STRING>",
  "value": "<FLOAT>",
  "flag": "<BOOL>",
  "data": "<BINARY>",
}
```

The parameters can be mandatory or optional. If the parameter is optional in the message 
declaration it is wrapped by `[]` brackets - `[hwpid]` declared above. 

Valid message instance of the declaration above:

```json
{
  "ctype": "dpa",
  "type": "something",
  "node": "01",
  "pnum": "0a",
  "hwpid": "ffff",
  "value": 25.1,
  "flag": true,
  "data": "00.00.06.03.ff.ff",
}
```

`hwpid` is there, but can be ommitted as it is optional.

Note there is a little trick to satisfy embedded JSON format syntax check of MarkDown used 
in this document. Compare declaration: `"timeout": "<INT>"` and the instance: `"timeout": 1`. 
Value 1 is JSON number, so it is not quoted by `""` but we use `"<INT>"` in the declaration.

## Categories

The messages are divided into categories. Every category has assigned dedicated message parser. 
The daemon supports flexible configuration so it is possible to register other user specific 
categories together with appropriate parser component.

The only common mandatory parameter is

- `"ctype": "<STRING>"`
It defines the category itself and the daemon uses it to select matching parser component.

### dpa
See detailed description of the category at:
[JsonStructureDpa-v1](https://github.com/iqrfsdk/iqrf-daemon/wiki/JsonStructureDpa-v1)

See examples of the category at:
[JsonStructureDpa-Examples](https://github.com/iqrfsdk/iot-starter-kit/tree/master/workshop/json-messages)

### sched
See detailed description of the category at:
[JsonStructureSched-v1](https://github.com/iqrfsdk/iqrf-daemon/wiki/JsonStructureSched-v1)

### conf
See detailed description of the category at:
[JsonStructureConf-v1](https://github.com/iqrfsdk/iqrf-daemon/wiki/JsonStructureConf-v1)

### stat
See detailed description of the category at:
[JsonStructureStat-v1](https://github.com/iqrfsdk/iqrf-daemon/wiki/JsonStructureStat-v1)
