## WebRTC Stack
These are the protocols that make up the full WebRTC stack. The listed Sub-protocols are mentioned in the WebRTC spec.
<div align="center">[[/images/stack/WebRTC.png|WebRTC Stack]]</div>

### WebRTC API
  **API spec:** https://w3c.github.io/webrtc-pc/

  **Draft overview:** https://tools.ietf.org/wg/rtcweb/

  **WebRTC overview:** https://tools.ietf.org/html/draft-ietf-rtcweb-overview

  **Transports overview:** https://tools.ietf.org/html/draft-ietf-rtcweb-transports


### SDP
  **Spec:** [RFC4566](https://tools.ietf.org/html/rfc4566)

  **Usage:** Used to negotiate capabilities between peers. The capabilities include but are not limited to: networking details, media tracks, data channel information.

  **Extensions**

- [RFC3264](https://tools.ietf.org/html/rfc3264) An Offer/Answer Model
- [JSEP](https://tools.ietf.org/html/draft-ietf-rtcweb-jsep) JavaScript Session Establishment Protocol
- [RFC5576](https://tools.ietf.org/html/rfc5576) Source-Specific Media Attributes (ssrc, ssrc-group, cname and fmtp)
- [RFC4574](https://tools.ietf.org/html/rfc4574) Label Attribute
- [draft-ietf-mmusic-ice-sip-sdp](https://tools.ietf.org/html/draft-ietf-mmusic-ice-sip-sdp) ICE Candidates
- [draft-alvestrand-mmusic-msid](https://tools.ietf.org/html/draft-alvestrand-mmusic-msid-02) Cross Session Stream Identification (msid-semantic and WMS)
- [draft-ietf-mmusic-msid](https://tools.ietf.org/html/draft-ietf-mmusic-msid-14) Grouping Framework (group and mid)
- [RFC8122](https://tools.ietf.org/html/rfc8122) TCP/TLS and SDP 'fingerprint' attribute.

### Bundle

**Spec:** [draft-ietf-mmusic-sdp-bundle-negotiation](https://tools.ietf.org/html/draft-ietf-mmusic-sdp-bundle-negotiation)

### ORTC API
  **API spec:** http://draft.ortc.org/

### Data Channels
  **Spec:** [draft-ietf-rtcweb-data-channel](https://tools.ietf.org/html/draft-ietf-rtcweb-data-channel)

  **Usage:** Non-media data transport using WebRTC.
  
  **Sub-specs:**
- [draft-ietf-rtcweb-data-protocol](https://tools.ietf.org/html/draft-ietf-rtcweb-data-protocol)

### ICE
  **Spec:** [RFC8445](https://tools.ietf.org/html/rfc8445)

  **Usage:** Used to establish a p2p connection by gathering network addresses using STUN and TURN and trying different combinations.

  **Sub-specs:**

- [IPv6](https://tools.ietf.org/html/draft-ietf-rtcweb-transports#section-3.1) support
- [RFC6544](https://tools.ietf.org/html/rfc6544): ICE-TCP candidates
  - [RFC4571](https://tools.ietf.org/html/rfc4571): RTP Framing
- [Trickle ICE](https://tools.ietf.org/html/draft-ietf-ice-trickle)
- [Dual Stack Fairness](https://tools.ietf.org/html/draft-ietf-mmusic-ice-dualstack-fairness)

### STUN
  **Spec:** [RFC5389](https://tools.ietf.org/html/rfc5389)

  **Usage:** Used to identify your external IP address and keep a NAT binding alive until a direct connection to a peer can be established.

  **Sub-specs:**

- [RFC7064](https://tools.ietf.org/html/rfc7064) URI Scheme for STUN
- IPv6 support (part of the main spec).
- [(TLS-over-)TCP](https://tools.ietf.org/html/rfc5389#section-7.2.2)
- [ALTERNATE-SERVER](https://tools.ietf.org/html/rfc5389#section-11)

### TURN

  **Spec:** [RFC5766](https://tools.ietf.org/html/rfc5766)

  **Usage:** Used to relay network traffic through the TRUN server. This is required in networks where direct p2p connection cannot be established due to highly restrictive NAT(s).

  **Sub-specs:**

- [RFC7065](https://tools.ietf.org/html/rfc7065) URI Scheme for TURN
- [RFC6156](https://tools.ietf.org/html/rfc6156): TURN Extension for IPv6
- [(TLS-over-)TCP](https://tools.ietf.org/html/rfc5766#section-2.1) Sending over TCP or TLS-over-TCP

### SRTP

  **Spec:** [RFC3711](https://tools.ietf.org/html/rfc3711) The Secure Real-time Transport Protocol

  **Usage:** The real-time transport protocol provides end-to-end network transport functions suitable for applications transmitting real-time data, such as audio or video.

  **Sub-specs:**

- [RFC5761](https://tools.ietf.org/html/rfc5761) Multiplexing RTP data packets and RTP Control Protocol
- [RFC7022](https://tools.ietf.org/html/rfc7022) Canonical Names (CNAMEs)
- [RFC8108](https://tools.ietf.org/html/rfc8108) Sending Multiple RTP Streams in a Single RTP Session
- [RFC3611](https://tools.ietf.org/html/rfc3611) RTCP XR
- [RFC5763](https://tools.ietf.org/html/rfc5763) Framework for Establishing a SRTP Security Context Using DTLS


### DTLS
  **Spec:** [RFC6347](https://tools.ietf.org/html/rfc6347)

  **Usage:** Datagram Transport Layer Security

  **Sub-specs:**

- [RFC5246](https://tools.ietf.org/html/rfc5246) TLS 1.2
- [DTLS-SRTP Multiplexing](https://tools.ietf.org/html/rfc5764#section-5.1.2)
- [RFC7983] Multiplexing Scheme Updates for SRTP Extension for DTLS

### SCTP
  **Spec:** [RFC4960](https://tools.ietf.org/html/rfc4960)

  **Usage:**  Stream Control Transmission Protocol

  **Sub-specs:**

- [RFC3758](https://tools.ietf.org/html/rfc3758): SCTP Partial Reliability Extension
- [RFC7496](https://tools.ietf.org/html/rfc7496): Additional Policies for Partially Reliable Extension
- [RFC6525](https://tools.ietf.org/html/rfc6525): SCTP Stream Reconfiguration
- [RFC8260](https://tools.ietf.org/html/rfc8260): Stream Schedulers and User Message Interleaving for the SCTP
- [RFC8261](https://tools.ietf.org/html/rfc8261): DTLS Encapsulation of SCTP Packets
- [RFC4821](https://tools.ietf.org/html/rfc4821): Packetization Layer Path MTU Discovery
- [RFC4820](https://tools.ietf.org/html/rfc4820): Padding Chunk and Parameter for SCTP
- [RFC5061](https://tools.ietf.org/html/rfc5061): SCTP Dynamic Address Reconfiguration
- [RFC4895](https://tools.ietf.org/html/rfc4895): Authenticated Chunks

### QUIC
  **API:** [webrtc-quic](https://w3c.github.io/webrtc-quic/)

  **Usage:** QUIC API for Peer-to-peer Connections

  **Sub-specs:**

- [draft-ietf-quic-transport](https://tools.ietf.org/html/draft-ietf-quic-transport)
- [QUIC Multiplexing](https://tools.ietf.org/html/draft-aboba-avtcore-quic-multiplexing) [Lacking?](https://github.com/quicwg/base-drafts/issues/426)
- [RTP over QUIC](https://tools.ietf.org/html/draft-rtpfolks-quic-rtp-over-quic)