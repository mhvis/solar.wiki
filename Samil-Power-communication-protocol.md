This document describes my findings on the TCP communication protocol used when talking with a Samil Power inverter over the network. The inverter used while deciphering is SolarRiver 4500 TL-D. This protocol probably also applies to SolarRiver TL, SolarRiver TL-D and SolarLake TL series inverters (since these also work with [SolarPower Browser V3](http://www.samilpower.com/downloads_single.php?id=1)). Feel free to update this with own findings. If you can confirm that it works for your inverter, than that's also nice to add.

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

To do.