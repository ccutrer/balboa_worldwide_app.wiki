# Related Repositories
* C++: https://github.com/MHotchin/BalboaSpaComms
* NodeJS: https://github.com/rsrawley/spaControl
* NodeRed/HomeKit: https://github.com/ntableman/Balboa-Spa-HomeKit
* Python: https://github.com/garbled1/pybalboa
* Python/HomeAssistant: https://github.com/plmilord/Hass.io-custom-component-spaclient
* TypeScript/HomeKit: https://github.com/vincedarley/homebridge-plugin-bwaspa

# Serial Protocol
This section of the wiki is a sounding board for decoding of the serial protocol, and the verified/agreed upon results posted to [protocol.md](https://github.com/ccutrer/balboa_worldwide_app/blob/master/doc/protocol.md).  Text between question marks indicate unknown,  uncertain, or unverified items. Please help determine the purpose of each message, and each byte in each message by posting byte streams and their context in the Examples section.

## Physical Layer
The internal serial bus is [RS-485](https://en.wikipedia.org/wiki/RS-485) at 115200 baud, 8 bits per byte, no parity, 1 stop bit (115200/8-N-1).  The plug connector is a [Molex 430250400](https://www.molex.com/molex/products/part-detail/crimp_housings/0430250400) (or equivalent, see [here](https://www.amazon.com/gp/product/B07Z7X5KW1) or [here](https://www.amazon.com/gp/product/B00S6AEMN2)), with the pinout shown below.  Wire colors may vary.  Connections may be added by connecting to open receptacles on the Main Board, or using [Y-splitters](https://spacare.com/BalboaWaterGroupWi-FiY-CableSplitter25657.aspx).  Be sure to keep the wires twisted and/or wrapped to reduce noise injection.
| Pin | Signal |
| --- | --- |
| 1 | RS-485 B (TX+/RX+/D+)
| 2 | Supply (+12 to 15VDC)
| 3 | Return (0VDC)
| 4 | RS-485 A (TX-/RX-/D-)

## Message Structure
* Messages begin and end with a delimiter byte, 0x7E.
* The first data byte is the message length (in bytes, not including the delimiters), with a minimum of 0x05.
* The second data byte has been detected as one of 0x0A, 0x10, 0xFE, or 0xFF.  This is possibly a "source address" of the sender, as the main board accepts any value.  Possible mappings:
  * 0x0A = WiFi Module
  * 0x10 = Top Side Panel
  * 0xFE = ??
  * 0xFF = Main Board
* The third data byte is usually 0xBF, but sometimes 0xAF.  The main board accepts either in a request, but not other values (not fully explored).
* The last data byte is a CRC-8 checksum of the previous "data" bytes
* The fourth data byte is the message type (status update, set temperature request, etc.)
* Data bytes after the fourth are "arguments" that vary based on the message type

## Message Types
Clients are essentially devices on the RS-485 bus other than the Main Board, such as Top Side Panels, WiFi Modules, or the App.
| Type Code | Assumed Name | Sender | Length | Arguments |
| --- | --- | --- | --- | --- |
| 0x00 | ?? | ? @ 1 Hz | 5 | |
| 0x04 | ?? | Client | 5 | |
| 0x05 | ?? | Main Board | 8 | ?? |
| 0x06 | ?Ready for Client message? | Main Board @ 60 Hz | 5 | |
| 0x07 | ?Nothing to Send? | ?Top Side Panel? @ 60 Hz | 5 | |
| 0x11 | Toggle Item Request | Client | 7 | Item Code, 0x00 |
| 0x13 | Status Update | Main Board @ 3.3 Hz | 28 | [(see below)](#status-update) |
| 0x20 | Set Temperature Request | Client | 6 | Temperature in &deg;F |
| 0x21 | Set Clock Request | Client | 7 | Hours, Minutes |
| 0x22 | Settings Request | Client | 8 | 3-byte Setting Code |
| 0x23 | Filter Cycles Response | Main Board | 23 | TODO |
| 0x24 | Information Response | Main Board | 25 | TODO |
| 0x26 | Preferences Response | Main Board | 23 | TODO |
| 0x27 | Set Preferences Request | Client | 7 | Preference Code, Preference Value |
| 0x28 | Fault Log Response | Main Board | 15 | TODO |
| 0x2B | GFCI Test Response | Main Board | 6 | Result |
| 0x2E | TODO | Main Board | 11 | TODO |
| 0x92 | Set WiFi Settings Request | App | 106 | TODO |
| 0x94 | ?? | ?? | 29 | TODO |
| 0xE0 | Toggle Sensor A/B Temperatures | Client | 6 | 0x03 |

### Toggle Item Request
Type Code: 0x11

Length: 7

Arguments: Item Code, 0x00
| Item Code | Item |
| --- | --- |
| 0x04 | Pump 1 |
| 0x05 | Pump 2 |
| 0x06 | Pump 3 |
| 0x07 | Pump 4 |
| 0x08 | Pump 5 |
| 0x09 | Pump 6 |
| 0x0C | Blower |
| 0x0E | Mister |
| 0x11 | Light 1 |
| 0x12 | Light 2 |
| 0x16 | Aux 1 |
| 0x17 | Aux 2 |
| 0x3C | Hold Mode |
| 0x50 | Temperature Range (Low/High) |
| 0x51 | Heat Mode (Ready/Rest) |

### Status Update
Type Code: 0x13

Length: 28 ?or 32?

Arguments:
| Byte | Name | Description/Values |
| --- | --- | --- |
|  0 | Hold Mode | 0=OFF, 5=ON, ?0x14, 0x17? |
|  1 | Priming Mode | 0=OFF, 1=ON, ?0x04, 0x05, 0x42? |
|  2 | Current Temperature | Temperature in &deg;F, 0xFF if unknown |
|  3 | Clock: Hour | 0-23 |
|  4 | Clock: Minute | 0-59 |
|  5 | Heating Mode | 0=Ready, 1=Rest, 3=Ready-in-Rest |
|  6 | ?? | 0 |
|  7 | ?? | 0 |
|  8 | ?? | 0 |
|  9 | Flags Byte 9 | Temperature Scale, Clock Mode, Filter Mode [(see below)](#flags-byte-9) |
| 10 | Flags Byte 10 | Heating, Temperature Range [(see below)](#flags-byte-10) |
| 11 | Flags Byte 11 | Pumps 1-4 Status [(see below)](#flags-byte-11) |
| 12 | Flags Byte 12 | Pumps 5-6 Status [(see below)](#flags-byte-12) |
| 13 | Flags Byte 13 | Circulation Pump Status, Blower Status [(see below)](#flags-byte-13) |
| 14 | Flags Byte 14 | Lights 1-2 Status [(see below)](#flags-byte-14) |
| 15 | Mister | 0=OFF, 1=ON |
| 16 | ?? | 0 |
| 17 | ?? | 0 |
| 18 | ?? | 0 |
| 19 | ?Clean-up Cycle? | ?0x00=N/A, 0x04=OFF, 0x0C=ON? |
| 20 | Set Temperature | Temperature in &deg;F |
| 21 | A/B Temps | 0=OFF, 1=ON |
| 22 | ?? | 0 |
| 23 | ?? | 0 |

?For 32-byte messages, byte 24 is somehow related to heating mode?

#### Flags Byte 9
| Bits | Flag | Values |
| --- | --- | --- |
| 0 | Temperature Scale | 0=&deg;F, 1=&deg;C |
| 1 | Clock Mode | 0=12-hour, 1=24-hour |
| 3-4 | Filter Mode | 0=OFF, 1=Cycle 1, 2=Cycle 2, 3=Cycle 1 and 2 |
| 5-8 | ?? | 0 |

#### Flags Byte  10
| Bits | Flag | Values |
| --- | --- | --- |
| 0-1 | ?? | 0 |
| 2 | Temperature Range | 0=Low, 1=High |
| 4-5 | Heating State | ?0-2? |
| 6-7 | ?? | 0 |

#### Flags Byte  11
| Bits | Flag | Values |
| --- | --- | --- |
| 0-1 | Pump 1 Status | 0=OFF, 1=Low, 2=High |
| 2-3 | Pump 2 Status | 0=OFF, 1=Low, 2=High |
| 4-5 | Pump 3 Status | 0=OFF, 1=Low, 2=High |
| 6-7 | Pump 4 Status | 0=OFF, 1=Low, 2=High |

#### Flags Byte  12
| Bits | Flag | Values |
| --- | --- | --- |
| 0-1 | Pump 5 Status | 0=OFF, 1=Low, 2=High |
| 2-3 | Pump 6 Status | 0=OFF, 1=Low, 2=High |
| 4-8 | ?? | 0 |

#### Flags Byte  13
| Bits | Flag | Values |
| --- | --- | --- |
| 0 | ?? | 0 |
| 1 | Circulation Pump Status | 0=OFF, 1=ON |
| 2-3 | Blower Status | 0=OFF, 3=ON |
| 4-7 | ?? | 0 |

#### Flags Byte  14
| Bits | Flag | Values |
| --- | --- | --- |
| 0-1 | Light 1 Status | 0=OFF, 3=ON |
| 2-3 | Light 2 Status | 0=OFF, 3=ON |
| 4-8 | ?? | 0 |

## Examples
Please use this section to post examples with the context in which they were collected.  It is easier to decode with more data!  Please try following the same format, with the delimiters and checksums removed for clarity.
***
```
Spa Pack: CSTBP1C3 (56117-04)
Main Board: CSTBP1C (56118-03)
Expansion Board: 2RELAYS (55865)
Top Side Panel: TP900
DIP Switches (1-10): 0100000000
Connection: Raspberry Pi with JBtek RS-485 USB Adapter

Seen @ 60Hz:
05 10 BF 06 (Thought to be the Main Board's "your turn to send")
05 10 BF 07 (~2ms later, or 40 degrees phase shift...maybe for a second client?)

Seen @ 1Hz:
05 FE BF 00
```
***
