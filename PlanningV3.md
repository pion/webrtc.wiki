The Pion WebRTC Media API grew organically and is now hampered by some design flaws.  These design flaws either cause users to write
boilerplate code, or in some cases prevent people from even building their applications.

This document attempts to address those issues.


### Adding Comments
I encourage everyone to comment on this page! When adding comments add them in italics and include your GitHub username
*I believe this API can be improved by doing X -- Sean-Der*

# New Media API Requirements
### API should allowing sending raw media (H264, Opus, VP8)

### API should allow sending RTP Packets

### API should allow us to write media code that works in both native and WASM

### API should provide easy Congestion Control and JitterBuffer that is useful by default, but easily modified
We should provide a pleasant experience by default, but not allow users to make easy mistakes. The MediaEngine API allowed
users to build things that would work during development, but fail in production. We should be careful to not make the same mistake.

### Congestion Control and JitterBuffer should live in its own package
* Users should be able to easily experiment. We are coding with lots of assumptions, we should allow users to modify things easily.
* Users should be able to easily modify. We want to encourage outside contributions.
* Users should be able to use it outside of WebRTC. If users are trying to do non-WebRTC RTP Traffic we should support that
* Users should be able to learn from our work. There is no easy JitterBuffer people can read today, we should have something that people can learn from.

### API should not make user handle SSRC/PayloadType values
Users don't realize things will break until it is too late. Because things work with
Chromium people delete the MediaEngine interaction code. In general it is a really painful dev experience.

### API should allow users to easily send/receive RTCP messages
While not a common use case, Pion has proved invaluable to me when debugging/reverse-engineering WebRTC clients.
I was able to send libwebrtc arbitrary packets and figure how a undocumented feature worked.

### API should deal in time/duration and abstract away SampleRate
`media.Sample` is confusing. Users shouldn't have to understand the sample-rates of Video vs Audio.

# API Design

### Add `JitterBuffer` to RTP package
A JitterBuffer is in charge of two task
* Re-ordering and adding delay+sending retransmission requests
* Responding to retransmission requests
* Synchronizing multiple streams is left up to the JitterBuffer. If you want to synchronize two JitterBuffers they can share state via their constructors

JitterBuffer will be an interface, and we will provide multiple implementations
(Static, Dynamic) and allow users to pass their own

```
// We will have multiple JitterBuffer implementations, and also allow users to pass in their own
type JitterBuffer interface{}

type JitterBufferStatic struct {}

type JitterBufferDynamic struct {}

// We could also have codec specific JitterBuffers that understand the bitstream they operate on
type JitterBufferH264 struct {}
```

### Add `CongestionController` to RTP Package
A CongestionController is in charge of two tasks.
* Firing callbacks that request bitrate changes for an OutboundStream
* Generating RTCP messages needed for an InboundStream



```
// We will have multiple CongestionController implementations, and also allow users to pass in their own
type CongestionController interface{}

// https://tools.ietf.org/id/draft-alvestrand-rmcat-remb-03.html
type CongestionControllerREMB interface {}

// https://tools.ietf.org/html/draft-ietf-rmcat-nada-09
type CongestionControllerNADA interface {}

// https://tools.ietf.org/html/draft-holmer-rmcat-transport-wide-cc-extensions-00
type CongestionControllerTransportCC interface {}
```


### Add `Session` to RTP Package

Session struct contains all the state needed for sending/receiving multiple RTP streams.

Session also allows users to set a global Congestion Control implementation.

The JitterBuffer is set per OutboundStream/InboundStream. Audio/Video usually requires different
behaviors/settings so we want to to support that.

These will be pluggable, by default the Session has nothing set and will just pass things through.


```
type StreamInfo struct {
  SSRC        uint32
  PayloadType uint8
}

type Session struct {}

func NewSession(CongestionController) { }
func (s *Session) CreateInboundStream(JitterBuffer, StreamInfo) InboundStream {}
func (s *Session) CreateOutboundStream(JitterBuffer, StreamInfo) OutboundStream {}
func (s *Session) Stats() {}
func (s *Session) InboundStreams() {}
func (s *Session) OutboundStreams() {}

type InboundStream struct {}
func (r *InboundStream) Read(b []byte) (n int, err error)
func (r *InboundStream) Close() (err error)


type OutboundStream struct {}
type Sample struct {
	Data    []byte
	Duration time.Duration
}

func (s *OutboundStream) Write(b []byte) (n int, err error)
func (s *sOutboundStream) WriteSample(s Sample) (err error)
```

*`InboundStream` and `OutboundStream` would be better to be interfaces, so that actual implementation can have any logic including JitterBuffer. @at-wat*
```go
type InboundStream interface {
	Read(b []byte) (n int, err error)
	Close() (err error)
}
type OutboundStream interface {
	Write(b []byte) (n int, err error)
	WriteSample(s Sample) (err error)
}
func NewJitterBufferedInboundStream(...) InboundStream {}
func NewCongestionControlledOutboundStream(...) OutboundStream {}
```

### Remove `MediaEngine` from `pion/webrtc` and have user supply supported codecs to `SettingEngine`
By default we will support all codecs. But users can call `SettingEngine.SetSupportedCodecs()`

### User can set `CongestionController` on `SettingEngine`

### User can set `JitterBuffer` per `RtpSender` or `RtpReceiver`

### Make `Track` an interface
Then users can call `getUserMedia` from `pion/mediadevices`. In Go mode it will use the native APIs, but in WASM mode it
will call browser APIs.

We will also provide a native API where the user creates a Track for the given Codec. They don't have to take into account anything else.

I am not sure how to design this yet, but a track in some cases can only be used once (if you are doing Congestion Control). But in other cases
like streaming a file off the disk you will send the same packets to everyone. Maybe a `TrackSingleSource` and `TrackMultipleSource`?

The following is from @at-wat
```
type Track interface {
  ID() string
}
type LocalTrack interface {
  Track
  ReadRTP() (*rtp.Packet, error)
  ...
}
type RemoteTrack interface {
  Track
  WriteRTP(*rtp.Packet) error
  ...
}
type RTPSender interface {
  ReplaceTrack(LocalTrack) error
}
type RTPReceiver interface {
  ReplaceTrack(RemoteTrack) error
}
```

*How about if we compose InboundStream/OutboundStream into LocalTrack/RemoteTrack? In my head, both of them are trying to achieve similar things. @lherman-cs*

```
type LocalTrack interface {
  Track
  *InboundStream
  ...
}
type RemoteTrack interface {
  Track
  *OutboundStream
  ...
}
```
*+1 to compose `InboundStream/OutboundStream` into `LocalTrack/RemoteTrack`, but `InboundStream/OutboundStream` are also better to be interfaces instead of `*struct`. @at-wat*

*@adwpc rtp is a simple encode/decode package, this make people easy to use, consider add `JitterBuffer` `CongestionController` and `session` to rtpengine?*

