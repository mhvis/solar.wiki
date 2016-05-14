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

Request: `55 aa 01 03 02 00 00 01 05`, response after 2 seconds:

```
0000   55 aa 01 83 00 00 47 31 20 20 34 35 30 30 56 31  U.....G1  4500V1
0010   2e 33 30 52 69 76 65 72 20 34 35 30 30 54 4c 2d  .30River 4500TL-
0020   44 00 20 53 61 6d 69 6c 50 6f 77 65 72 00 20 20  D. SamilPower.  
0030   20 20 20 44 57 34 31 33 42 38 30 38 30 00 00 00     DW413B8080...
0040   00 00 00 56 31 2e 33 30 56 31 2e 33 30 32 11 88  ...V1.30V1.302..
```

***

Request: `55 aa 01 00 02 00 00 01 02`, response after 2 seconds:

```
0000   55 aa 01 80 00 00 1b 00 01 02 04 05 09 0a 0c 11  U...............
0010   17 18 1b 1c 1d 1e 1f 20 21 22 27 28 31 32 33 34  ....... !"'(1234
0020   35 36 04 7e                                      56.~
```

***

Requests: `55 aa 01 09 02 00 00 01 0b` and `55 aa 01 02 02 00 00 01 04`.

Response directly after second request: `55 aa 01 89 00 00 04 55 0c 00 00 01 ee`

***

Request: `55 aa 04 00 02 00 00 01 05`.

Direct response:
```
0000   55 aa 01 82 00 00 36 01 77 0b b5 0b e0 00 15 00  U.....6.w.......
0010   14 00 00 28 40 00 01 01 da 00 00 00 00 00 00 00  ...(@...........
0020   00 00 00 00 00 00 00 00 00 00 00 00 00 02 90 02  ................
0030   79 00 38 09 14 13 86 04 fe 00 01 b1 cc 09 c3     y.8............
```

Other message after 2 seconds:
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