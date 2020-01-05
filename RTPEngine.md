# RTPEngine

RTPEngine provides a API for users to stream RTP packets over networks with variable conditions. With little effort on a users part they should have a stable experience even if network conditions fluctuate. 

It will provide error resiliency (Jitter/NACK, FEC, Synchronization and ?) and congestion control (NADA, transport-cc, REMB and ?), and the users will just construct handles for streams in/out.

## Key Features
#### Pluggable Behavior
We should allow users to pass in custom behavior for each 'component'. This will allow users to experiment and easily modify things, without having to fork. This will lead to much cleaner code then having lots of settings and having them possibly interfere. We can then give them a bucket of our own implementations that they can also use, and those will have the values. It could look something like.

```
type interface NACKInbouldImplementation {
  Start(sendFunc SendFunc) error
  Stop() error
  PushPacket(packet rtp.Packet) error
  
  Stats() NACKInboundStats
}

// Implements NACKInbouldImplementation
type NACKInboundFixed struct {
  time.Duration latency // max delay before continuing
  time.Duration retryInterval // how often to retry
} 

// Implements NACKInbouldImplementation
type NACKInboundPercent struct {
  int toleratedLoss // percentage loss tolerated
  time.Duration retryInterval // how often to retry
}
```

#### RTP In/Out, Not Keyed by SSRC
We may want to share an `RTPEngine` between multiple PeerConnections (like an SFU) so we should be careful not to use an SSRC as a primary key.

##### Modifiable at runtime
We can't define everything via `RTPEngineConfig` because new stream may be added/removed at run-time

#### Graphable
Medooze is doing some really interesting work, we should integrate with https://github.com/medooze/bwe-stats-viewer. It is great to have a general tool, but we also will be able to ask them for help with general CG questions if we are part of the ecosystem.


## Potential API
```
const (
  TrackDirectionInbound
  TrackDirectionOutbound
)

type RTPEngineConfig struct {
    nackInbound NACKInboundImplementation
    nackOutbound NACKOutboundImplementation

    congestionControl CongestionControlImplementation
}

func CreateRTPEngine (config RTPEngineConfig) RTPEngine

// Create a Track. Tracks exist to keep streams synchronized 
func (r *RTPEngine) CreateTrack(direction TrackDirection) Track


type StreamConfig struct {
   RequestKeyframe KeyFrameCallback // function that user needs to provide
   RequestBitrate BitrateCallback   // function that user needs to provide
   FEC            FECImplementation // interface that can introduce resiliency 
}

// Create a Stream
func (t *Track) CreateStream(config StreamConfig) Stream

func (s *Stream) Read(b []byte) (n int, err error)
func (s *Stream) Write(b []byte) (n int, err error)
func (s *Stream) Close() (err error)
```