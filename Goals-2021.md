### Reduce tech debt
  - Port client applications to /v3 [issue](https://github.com/pion/webrtc/issues/1615)
  - Drive down issue and PR backlog ([dtls](https://github.com/pion/dtls), [turn](https://github.com/pion/turn) and [ice](https://github.com/pion/ice) especially)
  - Create tooling that graphs the amount of issues per repo
    * Find repos that aren't getting updated
    * Find repos that have lots of issues/PRs
  - Write wiki page that explains the architecture of pion/webrtc and onboards new devs
  - Improve performance and prevent regressions [issue](https://github.com/pion/webrtc/issues/1560)
    * Important for WebRTC, ICE, SCTP, TURN, SRTP
  - Setup fuzz testing (submit to oss-fuzz)
    * Important for ICE, STUN, TURN, DTLS, SCTP, RTP and RTCP
  - Automate Change log generation [issue](https://github.com/pion/.goassets/issues/11)

### Improve developer productivity
  - Interceptor that generates packet dumps
  - H264 Interceptor Analyzer
    * IDR Interval
    * Every SPS/PPS has an IDR
    * Invalid H264
    * B-Frames
  - FAQ on Debugging
    * WebRTC for the Curious first for general debugging
    * Wiki page for Pion specific tools

### Provide career opportunities
  - Promote companies that use Pion. Helps hiring and gives small companies a little more advertising
  - Developers should make projects under their own name. Better recognition/ownership
  - Host meetup every ~3 months. Get speakers from the community
  - First time contributor list. Contact Sean-Der on [Slack](https://pion.ly/slack) or email sean@pion.ly for help.
    * webrtc/v3 porting [issue](https://github.com/pion/webrtc/issues/1615)
    * https://github.com/pion/dtls/issues/11
    * https://github.com/pion/dtls/issues/253
    * https://github.com/pion/dtls/issues/254
    * https://github.com/pion/dtls/issues/4
    * https://github.com/pion/ice/issues/197
    * https://github.com/pion/ice/issues/245
    * https://github.com/pion/ice/issues/60
    * https://github.com/pion/rtcp/issues/22
    * https://github.com/pion/rtcp/issues/8
    * https://github.com/pion/rtp/issues/15 -- Interceptor that applies abs-send-time
    * https://github.com/pion/rtp/issues/51
    * https://github.com/pion/rtp/issues/69
    * https://github.com/pion/rtp/issues/88
    * https://github.com/pion/sdp/issues/11
    * https://github.com/pion/srtp/issues/1
    * https://github.com/pion/stun/issues/35
    * https://github.com/pion/turn/issues/120
    * https://github.com/pion/turn/issues/134
    * https://github.com/pion/turn/issues/141
    * https://github.com/pion/turn/issues/76
    * https://github.com/pion/webrtc-voicemail/issues/2
    * https://github.com/pion/webrtc/issues/1002
    * https://github.com/pion/webrtc/issues/1242
    * https://github.com/pion/webrtc/issues/1278
    * https://github.com/pion/webrtc/issues/1315
    * https://github.com/pion/webrtc/issues/379
    * https://github.com/pion/webrtc/issues/549 -- Interceptor that outputs a pcap or rtpdump
    * https://github.com/pion/webrtc/issues/785 -- Write tests to assert behavior when local/remote codecs don't intersect
    * https://github.com/pion/webrtc/issues/839 -- `defer peerConnection.Close()` to all examples and make note in NewPeerConnection godoc)
    * https://github.com/pion/webrtc/issues/846
    * https://github.com/pion/webrtc/issues/1345
    * https://github.com/pion/webrtc/issues/1343
    * https://github.com/pion/turn/issues/150
    * https://github.com/pion/webrtc/issues/1356
    * https://github.com/pion/ice/issues/280
    * https://github.com/pion/dtls/issues/279
    * https://github.com/pion/rtp/issues/87
    * https://github.com/pion/rtp/issues/79
    * https://github.com/pion/srtp/issues/103
    * https://github.com/pion/turn/issues/171
    * https://github.com/pion/signaler/issues/4
    * https://github.com/pion/webrtc/issues/1491
    * https://github.com/pion/webrtc/issues/1494
    * https://github.com/pion/webrtc/issues/1512
    * https://github.com/pion/ice/issues/303
    * https://github.com/pion/dtls/issues/319
    * https://github.com/pion/interceptor/issues/9
    * https://github.com/pion/interceptor/issues/10
    * https://github.com/pion/sctp/issues/173

### Teach users about WebRTC
  - Finish WebRTC For the Curious

### Empower use cases that only Pion/Go can do
  - Finish WASM
  - TinyGo

### Improve Quality and Confidence (missing blocking features)
  - Move Bandwidth Estimation and Error Correction from Ion into Interceptor
  - Finish GetStats
