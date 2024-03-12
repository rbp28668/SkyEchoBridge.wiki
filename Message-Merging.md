# Merging

If  PDA software has multiple inputs and can track multiple data streams independently then there is no issue. However, single input devices (such as S80 / Oudie) will need the merging of multiple data streams so it appears as one.

Give FLARM priority - it’s most likely that other gliders are the largest threat!  On the other hand, if a light-twin is bearing down on your thermal at 150kts it would be helpful to have some warning.

PFLAU (heartbeat) - favour FLARM.  Only over-ride if target significantly closer or imminent threat.

Track PFLAA targets.  Only forward ones with a different address (i.e. remove ADSB targets with matching ICAO address (and possibly similar lat long)

Only send GPS location from secondary device if the primary is not providing a heartbeat or doesn't have a GPS fix.


## No Flarm Data
if we are getting secondary heartbeat messages but no primary heartbeat messages then we want to start triggering sending of data from the secondary data stream.
There should be a small number of secondary messages without primary before switching over.
Note that the actual sending merges the data (if any) from both sources.

## No primary Gps
If the primary heartbeat shows that it has no GPS but secondary does, then send secondary GPS messages.  This provides fallback nav too - i.e. the SkyEcho becomes the primary navigation source if the flarm doesn’t have a GPS fix.
