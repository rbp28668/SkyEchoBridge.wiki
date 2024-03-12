## NMEA
The format of a message is $ payload*XX\<CR\>\<LF\> where XX is the hex representation of the checksum- the xor of the payload.
The maximum number of characters in a sentence is 83, consisting of a
maximum of 80 characters between the starting delimiter “$” and the
terminating delimiter <CR><LF>.

FLARM is designed to handle up to 50 aircraft in range and will experience graceful
performance degradation with additional aircraft in range.

The typical sentence order during normal operation is as follows: GPRMC, PGRMZ, GPGGA, PFLAA (many), PFLAU.

Generates 
* PFLAU Heartbeat messages
* PFLAA Traffic messages
* GPGGA – NMEA GPS 3D-fix data
* GPRMC – NMEA minimum recommended GPS navigation data
* PGRMZ – Garmin's barometric altitude


# PFLAU
PFLAU – Heartbeat, status, and basic alarms.  Heartbeat message; output once per second.

PFLAU,<RX>,<TX>,<GPS>,<Power>,<AlarmLevel>,<RelativeBearing>,
<AlarmType>,<RelativeVertical>,<RelativeDistance>[,<ID>]


* RX - number of currently received aircraft.   Should correspond to number of active targets updated in the last cycle
* TX - set to 1 if GDL-90 status shows GPS active otherwise 0
* GPS - set to 0 if no GPS, otherwise, 1 if speed <20 (on ground) else 2 (airborne).
* POWER - set to 1
* ALARM 0 - no alarm up to 3 for imminent from calculations
* RelativeBearing - of highest threat.  Integer -180..180.  Empty if no traffic
* AlarmType - 0 for no traffic or nothing in alarm range,  2 for aircraft alarm,  4 for new traffic alert.
* Relative vertical - metres, -ve signals target is below. empty if no significant traffic
* Relative distance - metres, empty if no significant traffic.
* ID - the value from the target address field,  empty if no significant traffic.


# PFLAA
PFLAA – Data on other proximate aircraft.  Note can be a pruned list - only targets within the configured volume around the aircraft will be sent and possibly not all of those.

PFLAA,<AlarmLevel>,<RelativeNorth>,<RelativeEast>,
<RelativeVertical>,<IDType>,<ID>,<Track>,<TurnRate>,<GroundSpeed>,
<ClimbRate>,<AcftType>[,<NoTrack>][,<Source>,<RSSI>]

* AlarmLevel - same as PFLAU, 0 is no alarm
* RelativeNorth - integer, in metres of the target, -ve is target is to the south.
* RelativeEast - integer, in metres of the target, -ve is to the west.
* RelativeVertical - integer, metres, if -ve then target is below.
* IDType - set to 1 if ICAO else leave empty
* ID - 6 digit hex or empty if not ICAO
* Track- integer 0..359 (of target)
* TurnRate - leave empty
* GroundSpeed.  Note - M/S not knots! Make zero if target on the ground.
* ClimbRate M/S, decimal with 1 digit after the point.  +ve is climbing
* AcftType - single hex digit.  Need to translate from ADSB equivalent.
* NoTrack - 0
* Source - 1  (ADSB)
* Rssi -  empty





# PGRMZ
PGRMZ,<Value>,F,2

Gives the barometric altitude in feet (1 ft = 0.3028 m) and can be negative.
