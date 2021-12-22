# High Performance Pion

Pion was cited as not meeting the performance needs of Signal [here](https://signal.org/blog/how-to-build-encrypted-group-calls/).
The topic was discussed in Slack [here](https://gophers.slack.com/archives/CAK2124AG/p1639755892343400), and people suggested we can
do things to improve performance. This document describes actionable things we could do, and how to assert we improved performance.

## Core Changes
These are the high level concepts we need to adhere too.

### User Provided Buffers
Today we maintain buffers internally, and then copy into the user provided buffer.

One example of this is `packetio.Buffer` in pion/ice and pion/srtp. As soon as a packet arrives to the ICE Agent it is copied into a `packetio.Buffer`.
When the user calls `Read` the buffer is copied out of the `packetio.Buffer` into the provided buffer.

Instead network input should be copied into buffers provided by the user directly. Avoiding costly extra copies.

**Good**
Copying network input directly into user provided buffers allows us to avoid an extra copy. It also means that we don't have to waste memory with internal
buffers.

**Bad**
If users don't read fast enough data will be lost. `packetio.Buffer` allows us to store data if a user isn't reading packets fast enough. Now users will
need to depend on OS buffers for network traffic.

Data that isn't being actively Read by the user will have to be discarded. If RTP packets arrive for the following SSRCes arrive `1, 2, 3` and the user is only
attempting to Read `2` and `3` we need to discard `1`. We can never be sure that users will ever request `1`.


### No (Un)Marshaling
Today modifying values requires a full Marshal/Unmarshal. If you want to change a value we process the entire packet, and then have to repack the entire packet.

One example of this is `rtp.Packet`. Changing the SSRC is an expensive operation. To get a SSRC you need to Unmarshal the packet,
then access the `SSRC` member of the struct. This requires parsing the entire packet. Then to write it back to the network it requires
the entire packet to be marshaled into a []byte.

Instead we should always pass around a `[]byte` and define methods upon that. Accessing+Setting SSRC values would just involve update an offset.

## Software Changes

### pion/ice
**API Changes**
None

**Internal Changes**
After a selected candidate pair is chosen the `Read` provided by the user will be used for network input.

Before the selected candidate pair is chosen we will need to perform copies. We need to read from multiple sockets at once.

***Is it possible to use one buffer for multiple Read calls? Should we not do concurrent Reads?***

### pion/srtp
**API Changes**
We will remove `srtp.Session`. This code provides SSRC demuxing, and it isn't possible to prove the callback API without some
sort of internal buffer. Instead callers have to demux SSRC themselves.

**Internal Changes**
None, only deletion of `srtp.Session`

### pion/dtls
**API Changes**
None

**Internal Changes**
ApplicationData needs to be read directly into the buffer provided by `Read`.


### pion/webrtc
**API Changes**
If we have multiple `Read` calls happening for independent SSRCes how do we know which buffer to use? The first Read call will be
passed into the ICE Agent and will read the packet off the network. What happens in the following code if `SSRC 3` is the first to arrive?

```go
a := ice.Agent{}


a.Read(buffA) // Read for SSRC 1
a.Read(buffB) // Read for SSRC 2
a.Read(buffC) // Read for SSRC 3

```

We have two choices I believe

* Reader based API that you instead pass a `*[]byte`
* Callback based API

**Internal Changes**

### pion/sctp
Out of scope

## Testing
### Package Level
### End-to-End
