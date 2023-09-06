# CTcoin ccTalk command reference

This is a description of all the commands that are implemented in the CTcoin ccTalk protocol.
Some of these commands are implementations of standard ccTalk commands as described in ccTalk documentation.
Other commands are specific to CTcoin hardware.

Some commands are not yet implemented in firmware, but are represented here for reference.

## Header 254 - Simple poll
For confirming the presence of a device on the bus address.

**Transmitted data:** None

**Received data:** ACK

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

See [Error and status message table](https://github.com/CTcoin-Development/SMART-Documentation/wiki/ccTalk-documentation-appendices#error-and-status-table) for more details.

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

## Header 242 - Request serial number
Return the device serial number in binary format.

**Transmitted data:** None

**Received data:** [Serial 0] [Serial 1] [Serial 2] …..

## Header 241 - Request software version number
Return the software version in the device. Return data format is major.minor.build for sensor, controller, and currency version (if applicable) e.g. “0.1.33/1.2.1/1.0.3EU”

**Transmitted data:** None

**Received data:** ASCII

## Header 231 - Modify inhibit status
Set the coin inhibit mask (non-volatile). The Smart Concept supports up to 30 coins at this moment, hence the 4 inhibit masks. Command will be rejected if the sensor is in store mode.

**Transmitted data:** [inhibit mask 1] [inhibit mask 2] [inhibit mask 3] [inhibit mask 4]

**Received data:** ACK

[inhibit mask 1]

Bit 0 - coin 1 ... Bit 7 - coin 8

[inhibit mask 2]

Bit 0 - coin 9 ... Bit 7 - coin 16

[inhibit mask 3]

Bit 0 - coin 17 ... Bit 7 - coin 24

[inhibit mask 4]

Bit 0 - coin 25 ... Bit 5 - coin 30

0 = coin disabled (inhibited)

1 = coin enabled (not inhibited)

## Header 230 - Request inhibit status
Request the coin inhibit mask. The Smart Concept supports up to 30 coins at this moment, hence the 4 inhibit mask bytes.

**Transmitted data:** None

**Received data:** [inhibit mask 1] [inhibit mask 2] [inhibit mask 3] [inhibit mask 4]

See [Header 231 - Modify inhibit status](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-231---modify-inhibit-status) for more details

## Header 229 - Read buffered credit or error codes
Returns history of event codes for the Smart Concept in a small data buffer. This allows a host device to poll the Smart Concept at a rate lower than that of coin insertion and still not miss any credits or other events.

**Transmitted data:** None

**Received data:** [event counter] [result 1A] [result 1B] [result 2A] [result 2B] ….

The Smart Concept holds the last 10 events to prevent a coin count from being missed by the host system. At power up the [event counter] is equal to 0. The [event counter] will reset to 1 after reaching 255 [result A] 1 to 255 – credit (coin no) 0 - error code [result B] for credits 0 - no sorter supported 1 to 8 - sorter path For [result B] error codes See [Error and status message table](https://github.com/CTcoin-Development/SMART-Documentation/wiki/ccTalk-documentation-appendices#error-and-status-table) for more information.

## Header 228 - Modify master inhibit status
Changes the master inhibit status in the peripheral device. The Smart Concept will reject all coins if inhibit is active. Command will be rejected if the sensor is in store mode.

**Transmitted data:** master inhibit status

**Received data:** ACK

Only bit 0 of transmitted byte is used.
* 0 – Smart Concept is disabled (pickup stops moving)
* 1 – Smart Concept is enabled (pickup starts, coins will be processed)
Note: The Smart Concept will automatically be disabled if there has not been any communication in more than 500ms.

## Header 227 - Request master inhibit status
Request master inhibit status in the peripheral device.

**Transmitted data:** None

**Received data:** master inhibit status

See [Header 228 - Modify master inhibit status](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-228---modify-master-inhibit-status) for more details.

## Header 184 - Request coin id
Request master inhibit status in the peripheral device.

**Transmitted data:** Coin position (1 – 30)

**Received data:** ASCII identifier

The identifier is made up as follows…

[C] [C] [V] [V] [V] [I]

CC: Standard 2 letter country code e.g. GB for the U.K. (Great Britain) as described in ccTalk appendix 10 (derived from ISO 3166-2).

VVV: Coin value in accordance with table in ccTalk appendix 3. Denoted in base units for currency.

I: Mint Issue. Starts at A and progresses B, C, D, E…

Refer to Appendix 3 in the ccTalk Generic Specification for coin naming information.

Example: GB010A for £0.10 coin, KR500A for 500.00 Korean Won coin.

## Header 116 - Modify real time clock
Sets real-time clock using the UNIX time_t value which stores the number of seconds since 1970-01-01 00:00:00, as a 4-byte unsigned integer.

**Transmitted data:** [value 1] [value 2] [value 3] [value 4]

**Received data:** ACK
## Header 115 - Request real time clock
Reads real-time clock as a UNIX time_t value which stores the number of seconds since 1970-01-01 00:00:00, as a 4 byte unsigned integer.

**Transmitted data:** None

**Received data:** [value 1] [value 2] [value 3] [value 4]
## Header 98 - Execute clean cycle
Start a cleaning cycle on the Smart Concept (not all devices support cleaning).

**Transmitted data:** None

**Received data:** ACK
## Header 97 - Request system state
Request the system state in a binary format

**Transmitted data:** None

**Received data:** [state 1] [state 2] [state 3] [state 4]
See [System status table](https://github.com/CTcoin-Development/SMART-Documentation/wiki/ccTalk-documentation-appendices#system-status-table) for more details.

## Header 95 - Modify gate enable
Modify the enabled state of the gate handling.

**Transmitted data:** [enable state]

**Received data:** ACK

Enable state 0x00 = disables | 0x01 = enabled This sets the enable state in the Smart Concept controller, which will open the gate when the pickup wheel start and close it when the wheel stops. Therefore, this only needs to be set on application startup, or after a device reboot.

*Only for systems configured with a gate system.

## Header 93 - Modify coin output
Change a coin output solenoid (if any attached/configured)

**Transmitted data:** [Output number] [state]

**Received data:** ACK
State 0x00 = deactivate | 0x01 = activate

## Header 90 - Store data
Stores coin setup data (primarily enabled state) in non-volatile memory. The command will only beaccepted, if the inhibit state is false.

**Transmitted data:** None

**Received data:** ACK

## Header 69 - Get overflow feature enabled status
Get whether the overflow feature is currently enabled on the connected device.

**Transmitted data:** None

**Received data:** 1 or 0

If the overflow feature is enabled, the highest number bag will represent the overflow container. De-
nominations that are enabled in this bag will be actively sorted by the reject solenoid.
Note that this feature requires special hardware and software configuration to function correctly.

## Header 68 - Set bag enabled coins
Set which denominations are enabled for a given bag.

**Transmitted data:** [ bag number ] [ mask 1 ] [ mask 2 ] [ mask 3 ] [ mask 4 ]

Where bag number is a number from 1 to 9 denoting the bag. And mask is a 32 bit value where each
bit determines whether the denomination with that position is enabled for the given bag. A binary 1
at bit position n enables the denomination at that position for that bag, a binary 0 disables it.

**Received data:** ACK or NACK

Will respond with NACK if invalid bag number is used.

## Header 67 - Get bag enabled coins
Get a mask of which denominations are enabled for a given bag.

**Transmitted data:** [ bag number ]

Where bag number is a number from 1 to 9 denoting the bag.

**Received data:** [ mask 1 ] [ mask 2 ] [ mask 3 ] [ mask 4 ]

Where mask is a 32 bit value where each bit determines whether the denomination with that position
is enabled for the given bag. A binary 1 at bit position n means denomination n is enabled for that
bag, a binary 0 means that it is disabled.

## Header 66 - Set bag limits
Sets the content limits for a given bag number. Content limits represent either a number of coins or a
total weight of coins given in grams.

***Note: Bag must be emptied before limits are changed, not doing so will result in failure.***

**Transmitted data:** [ bag number ] [ soft limit ] [ hard limit ]

Where:
* Bag number is a byte containing the number of the bag to modify
* Soft limit is a uint32 representing the limit at which the device will start warning about nearly
full bags.
* Hard limit is a uint32 representing the point where the bag is considered full and the device will
reject further coins.

**Received data:** ACK or NACK

ACK received if limits successfully changed. NACK received if limits not changed (likely because bag
was not empty).

## Header 65 - Get bag limits
Gets the content limits for a given bag number. Content limits represent either a number of coins or
a total weight of coins given in grams.

**Transmitted data:** [ bag number ]

Where bag number is between 1 and 9 denoting the bag.

**Received data:** [ soft limit ] [ hard limit ]

## Header 64 - Get bag contents
Gets the current contents of a given bag

**Transmitted data:** [ bag number ]

Where bag number is between 1 and 9 denoting the bag.

**Received data:** [ contents 1 ] [ contents 2 ] [ contents 3 ] [ contents 4 ]

## Header 63 - Adjust bag contents
***NOTE: This feature is currently not implemented***

Removes a number of a given denomination from bag.

**Transmitted data:** [ bag number ] [ denomination number ] [ count 1 ] [ count 2 ]

Where bag number is between 1 and 9, denomination number is the internal index of the given de-
nomination, and count is an int16 denoting the number of coins to add (if positive) or remove (if
negative).

**Received data:** ACK or NACK

## Header 62 - Clear bag
Clears the contents of bag(s)

**Transmitted data:** [ bag number ]

Where bag number is between 1 and 9. Setting to 0 clears all bags if enabled. 1 represents the
overflow bag if overflow is enabled.

**Received data:** ACK

## Header 61 - Get bags status
Gets the status of each bag in the machine

**Transmitted data:** none

**Received data:** [ bag 1 status ] [ bag 2 status ] ... [ bag 9 status ]

The status for each bag is encoded in one byte. Possible states are:
* 0 - Enabled, not full
* 1 - Disabled
* 2 - Enabled, soft limit exceeded
* 3 - Enabled, hard limit exceeded (bag full)

## Header 60 - Acknowledge bags status
Clears bag full error status.

**Transmitted data:** none

**Received data:** ACK

## Header 11 - Modify outputs
Change the state of OUT0 and OUT1 on I/O connector

**Transmitted data:** 0x00 to 0x03

**Received data:** ACK
0 = off | 1 = on

| Bit  | Description                |
|------|----------------------------|
| 0    | I/O connector OUT0 (pin 5) |
| 1    | I/O connector OUT1 (pin 7) |
| 2-7  | Reserved                   |

## Header 10 - Request inputs
Request state of input lines.

**Transmitted data:** None

**Received data:** 0x00 – 0x3F (Binary pattern)

0 = off | 1 = on

| Bit | Description                                      |
| --- | ------------------------------------------------ |
| 0   | IN1 connector                                    |
| 1   | IN2 connector (reserved for rail stop detection) |
| 2   | IN3 connector                                    |
| 3   | IN4 connector                                    |
| 4   | I/O connector IN0 (pin 1)                        |
| 5   | I/O connector IN1 (pin 3)                        |
| 6-7 | Reserved                                         |

## Header 5 - Not acknowledged (NACK)
This header will be used only for response messages, when the command was not accepted for one reason or another.
This can be caused by sending a command when the device was not expecting it (trying to save coin enabled state while transaction is running), or when attempting to access disabled features (bag related commands on unsupported versions, or devices without the feature enabled).

***NOTE: Do not send messages to the device using the not acknowledged header***

## Header 1 - Reset device
Reboot CTcoin counting unit.

***NOTE: This is not a graceful shutdown. Data may be lost, and the connection will likely be interrupted. Only use this header to recover from major errors or when potential data loss is acceptable.***

**Transmitted data:** [Reset value]

**Received data:** ACK
Reset values
* Reset value of 0 will reboot sensor
* Reset value of 1 will reboot controller
* Reset value of 2 will reboot both sensor and controller
* Any other value will respond with NACK and do nothing
