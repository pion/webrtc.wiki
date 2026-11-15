The Pion team is very excited to announce the v5.0.0 release of Pion WebRTC. Pion WebRTC is a Go implementation of WebRTC. If you aren't sure what WebRTC is we maintain a book [WebRTC for the Curious](https://webrtcforthecurious.com/) that explains the what, why and how of WebRTC. Now that you have read that, you are ready to build some cool stuff :)

Check out [awesome-pion](https://github.com/pion/awesome-pion) or [example-webrtc-applications](https://github.com/pion/example-webrtc-applications) for what people are doing. We maintain a feature list and other helpful resources in our [README.md](https://github.com/pion/webrtc/blob/next/README.md)

This release adds DTLS 1.3 and DTLS restarts. Remote tracks are announced as soon as they are signaled, and media file readers and writers now live in pion/format. Statistics and ICE configuration APIs have also been updated.

These new features required breaking changes. Please read them carefully, most of these things can't be caught at compile time. Reading this document could save a lot of time debugging. Each change will have a linked commit. Looking at `examples/` in the linked commit should show what code you need to change in your application.

## Breaking Changes

### PeerConnections no longer close on DTLS Close

Before `/v5` a remote DTLS close notification would close the entire PeerConnection. The DTLS transport can now close while the PeerConnection stays open. This allows a new DTLS association to be established through a DTLS restart.

If your application relied on a DTLS close to clean up the session, you now need to call `PeerConnection.Close()` when the session is finished. The `SettingEngine.DisableCloseByDTLS` option has been removed.

This was changed with [6db1f8](https://github.com/pion/webrtc/commit/6db1f874eae215d76dcafb5ab337dd7b9632111f).

### OnTrack fires before the first RTP packet

Before `/v5` Pion would wait for the first RTP packet before firing `OnTrack`. Tracks declared in SDP, including Simulcast RIDs, are now announced without waiting for media.

This means `TrackRemote.Codec()` and `PayloadType()` are not populated until RTP is read. If you use the codec in your `OnTrack` handler, read the first packet before checking it. Make sure to process that packet before continuing your read loop.

#### Before

```go
peerConnection.OnTrack(func(track *webrtc.TrackRemote, receiver *webrtc.RTPReceiver) {
    fmt.Printf("Got track with codec: %s\n", track.Codec().MimeType)
    // Read and process RTP packets.
})
```

#### After

```go
peerConnection.OnTrack(func(track *webrtc.TrackRemote, receiver *webrtc.RTPReceiver) {
    packet, _, err := track.ReadRTP()
    if err != nil {
        return
    }

    fmt.Printf("Got track with codec: %s\n", track.Codec().MimeType)
    fmt.Printf("First packet sequence number: %d\n", packet.SequenceNumber)
    // Process this packet, then continue reading RTP packets.
})
```

For RID-based Simulcast tracks, `SSRC()` can also be zero until the stream is identified. Wait for a nonzero SSRC before sending feedback addressed to that stream. The `SetFireOnTrackBeforeFirstRTP` SettingEngine option has been removed since this is now the default behavior.

See the updated [broadcast](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/examples/broadcast/main.go) and [repacketize](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/examples/repacketize/main.go) examples.

This was changed with [0d15e0](https://github.com/pion/webrtc/commit/0d15e0666c2b548101ae79f83d0d9eb1154278c5).

### Plan B has been removed

Plan B and the Unified Plan fallback to Plan B have been removed. Unified Plan is now the only supported SDP format, so the SDP semantics configuration API has also been removed. If you connect Pion to a signaling gateway that uses Plan B, update it to use Unified Plan.

This was changed with [4762de](https://github.com/pion/webrtc/commit/4762de957467d3e0ce85fc88b548a681437ca23e).

### Media File Readers and Writers

H.264, H.265, IVF, Ogg and RTP dump readers and writers now live in [pion/format](https://github.com/pion/format). Update imports as follows:

| Previous package under `github.com/pion/webrtc/v4` | Replacement |
| --- | --- |
| `pkg/media/h264reader` | `github.com/pion/format/h264reader` |
| `pkg/media/h264writer` | `github.com/pion/format/h264writer` |
| `pkg/media/h265reader` | `github.com/pion/format/h265reader` |
| `pkg/media/h265writer` | `github.com/pion/format/h265writer` |
| `pkg/media/ivfreader` | `github.com/pion/format/ivfreader` |
| `pkg/media/ivfwriter` | `github.com/pion/format/ivfwriter` |
| `pkg/media/oggreader` | `github.com/pion/format/oggreader` |
| `pkg/media/oggwriter` | `github.com/pion/format/oggwriter` |
| `pkg/media/rtpdump` | `github.com/pion/format/rtpdump` |

`media.Sample`, `media.Writer` and `samplebuilder` remain under `github.com/pion/webrtc/v5/pkg/media`. See the updated [play-from-disk example](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/examples/play-from-disk/main.go) and the [migration commit](https://github.com/pion/webrtc/commit/adb9ade9e8e81ee1e34900e8ead88efc4266b3c3).

### ICE Configuration

`/v5` uses ICE v5, STUN v5, TURN v6 and DTLS v4. If you directly import these modules for callbacks or transport configuration, update those imports as well. The exact versions are listed in [go.mod](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/go.mod); ICE, STUN and TURN still use release candidates.

`SetIPFilter` now receives `webrtc.IPFilterInfo` instead of `net.IP`. This lets you filter host candidate publication separately from STUN or TURN client binding.

#### Before

```go
settingEngine.SetIPFilter(func(ip net.IP) bool {
    return !ip.IsLoopback()
})
```

#### After

```go
settingEngine.SetIPFilter(func(info webrtc.IPFilterInfo) bool {
    return !info.IP.IsLoopback()
})
```

Use `info.CandidateType` if your filter needs different rules for host, server reflexive or relay candidates. See [SettingEngine](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/settingengine.go).

`SetNAT1To1IPs` has been removed. Use `SetICEAddressRewriteRules` to configure the external address, local address, candidate type and append/replace behavior. Make sure to handle its returned error.

This was changed with [77a528](https://github.com/pion/webrtc/commit/77a52879a255263d91896c44a0fa8965e90bb032).

`NewICETCPMux` and `NewICEUDPMux` now return `webrtc.ICETCPMux` and `webrtc.ICEUDPMux`. The corresponding SettingEngine setters accept these interfaces. Existing compatible mux implementations still work; declarations using the exact old constructor or setter function types need to be updated.

This was changed with [110ec2](https://github.com/pion/webrtc/commit/110ec25a16d666aa081cd23c9576b8840fe9a114).

### STUN Attribute Ordering

The STUN decoder drops ordinary attributes that follow `MESSAGE-INTEGRITY` or `MESSAGE-INTEGRITY-SHA256`, respecting the permitted integrity/fingerprint ordering. Custom STUN message builders must place ordinary attributes before integrity attributes; otherwise those attributes will no longer be available to the receiver.

See the [original behavior change](https://github.com/pion/stun/commit/bc40ca270a5fe67eabce506c1f4e154f804dbc36) and the [decoder in the pinned STUN version](https://github.com/pion/stun/blob/v5.0.0-rc.3/message.go).

### Statistics

Statistics now follow the current WebRTC statistics model more closely. If your application uses Go type switches, stores stats as JSON or displays them in a dashboard, review the [updated stats definitions](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/stats.go).

- Obsolete `stream`, `track`, `sender` and `receiver` stats types and their related Go structs have been removed. They were not produced by Pion. [Change](https://github.com/pion/webrtc/commit/40eb50948f3544a79578032a7ae8a0ea5586dc29).
- Inbound RTP `trackId` is now `trackIdentifier`. [Change](https://github.com/pion/webrtc/commit/c6e89a793f970cf8cc878b98488e4a2a18582a54).
- ICE candidate `ip` is now `address`. [Change](https://github.com/pion/webrtc/commit/bfe8f1e65521b733e9ba771d6041b03e815bf001).
- RTP packet counters such as `PacketsSent` and `PacketsReceived` now use `uint64`. [Change](https://github.com/pion/webrtc/commit/06ba77a334e2807cf6b70952a67bf8c2d97f5ead).

## New Features

Some of these features were also delivered in v4 point releases. This section covers improvements since v4.0.0.

### RTP Header Encryption (Cryptex)

WebRTC encrypts media with SRTP, but RTP header extensions can still reveal information about the stream. Cryptex (RFC 9335) adds encryption for RTP header extensions and contributing source identifiers (CSRCs), giving applications more privacy for their media metadata.

Pion negotiates Cryptex when the remote peer supports it. Set `Configuration.RTPHeaderEncryptionPolicy` to `RTPHeaderEncryptionPolicyRequire` if your application must reject connections that cannot negotiate header encryption. You can check the result with `RTPTransceiver.RTPHeaderEncryptionNegotiated()`.

This was implemented in [26f7ef](https://github.com/pion/webrtc/commit/26f7ef74103f34dafe2b317832ea1a3ef9ba689f). See the [header encryption policies](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/rtpheaderencryptionpolicy.go).

### DataChannel Message Interleaving

A large message on one DataChannel could hold up smaller messages on other DataChannels sharing the same SCTP association. RFC 8260 message interleaving lets SCTP schedule fragments from different messages more fairly. This is useful when sending a file while also exchanging chat messages or game controls.

Interleaving is negotiated automatically when both peers support it. It reduces blocking between DataChannels; ordered delivery within a DataChannel still applies.

This was implemented in [pion/sctp#443](https://github.com/pion/sctp/pull/443).

### Faster DataChannel Setup with SNAP

SNAP moves the SCTP handshake information into the SDP offer/answer exchange, saving two network round trips when both peers support it. This lets applications start exchanging DataChannel messages sooner, especially on high-latency connections.

Enable it with `SettingEngine.EnableSctpSnap(true)`. The [warp example](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/examples/warp/main.go) shows how to configure it.

This was implemented in [f3879a](https://github.com/pion/webrtc/commit/f3879aef1f5e650b195c8e74d2c298e54e31dbdf).

### Hostnames in ICE Candidates

Remote ICE candidates can now use DNS hostnames. Pion resolves the hostname before adding the candidate to its connectivity checks. This is useful for custom servers and signaling gateways that advertise named endpoints instead of literal IP addresses.

This was implemented in [pion/ice@8cfaa2](https://github.com/pion/ice/commit/8cfaa2ea1e409d43848c64ceee1bdf8908fb9687).

### DTLS 1.3

The transport stack adds DTLS 1.3 support through [DTLS v4](https://github.com/pion/webrtc/commit/f3f54369bcce3ba78c491aecdcbfab357a90947e).

### DTLS Restarts

`OfferOptions.DTLSRestart` requests a new DTLS association and also implies an ICE restart. During renegotiation it generates a new local certificate and fingerprint. Remote restart detection accounts for changes to the fingerprint, `tls-id` or DTLS role. See [restart support](https://github.com/pion/webrtc/commit/591900d1d034378e3ddfeb9ae61dd242dc030d1c), [certificate rotation](https://github.com/pion/webrtc/commit/141274245dfd68856696e4c658bebcea212c05ef) and the current [offer options](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/offeransweroptions.go).

### Faster DTLS Setup with Full ICE Agents

When acting as a DTLS server with a full ICE agent, Pion now skips the DTLS `HelloVerifyRequest` cookie exchange by default because ICE connectivity checks have already validated the remote address. ICE Lite retains the cookie exchange by default. `SetDTLSInsecureSkipHelloVerify` can explicitly override this choice. [Change](https://github.com/pion/webrtc/commit/a4b3d8e03d3f7aeb31f21edc9431c880cfbc6c95).

### Codec Changes during Renegotiation

Reused transceivers now refresh codec preferences derived from the remote description when a subsequent offer changes the codec. Explicit application choices made through `SetCodecPreferences` are preserved. The regression coverage includes codec changes per MID and rejected media sections. [Change](https://github.com/pion/webrtc/commit/0c8c424aa3fbd1ae6f963654510e381be88d4e53).

## WebRTC for the Curious

The Pion developers started a free book on how WebRTC actually works. It is available at https://webrtcforthecurious.com and is hosted from GitHub. It is A book about WebRTC in depth, not just about the APIs.  Learn the full details of ICE, SCTP, DTLS, SRTP, and how they work together to make up the WebRTC stack.

This is also a great resource if you are trying to debug. Learn the tools of the trade and how to approach WebRTC issues.

This book is vendor agnostic and will not have any Pion specific information.

## Projects that have been migrated

If you are migrating a project to v5.0.0, share your experience in [the v5 release tracker](https://github.com/pion/webrtc/issues/3561). Working migrations can help others understand the changes they need to make.
