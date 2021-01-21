## Pion

Enable debug messages by setting system env vars.
```
PION_LOG_TRACE=all go run xxx.go
```
If TRACE enabled, it will show the trace,debug ... logs.

If DEBUG enabled, it will show debug, warn ... logs.

see `pkg/logging/scoped.go` for more details.


PION_LOG_TRACE=ice PION_LOG_DEBUG=pc,dtls PIONS_LOG_INFO=all

That will do

trace: ice  
debug: pc dtls  
info: everything else!  

## WebRTC stats

> The WebRTC API has a vast array of statistics available, covering the entire breadth of the WebRTC connectivity system, from sender to receiver and peer to peer. 

[WebRTC Statistics API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_Statistics_API)