## GDL90
(aka "Garmin Data Link")

[https://www.foreflight.com/connect/spec/](https://www.foreflight.com/connect/spec/)

Async HDLC - message framing is:
1) A Flag Byte character (0x7E). 
2) A one-byte Message ID which specifies the type of message being transmitted. 
3) The Message Data, which can be of variable lengths. 
4) A message Frame Check Sequence (FCS). The FCS is a 16-bit CRC with the least significant byte first. 
5) Another Flag Byte character (0x7E).

As this is a binary protocol there needs to be some form of data link escape.  

1. "unstuff" (if 0x7D, discard and XOR following byte with 0x20)
1. Any values of 0x7D or 0x7E will be stuffed so will never appear in the data.
1. Find flag byte 0x7E and proceed, unstuffing message until another 0x7E character is found.
1. Calculate FCS on unstuffed message not including the Start Flag, End Flag, or the FCS itself

See 2.2.3. FCS Calculation for details on calculating FCS

Message is then <Message Id>,  <message data> then <FCS>

If FCS != received FCS then discard the message, if message ID > 127 then discard the message


## Heartbeat
Message type 1 - Heartbeat
7 bytes, fixed length.  includes bits for
GPS valid
Battery low
Maintenance required
Message count for previous second


## Uplink
Message type 7  - Uplink
Has data from ground station
436 bytes

## Ownship Report
Message type 10 - Ownship Report, Lat / Lon / NIC.   All zero if no GPS, 28 bytes

## Traffic Report
Message type 20 Traffic Report

See 3.5.1. Traffic and Ownship Report Data Format for format of traffic and ownship reports.

## Basic Passthrough report
Message Type 30 - Basic Passthrough Report, 22 bytes

## Long Passthrough Report
Message Type 31 Long Passthrough Report, 38 bytes

## Height Above Terrain
Message Type 8 Height Above Terrain (HAT), 3 bytes

## Geometric Altitude
Message Type 11 OWNSHIP GEOMETRIC ALTITUDE MESSAGE(above WGS84 ellipsoid)
5 bytes
