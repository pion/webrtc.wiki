# receive rtcp

```
0  0x00000000007d2cd8 in github.com/pions/srtp.(*session).start
   at /home/jinlei1/ksyun/pkg/mod/github.com/pions/srtp@v1.0.4/session.go:90
1  0x00000000007d4dad in github.com/pions/srtp.NewSessionSRTP
   at /home/jinlei1/ksyun/pkg/mod/github.com/pions/srtp@v1.0.4/session_srtp.go:32
2  0x000000000089b231 in github.com/pions/webrtc.(*DTLSTransport).startSRTP
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/dtlstransport.go:106
3  0x000000000089b731 in github.com/pions/webrtc.(*DTLSTransport).getSRTPSession
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/dtlstransport.go:129
4  0x00000000008ac793 in github.com/pions/webrtc.(*RTPReceiver).Receive
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/rtpreceiver.go:65
5  0x00000000008b2f95 in github.com/pions/webrtc.(*PeerConnection).openSRTP.func1
   at /home/jinlei1/ksyun/src/github.com/pions/webrtc/peerconnection.go:942
6  0x00000000004609f1 in runtime.goexit
   at /home/jinlei1/os/go/src/runtime/asm_amd64.s:1337
```


`srtp.(*SessionSRTCP).decrypt`

```
0  0x0000000000751c58 in github.com/pions/rtcp.(*SenderReport).Unmarshal
   at /home/jinlei1/ksyun/pkg/mod/github.com/pions/rtcp@v1.0.0/sender_report.go:122
1  0x000000000074d424 in github.com/pions/rtcp.Unmarshal
   at /home/jinlei1/ksyun/pkg/mod/github.com/pions/rtcp@v1.0.0/packet.go:60
2  0x00000000007d4245 in github.com/pions/srtp.(*SessionSRTCP).decrypt
   at /home/jinlei1/ksyun/pkg/mod/github.com/pions/srtp@v1.0.4/session_srtcp.go:116
3  0x00000000007db3b1 in github.com/pions/srtp.(*session).start.func1
   at /home/jinlei1/ksyun/pkg/mod/github.com/pions/srtp@v1.0.4/session.go:121
4  0x00000000004609f1 in runtime.goexit
   at /home/jinlei1/os/go/src/runtime/asm_amd64.s:1337
```