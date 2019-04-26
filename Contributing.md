# Contributing
Thank you very much for contributing pion-WebRTC! This project only exists because of the work of individuals.

## Pull request requirements

### Linting
Code must pass all enabled linters. 
- `golangci-lint run`
- `cd examples && golangci-lint run -D gochecknoinits`

### Running tests
There are two modes to run tests.
- pure go: `go test -race -v ./...`
- wasm binding: `yarn install && GOOS=js GOARCH=wasm go test -exec="./test-wasm/go_js_wasm_exec" -v ./...`

Both set of tests must run without an error.

### Code coverage
Code coverage percentage must not be reduced by the contribution.

### Commit messages
Commit messages must be in the form:
```
Subject line, capitalized, no period, max 50 chars

Commit message body, describe the changes exactle here. Use full
sentences. Wrap the commit message body at 72 characters.
```

### Contributor
The contributor's name (the commiter's name) must be added to the README.md.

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
