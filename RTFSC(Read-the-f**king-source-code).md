# SFU 

When call `curl`, the server will:

```
0  0x000000000077b5db in github.com/pions/webrtc/pkg/ice.(*Agent).gatherCandidatesLocal
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/pkg/ice/agent.go:196
1  0x000000000077b005 in github.com/pions/webrtc/pkg/ice.NewAgent
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/pkg/ice/agent.go:159
2  0x0000000000868dee in github.com/pions/webrtc.(*RTCIceGatherer).Gather
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/rtcicegatherer.go:67
3  0x000000000086cfbc in github.com/pions/webrtc.(*RTCPeerConnection).gather
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/rtcpeerconnection.go:482
4  0x000000000086b9d4 in github.com/pions/webrtc.(*API).NewRTCPeerConnection
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/rtcpeerconnection.go:159
5  0x000000000086154d in github.com/pions/webrtc.New
```
