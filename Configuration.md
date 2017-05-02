# CONFIGURATION

It is description of the configuration for main components of IQRF daemon.

There are following component files:

- config.json
- TracerFile.json 
- IqrfInterface.json
- BaseService.json
- UdpMessaging.json
- MqttMessaging.json
- MqMessaging.json
- JsonSerializer.json
- SimpleSerializer.json
- Scheduler.json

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

  /* Main configuration components that can be either enabled or disabled */
  "Components": [
    {
      /* Configure file for daemon logging */
      "ComponentName": "TracerFile",
      "Enabled":  true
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
      /* Configure scheduler tasks */
      "ComponentName": "Scheduler",
      "Enabled":  true
    },
    {
      /* Configure parameters for Simple parser */
      "ComponentName": "SimpleSerializer",
      "Enabled":  true
    },
    {
      /* Configure parameters for JSON parser */
      "ComponentName": "JsonSerializer",
      "Enabled":  true
    },
    {
      /* Configure parameters for Basic service */
      "ComponentName": "BaseService",
      "Enabled": true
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
  /* logging level - dbg/inf/err */
  "VerbosityLevel": "dbg"
}
```

## Communication Interface to IQRF network : IqrfInterface.json

```bash
cat IqrfInterface.json
{
  /* Configure SPI(/dev/spidevX.Y) or CDC interface (/dev/ttyACMZ); 
     select X,Y or Z according to your system */
  "IqrfInterface": "/dev/spidev2.0"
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
        "SimpleSerializer",
        "JsonSerializer"
      ],
      "Properties": {
      }
    },
    {
      "Name": "BaseServiceForMQTT1",
      "Messaging": "MqttMessaging1",
      "Serializers": [
        "JsonSerializer"
      ],
      "Properties": {
      }
    },
    {
      "Name": "BaseServiceForMQTT2",
      "Messaging": "MqttMessaging2",
      "Serializers": [
        "JsonSerializer"
      ],
      "Properties": {
      }
    }
  ]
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
        "RemotePort": 55000,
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
        "MaxReconnect": 64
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
        /* Pipe end to listen to */
        "LocalMqName": "iqrf-daemon-110",
        /* Pipe end to write to */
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
        "TODO": "todo"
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
        "TODO": "todo"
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
      /* CRON format */
      "time": "*/5 1 * * * * *",
      /* Service name to register for DPA response to be sent - must match one instance name 
         in BaseService.json definition */
      "service": "BaseServiceForMQTT1",
      /* DPA request in supported JSON format */
      "message": {
        "type": "std-per-ledg",
        "nadr": 1,
        "cmd": "PULSE",
        "hwpid": "ffff",
        "timeout": 200,
        "msgid": "",
        "request": ".",
        "request-ts": "",
        "response": ".",
        "response-ts": "",
        "confirmation": ".",
        "confirmation-ts": ""
      }
    },
    {
      "time": "*/5 1 * * * * *",
      "service": "BaseServiceForMQTT1",
      "message": {
        "type": "raw",
        "request": "01.00.06.03.ff.ff"
      }
    },
    {
      "time": "*/5 * * * * * *",
      "service": "BaseServiceForMQTT1",
      "message": {
        "type": "raw-hdp",
        "nadr": 1,
        "pnum": "06",
        "pcmd": "03"
      }
    }
  ]
}
```
