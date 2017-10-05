# CONFIGURATION

It is description of the configuration for main components of IQRF daemon.
Configuraton can be done via IQRF daemon [webapp](https://github.com/iqrfsdk/iqrf-daemon-webapp).

There are following component files:

- config.json
- BaseService.json
- IqrfInterface.json
- UdpMessaging.json
- MqttMessaging.json
- MqMessaging.json
- JsonSerializer.json
- SimpleSerializer.json
- Scheduler.json
- TracerFile.json
- iqrfapp.json 

*Comments below are not part of the JSON files, they were added only for documentation 
purposes on the wiki page*

## Main configuration file : config.json

Each component mentioned in config.json has its own configuration file in the format
"ComponentName".json. Detailed description of each component is given in separate 
chapter.

```bash
$ cat config.json
{
  /* Configuration version */
  "Configuration": "v0.0",

  /* Folder where the configuration files are located */
  "ConfigurationDir": "/etc/iqrf-daemon",
  
  /* Period for the heart beat of daemon, if missed daemon exits and is run 
     again by systemd service */
  "WatchDogTimeoutMilis": 10000,

  /* Mode of Dpa message processing: operational | service | forwarding
     operational - normal Dpa messages processing
     service - exclusive access from IDE via UdpMessaging if configured
     forwarding - all Dpa messaging is forwarded to IDE via UdpMessaging if configured*/
  "Mode": "operational",

  /* Main configuration components that can be either enabled or disabled */
  "Components": [
    {
      /* Configure parameters for Basic service */
      "ComponentName": "BaseService",
      "Enabled": true
    },
    {
      /* Configure interface (SPI, CDC) to IQRF network */
      "ComponentName": "IqrfInterface",
      "Enabled":  true
    },
    {
      /* Configure UDP parameters */
      "ComponentName": "UdpMessaging",
      "Enabled":  true
    },
    {
      /* Configure MQTT parameters */
      "ComponentName": "MqttMessaging",
      "Enabled":  true
    },
    {
      /* Configure MQ parameters */
      "ComponentName": "MqMessaging",
      "Enabled":  true
    },
    {
      /* Configure parameters for JSON parser */
      "ComponentName": "JsonSerializer",
      "Enabled":  true
    },
    {
      /* Configure parameters for Simple parser */
      "ComponentName": "SimpleSerializer",
      "Enabled":  true
    },
    {
      /* Configure scheduler tasks */
      "ComponentName": "Scheduler",
      "Enabled":  true
    },
    {
      /* Configure file for daemon logging */
      "ComponentName": "TracerFile",
      "Enabled":  true
    }
  ]
}
```
## Basic service definition : BaseService.json

```bash
$ cat BaseService.json
{
  /* Implemented interface by a service */
  "Implements": "IService",
  /* Number of service instances */
  "Instances": [
    {
      /* Service name of a particular instance */
      "Name": "BaseServiceForMQ",
      /* Messaging of a particular instance */
      "Messaging": "MqMessaging",
      /* Used serializers for a particular instance */
      "Serializers": [
        "JsonSerializer",
        "SimpleSerializer"
      ],
      "Properties": {
        /* Async messages will be propagated to this channel instance*/
        "AsyncDpaMessage": true
      }
    },
    {
      "Name": "BaseServiceForMQTT1",
      "Messaging": "MqttMessaging1",
      "Serializers": [
        "JsonSerializer"
      ],
      "Properties": {
        /* Async messages will be propagated to this channel instance*/
        "AsyncDpaMessage": true
      }
    },
    {
      "Name": "BaseServiceForMQTT2",
      "Messaging": "MqttMessaging2",
      "Serializers": [
        "JsonSerializer"
      ],
      "Properties": {
        /* Async messages will NOT be propagated to this channel instance*/
        "AsyncDpaMessage": false
      }
    }
  ]
}
```

## Communication Interface to IQRF network : IqrfInterface.json

```bash
cat IqrfInterface.json
{
  /* Configure SPI(/dev/spidevX.Y) or CDC interface (/dev/ttyACMZ); 
     select X,Y or Z according to your system */
  "IqrfInterface": "/dev/spidev2.0",
  /* Default timeout for any DPA transaction */
  "DpaHandlerTimeout": 500
}
```

## UDP channel : UdpMessaging.json

```bash
$ cat UdpMessaging.json
{
  /* Implemented interface by a channel */
  "Implements": "IMessaging",
  /* Number of a particular channel instances */
  "Instances": [
    {
      /* Channel instance name */
      "Name": "UdpMessaging",
      /* Channel instance enablement */
      "Enabled": true,
      /* Channel instance properties */
      "Properties": {
        /* Daemon UDP port to write to - keep it default for IQRF IDE */
        "RemotePort": 55000,
        /* Daemon UDP port to listen to - keep it default for IQRF IDE */
        "LocalPort": 55300
      }
    }
  ]
}
```

## MQTT channel : MqttMessaging.json

```bash
$ cat MqttMessaging.json
{
  /* Implemented interface by a channel */
  "Implements": "IMessaging",
  /* Number of a particular channel instances */
  "Instances": [
    {
      /* Channel instance name */
      "Name": "MqttMessaging1",
      /* Channel instance enablement */
      "Enabled": true,
      /* Channel instance properties */
      "Properties": {
        "BrokerAddr": "tcp://127.0.0.1:1883",
        "ClientId": "IqrfDpaMessaging1",
        "Persistence": 1,
        "Qos": 1,
        "TopicRequest": "Iqrf/DpaRequest",
        "TopicResponse": "Iqrf/DpaResponse",
        "User": "",
        "Password": "",
        "EnabledSSL": false,
        "KeepAliveInterval": 20,
        "ConnectTimeout": 5,
        "MinReconnect": 1,
        "MaxReconnect": 64,
        "TrustStore": "server-ca.crt",
        "KeyStore": "client.pem",
        "PrivateKey": "client-privatekey.pem",
        "PrivateKeyPassword": "",
        "EnabledCipherSuites": "",
        "EnableServerCertAuth": true
      }
    },
    {
      /* Channel instance name */
      "Name": "MqttMessaging2",
      /* Channel instance enablement */
      "Enabled": false,
      /* Channel instance properties */
      "Properties": {
        "BrokerAddr": "tcp://iot.eclipse.org:1883",
        "ClientId": "IqrfDpaMessaging2",
        "Persistence": 1,
        "Qos": 1,
        "TopicRequest": "Iqrf/DpaRequest",
        "TopicResponse": "Iqrf/DpaResponse",
        "User": "",
        "Password": "",
        "EnabledSSL": false,
        "KeepAliveInterval": 20,
        "ConnectTimeout": 5,
        "MinReconnect": 1,
        "MaxReconnect": 64,
        "TrustStore": "server-ca.crt",
        "KeyStore": "client.pem",
        "PrivateKey": "client-privatekey.pem",
        "PrivateKeyPassword": "",
        "EnabledCipherSuites": "",
        "EnableServerCertAuth": true
      }
    }
  ]
}
```

## MQ channel : MqMessaging.json

```bash
$ cat MqMessaging.json
{
  /* Implemented interface by a channel */
  "Implements": "IMessaging",
  /* Number of a particular channel instances */
  "Instances": [
    {
      /* Channel instance name */
      "Name": "MqMessaging",
      /* Channel instance enablement */
      "Enabled": true,
      /* Channel instance properties */
      "Properties": {
        /* Daemon pipe end to listen to - keep it default for iqrfapp */
        "LocalMqName": "iqrf-daemon-110",
        /* Daemon pipe end to write to - keep it default for iqrfapp */
        "RemoteMqName": "iqrf-daemon-100"
      }
    }
  ]
}
```

## JSON parser : JsonSerializer.json 

```bash
$ cat JsonSerializer.json
{
  /* Implemented interface by a parser */
  "Implements": "ISerializer",
  /* Number of a particular parser instances */
  "Instances": [
    {
      /* Parser instance name */
      "Name": "JsonSerializer",
      "Properties": {
      }
    }
  ]
} 
```

## Simple parser : SimpleSerializer.json 

```bash
$ cat SimpleSerializer.json
{
  /* Implemented interface by a parser */
  "Implements": "ISerializer",
  /* Number of a particular parser instances */
  "Instances": [
    {
      /* Parser instance name */
      "Name": "SimpleSerializer",
      "Properties": {
      }
    }
  ]
} 
```

## Scheduler : Scheduler.json

```bash
$ cat Scheduler.json
{
  /* Definition of regular tasks to be executed - option 1 */
  "Tasks": [],

  /* Definition of regular tasks to be executed - option 2 */
  "TasksJson": [
    {
      /*        CRON format

                * * * * * * *
                | | | | | | | 
                | | | | | | +-- Year              (range: 1900-3000)
                | | | | | +---- Day of the Week   (range: 1-7, 1 standing for Monday)
                | | | | +------ Month of the Year (range: 1-12)
                | | | +-------- Day of the Month  (range: 1-31)
                | | +---------- Hour              (range: 0-23)
                | +------------ Minute            (range: 0-59)
                +-------------- Second            (range: 0-59)
      */
      "time": "*/5 1 * * * * *",
      /* Service name to register for DPA response to be sent - must match one instance name 
         in BaseService.json definition */
      "service": "BaseServiceForMQTT1",
      /* DPA request in supported JSON format 
         https://github.com/iqrfsdk/iqrf-daemon/wiki/JsonStructureDpa-v1
      */
      "message": {
        "ctype":"dpa",
        "type":"raw",
        "msgid":"1",
        "timeout":1000,
        "request":"01.00.06.03.ff.ff",
        "request_ts":"",
        "confirmation":".",
        "confirmation_ts":"",
        "response":".",
        "response_ts":""
      }
    },
    {
      "time": "*/5 * * * * * *",
      "service": "BaseServiceForMQTT1",
      "message": {
        "ctype":"dpa",
        "type":"raw-hdp",
        "msgid":"1",
        "timeout":1000,
        /* Written in HEX format */
        "nadr":"01",
        "pnum":"06",
        "pcmd":"03",
        "hwpid":"ffff",
        "req_data":"",
        "request":".",
        "request_ts":"",
        "confirmation":".",
        "confirmation_ts":"",
        "response":".",
        "response_ts":""
      }
    }
  ]
}
```

## Logger file : TracerFile.json

```bash
cat TracerFile.json
{
  /* Configure logger file path and name if "" stdout is used */
  "TraceFileName": "/var/log/iqrf-daemon.log",
  /* Configure file size if <=0 default size 10MB is used */
  "TraceFileSize": 0,
  /* logging level - dbg/inf/war/err */
  "VerbosityLevel": "dbg"
}
```

## IQRF app : iqrfapp.json

```bash
cat iqrfapp.json
{
  /* IQRF app pipe end to listen to - keep it default for IQRF daemon */
  "LocalMqName": "iqrf-daemon-100",
  /* IQRF app pipe end to write to - keep it default for IQRF daemon */
  "RemoteMqName": "iqrf-daemon-110",
  /* Default timeout of iqrfapp to wait for message reception */
  "DefaultTimeout": 5000
}
```
