* ~Add/Remove Tracks at runtime~
* JitterBuffer
   * Buffer - a rtp packet cache
       * used to calculate the rtcp-nack and send to puber
       * used to sending the lost packet to suber
   * Jitter - Congestion Control
       * BWE - calculate the rtcp-transport-cc and send to puber. 
         - Might also be nice to support REMB and [NADA](https://datatracker.ietf.org/doc/draft-ietf-rmcat-nada/) transport-cc isn't standardized and may be deprecated for NADA.
       * NACK - calculate the rtcp-nack and send to puber 
         - We should allow pluggable NACK algorithms (so users can decide max latency)
* Performance
   * To handle thousands streams
   * Anyone interested in building tools to measure this? I am happy to help pay this down if we can have tooling to simulate lots of streams.
