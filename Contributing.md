# Contributing
Thank you very much for contributing pion-WebRTC! This project only exists because of the work of individuals.

## Creating an issue
Feel free to submit bugs and feature requests to the issue tracker. If you believe something will lead to a discussion sign up for the [Golang Slack](https://invite.slack.golangbridge.org/) and join the #pion channel. It is much easier to debug/discuss with the shorter feedback loop.

You can also use our [mailing list](https://groups.google.com/forum/#!forum/pion) we use this for longer discussions to give others time to respond.

## Contributing Code
Thank you for contributing! Every PR is different, but here are some high level rules that should help make it a success. This isn't an exhaustive list, but these are some bullet points that should help make contributing easy.

* When writing your code consider the users first, pion-WebRTC is only as good as what people can build with it!
  - Try to conform to the WebRTC JS API as closely as possible. Users should be able to use API without even reading the docs.
  - Should be actionable. Many parts of the WebRTC API don't apply to our use cases, use your best judgement.
  - If you are creating something new, create an example to demo it and help users explore it quickly!
  - Separate into reusable modules so others can easily read and reuse your work.
* Install the commit message hook `ln -r -s .github/lint-commit-message.sh .git/hooks/commit-msg`
  - This is tested in CI, the rules are available [here](https://github.com/pions/webrtc/blob/master/.github/lint-commit-message.sh)
* Create your PR early. Even if the code isn't complete this gives others the chance to know your working on it.
* Make sure all the linters and checks pass, for extra credit try to even raise the code coverage!

Once your PR is ready you just need one review by a pion-WebRTC developer, then you can merge to master. To become a pion-WebRTC developer you need to just have one PR merged to master.

## Project Ideas
All the following projects are currently unowned, so feel free to work on anything here!
If you do start on something please reach out so we can remove it from the list

### Enable disabled linters
Some of our linters are turned off because the effort to fix the issues was too high at the time, turning them on [here](https://github.com/pions/webrtc/blob/master/.golangci.yml#L9) and fixing them in a PR would be a huge help for code quality.

### Build a media server powered by pion-WebRTC
Start a thread on the mailing list and get feedback around this. Building a media server could enable a lot of people to build cool things.

I am not sure what the feature set would be, but it is only worth doing if we can do something different/interesting then existing projects.

### Helping Community Projects
There are lots of interesting projects that pion-WebRTC could be used with, these are just some of them. Feel free to add more!
- [go-libp2p](https://github.com/libp2p/go-libp2p) ([issue](https://github.com/libp2p/go-libp2p/issues/188))
- [WebTorrent](https://github.com/webtorrent/webtorrent) support for [anacrolix/torrent](https://github.com/anacrolix/torrent) ([issue](https://github.com/anacrolix/torrent/issues/138))
- [CoreOS](https://coreos.com) Sean-Der reached out but didn't hear. Someone should email the dev list to see if there is still interest maybe? [project](https://github.com/coreos/go-webrtc-datachannel)
- [LivePeer](https://github.com/livepeer) ([issue](https://github.com/livepeer/lpms/issues/38), [issue](https://github.com/livepeer/project-management/issues/5))

### Mobile Support
Document how people can use pion-WebRTC on Android/IOS. Is it possible to capture webcam + encode?

### Add an example of pion-WebRTC <-> pion-WebRTC

### Add e2e tests of pion-WebRTC <-> pion-WebRTC

### Add e2e tests of pion-WebRTC <-> Chromium

### Improve Logging
### Move logging to `github.com/pions/log` (or something similar)
Logging in our other subsystems is still done via `fmt` we need to fix this

#### Allow users to set callbacks instead of printing
We should hand off all our info to users, and allow them to decide what to do with it. I have heard the following use cases

* Structured logging -- Users can save logs to JSON or other formats that work for them
* Errors in detached threads -- Right now messages can be lost, if users can set a callback they can act upon them
* Logging to stdout doesn't scale -- If a user is dealing with a high volume of logs this can be frustrating with them getting saved to syslog.

### Improve ICE
Currently our ICE implementation is very naive, these are the things that need to get better

* Trickle ICE
* Support ICE-lite peers
* Choose the best peer, not just the first that arrives (measure RTT etc..)
* Actually assert the validity of incoming packets (right now we only check that the packet comes from the right IP)
