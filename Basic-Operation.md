# Basic Operation

Only targets within a “zone of interest” near the glider e.g. 10km and 500m(configurable) vertically.  This will mean that generally, passing airliners won't register.  Of course, if high and close to airspace they may well pop up as traffic.

Currently the system uses position, track and speed to work out the point of closest position, when that is and the likely vertical separation at that time.   These values are used to calculate a threat score based on horizontal distance, vertical distance and time.  If a target is 0 metres away, has zero feet vertical separation and has 0 seconds to impact the threat is 1.0.  The score tapers off as any of the values increases and anything with a score > 0.1 is considered.  Of the targets to be considered, the software picks the target that will become closest in next N seconds as priority target (for PFLAU).  All targets are sent as PFLAA messages (and will drive a traffic display).  The alarm level of those targets is determined as above.

The PFLAU heartbeat is sent approximately every second in response to the GDL-90 heartbeat.

The resulting data can be sent via a range of output channels - serial port, UDP (not as useful as you might think if connected to a SkyEcho), named pipe or console.