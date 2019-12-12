# Singe Port Mode
We should allow multiple PeerConnections to listen on a single UDP port. This is needed by users who are in a constrained environment and can only open up a single UDP port. 


This `SinglePortDemuxer` will tentatively look like this.
### Will be a `vnet` instance passed into the ICEAgent