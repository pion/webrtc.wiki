> **Draft — v5.0.0 is still in development.** These notes describe changes present in [v5.0.0-rc.3](https://github.com/pion/webrtc/releases/tag/v5.0.0-rc.3), at commit [`8cfe1fba`](https://github.com/pion/webrtc/commit/8cfe1fba4b07c7e151b9e09fd2a9065b163ef2f2). Final scope, dependency versions and migration guidance may change. Follow the [v5 release tracker](https://github.com/pion/webrtc/issues/3561) for remaining work.

Pion WebRTC v5 updates the transport stack, adds DTLS restart support, changes when remote tracks are announced, and moves media file readers and writers into a separate module. This page is the starting point for migrating a v4 application; it will grow as the release is finalized.

Several changes affect runtime behavior even when an application compiles. Read the `OnTrack`, DTLS close, STUN attribute ordering and statistics sections before upgrading.

## Trying the release candidate

The current candidate declares **Go 1.24.0** in its [go.mod](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/go.mod).

```sh
go get github.com/pion/webrtc/v5@v5.0.0-rc.3
```

Update application imports from `github.com/pion/webrtc/v4` to `github.com/pion/webrtc/v5`, including imports of retained subpackages such as `pkg/media` and `pkg/media/samplebuilder`.

## Breaking changes

### OnTrack runs before the first RTP packet

Tracks declared in SDP, including simulcast RIDs, are now announced without waiting for media to arrive. An `OnTrack` callback therefore does not mean that the sender has started transmitting.

`TrackRemote.Codec()` and `PayloadType()` are populated when RTP is read. For RID-based simulcast, `SSRC()` can initially be zero until the stream is identified. Applications that select a depacketizer, create an outgoing track, or send feedback from `OnTrack` must account for this timing.

Read the first packet before using its codec information, and process that packet before continuing the read loop. The updated [broadcast](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/examples/broadcast/main.go) and [repacketize](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/examples/repacketize/main.go) examples show this pattern. Wait for a nonzero SSRC before sending SSRC-addressed feedback for a simulcast track.

The `SettingEngine.SetFireOnTrackBeforeFirstRTP` option has been removed because this behavior is now built in. [Change](https://github.com/pion/webrtc/commit/0d15e0666c2b548101ae79f83d0d9eb1154278c5).

### A DTLS close no longer closes the PeerConnection

A remote DTLS close notification no longer automatically calls `PeerConnection.Close()`. The DTLS transport can close while the peer connection remains available, allowing DTLS restart behavior.

Review application shutdown logic that relied on a DTLS close to tear down the whole peer connection. Call `Close()` when the application decides the session is finished. `SettingEngine.DisableCloseByDTLS` has been removed. [Change](https://github.com/pion/webrtc/commit/6db1f874eae215d76dcafb5ab337dd7b9632111f).

### Unified Plan is the only supported SDP format

Plan B and the Unified Plan fallback to Plan B have been removed, along with the SDP semantics configuration API. Applications and signaling gateways must use Unified Plan SDP. [Change](https://github.com/pion/webrtc/commit/4762de957467d3e0ce85fc88b548a681437ca23e).

### Media file readers and writers moved to pion/format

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

### ICE configuration and dependency types changed

The candidate uses **ICE v5**, **STUN v5**, **TURN v6** and **DTLS v4**. Applications that directly import these modules for callbacks or transport configuration must update those imports and review the corresponding APIs. The exact versions are recorded in the candidate's [go.mod](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/go.mod); ICE, STUN and TURN are still pinned to release candidates. [Dependency update](https://github.com/pion/webrtc/commit/8cfe1fba4b07c7e151b9e09fd2a9065b163ef2f2).

- `SetIPFilter` now accepts a `webrtc.IPFilter` callback receiving `webrtc.IPFilterInfo`. Use `info.IP` for the address and `info.CandidateType` to distinguish host candidate publication from STUN or TURN client binding. See [SettingEngine](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/settingengine.go).
- `SetNAT1To1IPs` has been removed. Migrate to `SetICEAddressRewriteRules` and handle its returned error. Rules can describe the external address, local address, candidate type and append/replace behavior. [Change](https://github.com/pion/webrtc/commit/77a52879a255263d91896c44a0fa8965e90bb032).
- `NewICETCPMux` and `NewICEUDPMux` now return `webrtc.ICETCPMux` and `webrtc.ICEUDPMux`; their corresponding SettingEngine setters accept these WebRTC-owned interfaces. Existing compatible mux implementations remain assignable. Declarations storing these constructors or setters with their exact former function types need updating. [Change](https://github.com/pion/webrtc/commit/110ec25a16d666aa081cd23c9576b8840fe9a114).

### STUN ignores attributes placed after message integrity

The STUN decoder drops ordinary attributes that follow `MESSAGE-INTEGRITY` or `MESSAGE-INTEGRITY-SHA256`, respecting the permitted integrity/fingerprint ordering. Custom STUN message builders must place ordinary attributes before integrity attributes; otherwise those attributes will no longer be available to the receiver.

See the [original behavior change](https://github.com/pion/stun/commit/bc40ca270a5fe67eabce506c1f4e154f804dbc36) and the [decoder in the pinned STUN version](https://github.com/pion/stun/blob/v5.0.0-rc.3/message.go).

### Statistics types and JSON changed

The statistics API has been updated toward the current WebRTC statistics model. Applications with Go type switches, stored JSON schemas or dashboards should review the [candidate's stats definitions](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/stats.go).

- Obsolete `stream`, `track`, `sender` and `receiver` stats types and their related Go structs have been removed. They were not produced by Pion. [Change](https://github.com/pion/webrtc/commit/40eb50948f3544a79578032a7ae8a0ea5586dc29).
- Inbound RTP `trackId` is now `trackIdentifier`. [Change](https://github.com/pion/webrtc/commit/c6e89a793f970cf8cc878b98488e4a2a18582a54).
- ICE candidate `ip` is now `address`. [Change](https://github.com/pion/webrtc/commit/bfe8f1e65521b733e9ba771d6041b03e815bf001).
- RTP packet counters such as `PacketsSent` and `PacketsReceived` now use `uint64`. [Change](https://github.com/pion/webrtc/commit/06ba77a334e2807cf6b70952a67bf8c2d97f5ead).

The obsolete `pkg/null` package has also been removed. [Change](https://github.com/pion/webrtc/commit/015bbd2e3d6e33bd94de87b4f927ed8b1f6e8068).

## New features and behavior updates

### DTLS 1.3 and DTLS restarts

The transport stack adds DTLS 1.3 support through [DTLS v4](https://github.com/pion/webrtc/commit/f3f54369bcce3ba78c491aecdcbfab357a90947e).

`OfferOptions.DTLSRestart` requests a new DTLS association and also implies an ICE restart. During renegotiation it generates a new local certificate and fingerprint. Remote restart detection accounts for changes to the fingerprint, `tls-id` or DTLS role. See [restart support](https://github.com/pion/webrtc/commit/591900d1d034378e3ddfeb9ae61dd242dc030d1c), [certificate rotation](https://github.com/pion/webrtc/commit/141274245dfd68856696e4c658bebcea212c05ef) and the current [offer options](https://github.com/pion/webrtc/blob/v5.0.0-rc.3/offeransweroptions.go).

### Updated DTLS cookie defaults

When acting as a DTLS server with a full ICE agent, Pion now skips the DTLS `HelloVerifyRequest` cookie exchange by default because ICE connectivity checks have already validated the remote address. ICE Lite retains the cookie exchange by default. `SetDTLSInsecureSkipHelloVerify` can explicitly override this choice. [Change](https://github.com/pion/webrtc/commit/a4b3d8e03d3f7aeb31f21edc9431c880cfbc6c95).

### Codec changes during renegotiation

Reused transceivers now refresh codec preferences derived from the remote description when a subsequent offer changes the codec. Explicit application choices made through `SetCodecPreferences` are preserved. The regression coverage includes codec changes per MID and rejected media sections. [Change](https://github.com/pion/webrtc/commit/0c8c424aa3fbd1ae6f963654510e381be88d4e53).

### More transport and RTP statistics

The candidate adds [outbound RTP statistics](https://github.com/pion/webrtc/commit/7edc4f526228c26d5c80e524dde01be2f0f0875d) and improves [DTLS and SRTP statistics](https://github.com/pion/webrtc/commit/fb1274dc18241ca14981861f3c7842ca9a23041a). Transport stats are owned by the DTLS transport and include information about the underlying ICE transport. [Ownership change](https://github.com/pion/webrtc/commit/326a6565d7a881516447d24af959b7ae0fe5f4e3).

## Before the final release

These are initial migration notes, not the final API-change inventory. Remaining features and fixes in the [v5 tracker](https://github.com/pion/webrtc/issues/3561) are still subject to a release-scope decision. Update this page as changes land, finalize the Go/dependency requirements, and add downstream migration experience before announcing v5.0.0.
