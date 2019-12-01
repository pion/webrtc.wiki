# Big Ideas

`Big Ideas` is a list generated from conversations in the Pion community. The only limit to these ideas is that they must help people building RTC projects. They don't have to involve any existing Pion projects, and don't have to be software related at all.

Some of these are rough ideas and still require a lot of thought, others just require an owner. If you are looking to get involved this could be a great place to start! If you put some initial effort into an idea, you might find lots of other people that want to get involved also.

We want to add everyone's ideas, please join [Slack](https://pion.ly/slack) and share with us. We would love to have you!

### GetUserMedia in Go
Currently we expect users to capture and encode media themselves using GStreamer, ffmpeg or another media library. We should provide portable APIs so users can call `getUserMedia` in their Go code. We should continue to provide flexibility so users can share pre-recorded content. Many users are re-streaming content (RTMP -> WebRTC) or serving files from the disk.

### WebRTC on Embedded Devices
There is a large demand for embedded/IoT devices. People want something that is easy to build, and has a very small footprint. We need to make `Pion WebRTC` work with [TinyGo](https://github.com/tinygo-org/tinygo) and document/explain how to easily use it. This could open up an entire market of devices that communicate inside the same LAN.

### Autoscaling/Distributed SFU
WebRTC needs to be easier at scale. We need to make it possible for Open Source/small companies to deploy/run WebRTC. This is being solved by [ion](https://github.com/pion/ion). We need to do a better job of publishing/supporting the developers who are working on it.

### Improve WebRTC Standards
WebRTC doesn't work for all Pion users yet. We have added some proprietary extensions, we should work on upstreaming these changes.
* Restrict candidate gathering to only some interfaces/port ranges
* allow addIceCandidate before setRemoteDescription
* More control over latency/loss tradeoffs. User should be able to choose how much loss they are willing to tolerate.
* setCodecPreference doesn't work everywhere yet
* Remove provisional offer/answers
* Push back on APIs that aren't portable (dispatching off of input data types) 


