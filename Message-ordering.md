# GDL90
GDL-90 spec describes message ordering as:
1. one Heartbeat message per second,
1. followed by the Ownship report,
1. followed by any Traffic Alert reports (if enabled),
1. followed by a number of Uplink messages (configurable, maximum of 0 to 4 per second),
1. followed by proximate Traffic reports, (prioritised by range)
1. followed by additional Uplink messages (if extra bandwidth capacity is available).

Traffic Alert and Traffic reports are basically the same thing. Traffic alert reports have the traffic alert status bit set.

Time Stamp conveyed in the most recent Heartbeat message is the Time of Applicability for all Traffic Reports output in that second.

# Flarm 
The typical sentence order during normal operation is as follows: 
1. GPRMC,(PGRMZ), GPGGA,  - ownship position
1. {PFLAA}n, - Traffic reports
1. PFLAU. - Alert

# Sequencing
## Heartbeat:
Send remaining low threat targets (PFLAA) up to configurable limit.
Send current PFLAU message based on existing highest threat (if any)
Set time


## Ownship:
Update ownship status.
if has fix then send GPRMC, PGRMZ, GPGGA.

## Traffic Message:
Assuming ownship has a recent update, calculate deltas and send PFLAA if appropriate.
Keep traffic list and keep sorted by threat.

Store PFLAA targets and send merged list *after* PFLAU heartbeat.   They'll be sent within the next second.
