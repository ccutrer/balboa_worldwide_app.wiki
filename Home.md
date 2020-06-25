# Related Repositories
* C++: https://github.com/MHotchin/BalboaSpaComms
* NodeJS: https://github.com/rsrawley/spaControl
* NodeRed/HomeKit: https://github.com/ntableman/Balboa-Spa-HomeKit
* Python: https://github.com/garbled1/pybalboa
* TypeScript/HomeKit: https://github.com/vincedarley/homebridge-plugin-bwaspa

# Serial Protocol Decoding
This section of the wiki is a sounding board for decoding of the serial protocol, and the verified/agreed upon results posted to [protocol.md](https://github.com/ccutrer/balboa_worldwide_app/blob/master/doc/protocol.md).  Please help determine the purpose of each message, and each byte in each message by posting byte streams and their context.

## Byte Order
* Messages begin and end with a delimiter byte, 0x7E.
* The first data byte is the message length (in bytes, not including the delimiters), with a minimum of 0x05.
* The second data byte has been detected as one of 0x0A, 0x10, 0xFE, or 0xFF.  This is possibly a "source address" of the sender, as the main board accepts any value.  Possible mappings:
  * 0x0A = WiFi Module
  * 0x10 = Top Side Panel
  * 0xFE = ??
  * 0xFF = Main Board
* The third data byte is usually 0xBF, but sometimes 0xAF.  The main board accepts either ina request, but not other values (not fully explored).
* The last data byte is a CRC-8 checksum of the previous "data" bytes
* The fourth data byte is the message type (status update, set temperature request, etc.)
* Data bytes after the fourth are "arguments" that vary based on the message type

## Message Types
Clients are essentially devices on the RS-485 bus other than the Main Board, such as Top Side Panels and WiFi Modules.
| Type Code | Assumed Name | Sender | Length | Arguments |
| --------- | ------------ | ------ | ------ | --------- |
| 0x07 | Toggle Item Request | Client | 7 | Item Code, 0x00 |
| 0x13 | Status Update | Main Board @ 3.3 Hz | 28 | TODO |
| 0x20 | Set Temperature Request | Client | 6 | Temperature (in deg F) |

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
