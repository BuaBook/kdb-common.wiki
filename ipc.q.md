# Inter-Process Communication Library

This library provides connection management and tracking when communicating with other kdb+ processes.

Note that this library uses the `.log.debug|info|warn|error` log functions. For improved log information and to suppress debug logging from the console, you can use the [log](https://github.com/BuaBook/kdb-common/wiki/log.q) library.

## Outbound Connection Tracking

By using the included `.ipc.connect*` and `.ipc.disconnect` functions, all successful connections will be logged in the `.ipc.outbound` table.

### Example

```q
q) .ipc.connect 12345
Attempting to connect to 12345 (timeout 5000 ms)
Successfully connected to 12345 on handle 480
480i

q) .ipc.outbound
handle| targetHostPort connectTime
------| --------------------------------------------
480   | ::12345        2017.03.31D10:16:31.440579000
```

## Inbound Connection Tracking

Inbound connection tracking is optional and can be configured by changing the `.ipc.cfg.enableInboundConnTracking` boolean.

If enabled, the [Event Management library](https://github.com/BuaBook/kdb-common/wiki/event.q) will be loaded to allow it to listen to inbound port open and close events.

All inbound connections will be stored in `.ipc.inbound`.

### Example

```q
Notifying listeners of event [ Event: port.open ] [ Args: 296i ]
New inbound connection on handle 296 [ IP Address: 127.0.0.1 ] [ User: jasra_000 ]

q) .ipc.inbound
handle| sourceIp  user      connectTime
------| -------------------------------------------------
296   | 127.0.0.1 jasra_000 2017.03.31D10:18:57.534301000
```

```q
Notifying listeners of event [ Event: port.close ] [ Args: 296i ]
Inbound connection on handle 296 closed [ IP Address: 127.0.0.1 ] [ User: jasra_000 ]

q) .ipc.inbound
handle| sourceIp user connectTime
------| -------------------------
```