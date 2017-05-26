# JSON STRUCTURE for Scheduler

*This document is draft under construction*

This message category is used to schedule tasks.

The messages of this category are generally called **JsonSchedulerMessage** and can be 
referred as:

- **JsonSchedulerRequest** if sent from a sender to the daemon.
- **JsonSchedulerResponse** if sent from the daemon to the sender as the direct reply 
to the JsonShedulerRequest.

## Common parameters

The parameters described in this chapter are common and used in more message types. 
The parameters special for a particular message type are described in following chapters.

- `"ctype": "<STRING>"`
 defines the category. It has to be `sched` 

- `"type": "<STRING>"` 
 is a type of the JsonSchedulerMessage and it is the key identification of an expected 
 structure of the rest of the message. If received as a JsonSchedulerRequest the daemon 
 passes the message to a parser component configured for the receiving channel to get 
 the JsonSchedulerRequest to be processed by the daemon. If sent from the daemon as a 
 JsonSchedulerResponse it plays the same role for the addressee of the message.

- `"msgid": "<STRING>"`
 is the message identification unique for a sender. If used in JsonSchedulerMessage, it 
 is repated in the counterpart. Then it can be used by the sender to match outgoing and 
 incoming messages.

- `"service": "<STRING>"`
 is the identification of configured running service.

- `"task": "<STRING>|<JSON>"`
 is the content of a task. It can be both in STRING or JSON form.

- `"taskid": "<INT>"`
 is the unique identification scheduled task. It is used in JsonSchedulerResponse. 
 It can be used to refer scheduled tasks later.

- `"status": "<STRING>"`
 is a string with textual form of response code returned by a JsonSchedulerResponse. 
 Possible values are described in dedicated chapter.

## Status codes

The response code is passed by `"rcode": <WORD>` as a number or by `"status": <STRING>` 
in the textual representation. The textual form comes from DPA.h declarations with some 
additions:

| NUMBER | STRING | Comment |
| --- | --- | --- |
| 0 | STATUS_NO_ERROR | |
| 1 | ERROR_TIME_FORMAT | invalid time format |
| 2 | ERROR_MISSING_SERVICE | missing service instance |
| 3 | ERROR_JSON_PARSER | cannot parse incoming message |

## Scheduler types

### add_task

Add task by Cron pattern

JsonSchedulerRequest:

```json
{
  "ctype": "sched",
  "type": "add-task",
  "msgid": "<STRING>",
  "time_pattern": "<STRING>",
  "service": "<STRING>",
  "task": "<STRING>|<JSON>"
}
```

JsonSchedulerResponse:

```json
{
  "ctype": "sched",
  "type": "add-task",
  "msgid": "<STRING>",
  "service": "<STRING>",
  "taskid": "<INT>",
  "status": "<STRING>"
}
```

### add_task_periodic

Add task by period

JsonSchedulerRequest:

```json
{
  "ctype": "sched",
  "type": "add-task-periodic",
  "msgid": "<STRING>",
  "time_period": "<INT>",
  "service": "<STRING>",
  "task": "<STRING>|<JSON>"
}
```

JsonSchedulerResponse:

```json
{
  "ctype": "sched",
  "type": "add-task-periodic",
  "msgid": "<STRING>",
  "time_period": "<INT>",
  "service": "<STRING>",
  "taskid": "<INT>",
  "status": "<STRING>"
}
```

### list_tasks

List of scheduled tasks according to the service

JsonSchedulerRequest:

```json
{
  "ctype": "sched",
  "type": "list-tasks",
  "msgid": "<STRING>",
  "service": "<STRING>",
}
```

JsonSchedulerResponse:

```json
{
  "ctype": "sched",
  "type": "list-tasks",
  "msgid": "<STRING>",
  "service": "<STRING>",
  "list": ["<INT>"],
  "status": "<STRING>"
}
```

### get_task

Get one task content by the taskid

JsonSchedulerRequest:

```json
{
  "ctype": "sched",
  "type": "get-task",
  "msgid": "<STRING>",
  "taskid": "<INT>"
}
```

JsonSchedulerResponse:

```json
{
  "ctype": "sched",
  "type": "get-task",
  "msgid": "<STRING>",
  "taskid": "<INT>",
  "task": "<STRING>|<JSON>",
  "status": "<STRING>"
}
```

### remove_task

Remove one scheduled task by the taskid

JsonSchedulerRequest:

```json
{
  "ctype": "sched",
  "type": "remove-task",
  "msgid": "<STRING>",
  "taskid": "<INT>"
}
```

JsonSchedulerResponse:

```json
{
  "ctype": "sched",
  "type": "remove-task",
  "msgid": "<STRING>",
  "taskid": "<INT>",
  "status": "<STRING>"
}
```

### remove_tasks_all

Remove all scheduled tasks according the service

JsonSchedulerRequest:

```json
{
  "ctype": "sched",
  "type": "remove-tasks-all",
  "msgid": "<STRING>",
  "service": "<STRING>"
}
```

JsonSchedulerResponse:

```json
{
  "ctype": "sched",
  "type": "remove-tasks-all",
  "msgid": "<STRING>",
  "service": "<STRING>",
  "taskid_list": ["<INT>"],
  "status": "<STRING>"
}
```
