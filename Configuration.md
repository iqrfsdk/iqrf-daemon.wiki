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

*Comments below are not part of the JSON files, they were added only for documentation purposes 
on the wiki page*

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
  
  /* Period for the heart beat of daemon, if missed daemon exits and is run again by systemd service */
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
  /* Configure logger file path and name */
  "TraceFileName": "/var/log/iqrf-daemon.log",
  /* Configure file size */
  "TraceFileSize": 0
}
```
