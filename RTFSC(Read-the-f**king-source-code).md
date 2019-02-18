# SFU 

When call `curl`, the server will:

the logs:
```
ice WARNING: 2019/02/18 15:40:58 could not listen udp fe80::21b:21ff:fe89:2400
ice WARNING: 2019/02/18 15:40:58 could not listen udp fe80::21b:21ff:fe89:2401
ice WARNING: 2019/02/18 15:40:58 could not listen udp fe80::c49a:e0ff:fe6a:9037
ice WARNING: 2019/02/18 15:40:58 could not allocate udp6 stun:stun.l.google.com:19302: Failed to create STUN client: dial udp6 [2404:6800:4008:c02::7f]:19302: connect: network is unreachable
pc INFO: 2019/02/18 15:40:58 signaling state changed to have-remote-offer
ice DEBUG: 15:40:58.539395 agent.go:305: Started agent: isControlling? false, remoteUfrag: "ScIg", remotePwd: "TnmN1vmivhi71I6koIojEkSF"
pc INFO: 2019/02/18 15:40:58 ICE connection state changed: Checking
pc INFO: 2019/02/18 15:40:58 signaling state changed to stable
```
The listenUDP will check from port = 0 to port = max, listen a port.

`a.gatherCandidatesReflective()` will use STUN.

```
0  0x000000000086c688 in github.com/pions/webrtc.(*RTCPeerConnection).onSignalingStateChange
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/rtcpeerconnection.go:245
1  0x000000000086e78e in github.com/pions/webrtc.(*RTCPeerConnection).setDescription
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/rtcpeerconnection.go:673
2  0x000000000086ff77 in github.com/pions/webrtc.(*RTCPeerConnection).SetRemoteDescription
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/rtcpeerconnection.go:732
```


go program callback  trace:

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
