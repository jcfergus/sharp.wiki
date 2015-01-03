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

    https://sharpserver/config/[deviceid]
     - GET - SharpStation, SharpUI
     - POST - SharpStation
     - PUT - SharpStation 

    https://sharpserver/config/[deviceid]/[configElement]
     - GET - SharpStation only
     - PUT - SharpUI only
