# Planning V3
We are planning v3! Here are the ideas we have, and some of the changes API breakage we may have to do to support it.

## Interfacing
Some of the structs like Track would be better to be defined as an interface.
It allows to be replaced with parts coming from another packages, for example, pion/mediadevices creates local Track which outputs media stream from camera/microphone/screen-capture devices.
Possible structs are:
- `Track` (interface design will be discussed at https://github.com/pion/webrtc/issues/1025)
- (please add here)