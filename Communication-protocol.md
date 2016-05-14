This document describes my findings on the communication protocol used when talking with a Samil Power inverter over the network. The inverter used while deciphering is SolarRiver 4500 TL-D. This protocol probably also applies to SolarRiver TL, SolarRiver TL-D and SolarLake TL series inverters (since these also work with [SolarPower Browser V3](http://www.samilpower.com/downloads_single.php?id=1)). Feel free to update this with own findings. If you can confirm that it works for your inverter, than that's also nice to add.

## Relevant inverters

* SolarRiver TL series
* SolarRiver TL-D series
* SolarLake TL series

### Confirmed

* SolarRiver 4500 TL-D

## Discovery

The following message is broadcasted over UDP port 1300 to discover inverters in the network:

`55 aa 00 40 02 00 0b 49 20 41 4d 20 53 45 52 56 45 52 04 3a` (hex).

Inverters will respond by opening a TCP connection to the host on port 1200.

## Communication

Time between a request and response was for me typically 1.5 seconds.

***

Request: `55 aa 01 03 02 00 00 01 05`

Response after 2 seconds:
```
0000   55 aa 01 83 00 00 47 31 20 20 34 35 30 30 56 31  U.....G1  4500V1
0010   2e 33 30 52 69 76 65 72 20 34 35 30 30 54 4c 2d  .30River 4500TL-
0020   44 00 20 53 61 6d 69 6c 50 6f 77 65 72 00 20 20  D. SamilPower.  
0030   20 20 20 44 57 34 31 33 42 38 30 38 30 00 00 00     DW413B8080...
0040   00 00 00 56 31 2e 33 30 56 31 2e 33 30 32 11 88  ...V1.30V1.302..
```

Bytes:
```
0x00: 55 aa 01, same as request
0x03: 83 00, message type identifier?
0x05: payload length, 0x47 = 71 bytes, payload end: 0x7+0x47=0x4e
0x07: payload start, 0x31? length?
0x08: "  4500"
0x0e: "V1.30"
0x13: "River 4500TL-D"
0x21: 00 20
0x23: "SamilPower"
0x2d: 00 20 20 20 20 20
0x33: "DW413B8080"
0x3d: 00 00 00 00 00 00
0x43: "V1.30V1.30"
0x4d: 32?
0x4e: 11 88, end
```

***

Request: `55 aa 01 00 02 00 00 01 02`, response after 2 seconds:

```
0000   55 aa 01 80 00 00 1b 00 01 02 04 05 09 0a 0c 11  U...............
0010   17 18 1b 1c 1d 1e 1f 20 21 22 27 28 31 32 33 34  ....... !"'(1234
0020   35 36 04 7e                                      56.~
```

Bytes:
```
0x00: 55 aa 01, same as request
0x03: 80 00
0x05: 00 1b, payload length, 0x1b = 27 bytes
0x07: unknown payload, decimal byte values: 0 1 2 4 5 9 10 12 17 23 24 27 28 29 30 31 32 33 34 39 40 49 50 51 52 53 54?
0x22: 04 7e?
```

***

Request: `55 aa 01 09 02 00 00 01 0b`.

Response after 2 seconds: `55 aa 01 89 00 00 04 55 0c 00 00 01 ee`

Bytes:
```
0x00: 55 aa 01, same as request
0x03: 89 00?
0x05: 00 04, payload length (4 bytes)
0x07: 55 0c 00 00? unknown payload
0x0b: 01 ee? end
```

***

Request: `55 aa 04 00 02 00 00 01 05`.

Response after 2 seconds:
```
0000   55 aa 04 80 00 00 a1 02 00 00 00 00 00 00 00 00  U...............
0010   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0020   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0030   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0040   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0050   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0060   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0070   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0080   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0090   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
00a0   00 00 00 00 00 00 00 00 02 26                    .........&
```

Bytes:
```
0x00: 55 aa 04, same as request
0x03: 80 00
0x05: 00 a1 = 161, length of payload
0x07: payload, all zeros?
0xa8: 02 26, end
```

***

Request: `55 aa 01 02 02 00 00 01 04`. Response after 2 seconds:

```
0000   55 aa 01 82 00 00 36 01 77 0b ac 0b e1 00 15 00  U.....6.w.......
0010   14 00 00 28 40 00 01 01 da 00 00 00 00 00 00 00  ...(@...........
0020   00 00 00 00 00 00 00 00 00 00 00 00 00 02 8c 02  ................
0030   76 00 38 09 1b 13 86 04 fb 00 01 b1 cc 09 b8     v.8............
```

Request (283): `55 aa 01 02 02 00 00 01 04`. Response after 2 seconds:

```
0000   55 aa 01 82 00 00 36 01 77 0b ac 0b e4 00 15 00  U.....6.w.......
0010   14 00 00 28 40 00 01 01 da 00 00 00 00 00 00 00  ...(@...........
0020   00 00 00 00 00 00 00 00 00 00 00 00 00 02 8c 02  ................
0030   75 00 38 09 16 13 86 04 f8 00 01 b1 cc 09 b2     u.8............
```

Request (291): `55 aa 01 02 02 00 00 01 04`. Response (294) after 2 seconds:

```
0000   55 aa 01 82 00 00 36 01 77 0b a3 0b f3 00 15 00  U.....6.w.......
0010   14 00 00 28 40 00 01 01 da 00 00 00 00 00 00 00  ...(@...........
0020   00 00 00 00 00 00 00 00 00 00 00 00 00 02 8a 02  ................
0030   72 00 37 09 14 13 86 04 f5 00 01 b1 cc 09 ad     r.7............
```

A couple more...

Response 309:
```
0000   55 aa 01 82 00 00 36 01 77 0b 9f 0b f6 00 15 00  U.....6.w.......
0010   14 00 00 28 40 00 01 01 da 00 00 00 00 00 00 00  ...(@...........
0020   00 00 00 00 00 00 00 00 00 00 00 00 00 02 88 02  ................
0030   6f 00 37 09 14 13 86 04 ee 00 01 b1 cc 09 a0     o.7............
```
Bytes, offset is in hexadecimal, values are received big endian:
```
0x00: 55 aa 01, same as request
0x03: 82 00, message identifier?
0x05: 0x0 0x36, payload length (0x07+0x36 = 0x3d)
0x07: internal temperature in decicelcius (375 = 37.5 degrees Celcius)
0x09: PV1 voltage in decivolts (0x0b9f = 2975 = 297.5 V)
0x0b: PV2 voltage in decivolts (0x0bf6 = 3062 = 306.2V)
0x0d: PV1 current in deciampère (0x0015 = 21 = 2.1 A)
0x0f: PV2 current in deciampère
0x11: ? 0
0x13: total operation hours (0x2840 = 10304 hours)
0x15: ? 1
0x17: energy today in decawatt hour (0x1da = 474 = 4.74 kW h)
0x19: ? a lot of zeros
0x2d: PV1 input in watt (0x288 = 648 W)
0x2f: PV2 input in watt
0x31: single phase grid in deciampère
0x33: single phase grid in decivolts
0x35: single phase grid in centihertz (0x1386 = 4998 = 49.98 Hz)
0x37: output power in watt
0x39: ? 1
0x3b: ? 0xb1cc = 45516
0x3d: payload end, 0x9a0 = 2464?
```
SolarPower Browser values after above response:
```
Operation mode: normal
Total operation hour: 10304 h

ID info
Device type: single phase inverter
VA rating: 4500
Model name: River 4500TL-D
Manufacturer: SamilPower
Serial number: DW413B8080

Input data
PV1 input: 648 W
PV2 input: 623 W
PV1 voltage: 297.5 V
PV2 voltage: 306.2 V
PV1 current: 2.1 A
PV2 current: 2.0 A

Output data
Output power: 1262 W
Energy today: 4.74 kWh
Energy total: 11105.2 kWh

Single phase
Grid: 232.4 V
Grid: 5.5 A
Grid: 49.98 Hz

Other data
Internal: 37.5 deg C
Heatsink: 0.0 deg C
Reduced: 11071.884 kg
Reduced: 333.156 kg
Reduced: 2976.194 kg
Reduced: 4442.080 kg
```
A couple more...

***

Request for historical data: `55 aa 06 01 02 00 02 10 10 01 2a`.

Bytes:
```
0x00: 55 aa 06, message identifier?
0x03: 01 02?
0x05: payload length, 2 bytes
0x07: last two digits of start year (0x10 = 16 -> 2016)
0x08: last two digits of end year (0x10 = 16 -> 2016)
0x09: end, 01 2a
```

The server responses with multiple packets:

```
0000   55 aa 06 61 00 00 8f 10 01 01 00 00 01 38 00 00  U..a.........8..
0010   00 03 00 00 00 00 30 30 3a 30 30 2c 2d 2d 2d 39  ......00:00,---9
0020   32 0d 0a 30 31 3a 30 30 2c 30 2e 30 30 20 0d 0a  2..01:00,0.00 ..
0030   30 32 3a 30 30 2c 30 2e 30 30 20 0d 0a 30 33 3a  02:00,0.00 ..03:
0040   30 30 2c 30 2e 30 30 20 0d 0a 30 34 3a 30 30 2c  00,0.00 ..04:00,
0050   30 2e 30 30 20 0d 0a 30 35 3a 30 30 2c 30 2e 30  0.00 ..05:00,0.0
0060   30 20 0d 0a 30 36 3a 30 30 2c 30 2e 30 30 20 0d  0 ..06:00,0.00 .
0070   0a 30 37 3a 30 30 2c 30 2e 30 33 20 0d 0a 30 38  .07:00,0.03 ..08
0080   3a 30 30 2c 30 2e 32 34 20 0d 0a 30 39 3a 30 30  :00,0.24 ..09:00
0090   2c 30 2e 34 30 20 17 88                          ,0.40 ..

0000   55 aa 06 61 00 00 8f 10 01 01 00 00 01 38 00 00  U..a.........8..
0010   00 03 00 00 00 01 0d 0a 31 30 3a 30 30 2c 31 2e  ........10:00,1.
0020   30 33 20 0d 0a 31 31 3a 30 30 2c 31 2e 31 37 20  03 ..11:00,1.17 
0030   0d 0a 31 32 3a 30 30 2c 30 2e 36 38 20 0d 0a 31  ..12:00,0.68 ..1
0040   33 3a 30 30 2c 30 2e 33 31 20 0d 0a 31 34 3a 30  3:00,0.31 ..14:0
0050   30 2c 30 2e 30 35 20 0d 0a 31 35 3a 30 30 2c 30  0,0.05 ..15:00,0
0060   2e 30 30 20 0d 0a 31 36 3a 30 30 2c 30 2e 30 30  .00 ..16:00,0.00
0070   20 0d 0a 31 37 3a 30 30 2c 30 2e 30 30 20 0d 0a   ..17:00,0.00 ..
0080   31 38 3a 30 30 2c 30 2e 30 30 20 0d 0a 31 39 3a  18:00,0.00 ..19:
0090   30 30 2c 30 2e 30 17 5d                          00,0.0.]

0000   55 aa 06 61 00 00 47 10 01 01 00 00 01 38 00 00  U..a..G......8..
0010   00 03 00 00 00 02 30 20 0d 0a 32 30 3a 30 30 2c  ......0 ..20:00,
0020   30 2e 30 30 20 0d 0a 32 31 3a 30 30 2c 30 2e 30  0.00 ..21:00,0.0
0030   30 20 0d 0a 32 32 3a 30 30 2c 30 2e 30 30 20 0d  0 ..22:00,0.00 .
0040   0a 32 33 3a 30 30 2c 30 2e 30 30 20 0d 0a 0a de  .23:00,0.00 ....

...
```
