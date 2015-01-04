## SharpServer Design Notes

### Protocol
RESTful Message Queue
Authentication - Certificate or Message-Based Authentication Keys

SharpStations will poll and write messages to queues.
'stream' can be added to any request to keep connection open and stream messages (and keepalives) across the HTTP connection.  

    https://sharpserver/messages/[deviceClass]
    https://sharpserver/messages/[deviceClass]/[messageClass]
    https://sharpserver/messages/[deviceId]
    https://sharpserver/messages/[deviceId]/stream
    https://sharpserver/messages/[deviceId]/[messageClass]
    https://sharpserver/messages/[deviceId]/[messageClass]/stream
     - GET - SharpStation, SharpUI
     - PUT - SharpStation, SharpUI

SharpStations will read configs from SharpServer.  An entire config can be read, or individual config elements.  SharpUI can read and write config elements.  

    https://sharpserver/config/[deviceId]
    https://sharpserver/config/[deviceId]/[configElement]
     - GET - SharpStation, SharpUI
     - POST - SharpStation
     - PUT - SharpStation 

Registered devices can be enumerated.  

    https://sharpserver/devices/
    https://sharpserver/devices/[deviceClass]
    https://sharpserver/devices/[premises]
    https://sharpserver/devices/[premises]/[deviceClass]

Authentication will be done with a key, which can be rolled by a sharpstation or sharpui at any time:

    https://sharpserver/key/roll

