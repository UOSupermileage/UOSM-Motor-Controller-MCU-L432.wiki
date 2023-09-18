* Plugged in dual motor board, noticed spark sounds when first powering, not after subsequent resets.
* Spark when playing around...
* Initially there was a short between W and dead copper. Same rising current behavior, no spinning.
* Motor seems to initialize, then when throttle is applied it jerks a bit and doesn't spin further. Then current keeps rising on the datalogger (due to PI error probably). Possibly a switching voltage problem with the relay.
* Bigger spark after playing around with throttle after clearing short from W to dead copper (plugged in to Mot 1). 
After spark, no connection through U relay from top of the board to Mot 1. The U relay is dead and needs to be changed.
* Perhaps the U relay had a bad connection from the beginning, however continuity through the dual motor board (all phases, including U) was good according to multimeter before the spark.
* Expecting changing relay to not fix the problem.
___
* When powering the MOSFETs (to check mot 2), only continuity through V phase. Not through U or W. Need to change both those relays.
* When powering the MOSFETs a second time, this time only W works through Mot 2. The relays seem to not like what we are doing to them. The switching seems to be haphazard. Possibly a redesign is required or a second batch of relays.