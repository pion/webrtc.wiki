# User content plans
pion-WebRTC has stabilized both in code and overall process. It seems to be providing a solid enough base for
people to build their applications. We should still be constantly seeking feedback, but I feel
good enough that we have enough to empower 'early adopters'. pion-WebRTC is stable enough for people to build
their products, and giving people commit access (and one reviewer) seems to be working well.

I believe our next goal should be to gain that polish that convinces the more conservative developers. I also want
to share the knowledge we have gained. The WebRTC community is filled with a lot of misinformation, and I think it
would be a great opportunity to share what we know.

## awesome-pion

A showcase of all software written using Pion. awesome-go is a good initial example.

This all should be in markdown, so we can view it directly on github. It would be nice if we also had a nice web version also
we would style it with the pion brand etc...

My goals are to call out

- open source projects that use pion-WebRTC
- projects that could use pion-WebRTC (Open source projects that need your help, encourage users to get involved)
- ideas that we would like to see pion-WebRTC
- non-free products that use pion-WebRTC

## pion.ly
A place to quickly explain what WebRTC is capable of, and why pion-WebRTC is the best solution. So many people are amazed
when I explain what ICE can accomplish (after using painful VPNs for VoIP etc..)

This is a brain dump, but I would like to see big copy, and nice images that instantly let the user know...

* Allow two peers to communicate over the internet even when they are behind NATs/FireWalls
* E2E encryption using the same technology that powers the web (TLS)
* Subsecond communication, can be sending large amounts of data/media with very little overhead
* Support on all platforms that go works (and how easy it is to cross-compile) and that you can easily talk to a web browser
* They could be implementing P2P networks
* They could be implementing interesting and unique video experiences
* The importance of multiple implementations to protect an open standard
* Every library has been written and fine-tuned, we just didn't important large libraries (we understand the full stack)


## WebRTC deep dive (from the eyes of pion-WebRTC)

I want to create the authoritative source on how WebRTC works, from the eyes of pion-WebRTC.

We could easily dive into the guts of each. We just need to build a nice way to easily present this information.
Would be nice if a user could use github OR pion.ly/docs (?) and it feels like medium

* Signaling
* ICE
* DTLS
* SCTP
* RTP/RTCP
* congestion control/loss handling
