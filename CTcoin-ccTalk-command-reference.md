# CTcoin ccTalk command reference

## Header 253 - Address poll
This command requests all peripheral devices for their address. The command is sent with the desti-
nation address of 0 (broadcast). To avoid collisions, the peripheral devices do not reply with a standard
ccTalk message but reply with the byte of the address with a delay that is proportional to the value of
the address. The delay is specified to be (4 * device address)

**Transmitted data:** 0x00 0x00 0x01 0xFD 0x02

**Received data:** Address
## Header 251 - Address change
Change the device address on the bus

**Transmitted data:** New address (2 – 255)

**Received data:** ACK

## Header 248 - Request status
Request status on the Smart Concept.

**Transmitted data:** None

**Received data:** Status

See [Error and status message table](https://github.com/CTcoin-Development/SMART-Documentation/wiki/Error-and-status-table) for more details.

## Header 246 - Request manufacturer identification
Request the manufacturer identification string.

**Transmitted data:** None

**Received data:** ASCII: “CTcoin”

## Header 245 - Request equipment category
The standard equipment category identification string is returned.

**Transmitted data:** None

**Received data: ASCII:** “Coin Acceptor”

## Header 244 - Request product code
Return the device product code string. The return string will depend on which Smart Concept device
is attached.

**Transmitted data:** None

**Received data:** ASCII