# ccTalk general description

The communication protocol implemented in the CTcoin SmartConcept is compatible with ccTalk®.
The specification used for the implementation of the protocol is as follows:

**ccTalk Serial Communication Protocol Generic Specification Issue 4.7**

ccTalk® is a serial communication protocol, developed by Coin Controls Ltd. for low transmission velocity control networks. It has been designed to allow the interconnection of different cash mechanisms (validators, hoppers, etc.) on a simple bus of two lines (one line for bidirectional data and a ground line) in its native form.
The Smart Concept supports the native interface, but also via a USB connection. The ccTalk® is an open standard and, therefore, can be used without any license fees or rights.

## Communication characteristics
The communication is asynchronous and half-duplex, that is, more than one element cannot be transmitted on the data line at the same time. The timing of the communication is standard industrial RS232. The RS232 communication has several parameters that can be configured. The CTcoin Smart Concept is configured as such:

USB: 9600 bauds, 1 start bit, 8 data bits, no parity and 1 stop bit.

Native: 9600 bauds, 1 start bit, 8 data bits, no parity and 1 stop bit.

The message format is as follows:

[ Destination address ]

[ No. of data bytes ]

[ Source address ]

[ Header ]

[ Data 1 ]

[ Data 2 ]

….

[ Data N ]

[Checksum]

Every communication is a sequence of Transmit and Reply.

***

### Destination address
The range of destination addresses goes from 0 to 255 (of which corresponds to the CTcoin SmartConcept addresses as explained below).

0: Used in messages which affect all devices.

The scope of commands supported for this is limited.

1: Address to the Machine/Host

2: Default address of the CTcoin Smart Concept

3 to 255: Address of other types of devices.

***

### Number of data bytes

Each message can contain 0 to 255 data bytes. The value indicates the number of data bytes in the message, and not the total length of the message. A value of 0 indicates that there are no data bytes attached to the message. The minimum number of bytes in a message is 5 bytes when number of data bytes is 0 and mandatory message components are included.

***

### Source address
The range of source addresses goes from 1 to 255 (which correspond to the CTcoin Smart Concept addresses as explained below).

1: Address to the Machine/Host

2: Default address of the CTcoin Smart Concept

3 to 255: Address of other types of devices.

***

### Header

The header byte range goes from 0 to 255. The “0” header value is defined as a return message and should only ever be sent by the CTcoin Smart Concept as a reply to another message. The CTcoin Smart Concept will either respond with the “0” (Return) header, or the “Negative acknowledgement” (NAK) header in case of failure (See command list for further information).

***

### Data
The range of values that each one of the data bytes can take is 0 to 255. Any data format e.g. binary, ASCII etc. may be used.

> [!NOTE]
> Unless otherwise specified, payloads containing representations of multi-byte values will split them in little-endian fashion.

**Payload add/parse examples**

*Adding a 32 bit value to payload*
```csharp
byte [] payload;
uint value = 0x12345678;

payload[0] = (byte)(value & 0xFF);         // 0x78
payload[1] = (byte)((value >> 8) & 0xFF);  // 0x56
payload[2] = (byte)((value >> 16) & 0xFF); // 0x34
payload[3] = (byte)((value >> 24) & 0xFF); // 0x12
```

*Reading a 32 bit value from payload*
```csharp
byte [] payload = [ 0x78, 0x56, 0x34, 0x12];
uint value = 0;

value = payload[0]         // 0x00000078
value += payload[1] << 8;  // 0x00005678
value += payload[2] << 16; // 0x00345678
value += payload[3] << 24; // 0x12345678
```

***

### Checksum
The checksum byte is the value needed for the modulo of the sum of all message bytes by 256 to equal 0. For example:

The message: [01][00][02][00] will be followed by checksum [253]

because 1 + 0 + 2 + 0 + 253 = 256 = 0

The message: [01][01][02][251][127] will be followed by checksum [130]

Because 1 + 1 + 2 + 251 + 127 + 130 = 512 = 0

## Timing requirements

### Timing between bytes

The maximum time between two bytes in a message is set at 50ms. The receiver in the program will reset the message and prepare to receive a new message if this limit is exceeded.

### Message reply timing
The maximum time before a command reply message is started may differ depending on the command that needs to be processed by the Smart Concept device.


### Minimum time from power up till first command

The Smart Concept has a built-in initialization system that needs to be processed before any commands will be processed. The initialization should be over after 3.5 seconds.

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
This command requests all peripheral devices for their address. The command is sent with the destination address of 0 (broadcast). To avoid collisions, the peripheral devices do not reply with a standard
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
Return the SMART controller serial number in binary format.

**Transmitted data:** None

**Received data:** [Serial 0] [Serial 1] [Serial 2] [Serial 3] [Serial 4]

The serial number can be decoded like this:
```pseudocode
serial = data[0] 
    + (data[1] << 8) 
    + (data[2] << 16) 
    + (data[3] << 24) 
    + (data[4] << 32)
```
Where `serial` is an unsigned 64 bit integer.

For the following data bytes [ 0x5A, 0x33, 0x82, 0x01, 0x00 ] the resulting serial number would be:

```pseudocode
serial = 0x9A
    + (0xCF << 8) 
    + (0x82 << 16) 
    + (0x01 << 24) 
    + (0x00 << 32)
// serial == 25350042
```
Using the format: YYWWNNNN
Where:
- YY is the year 20YY
- WW is the week number
- NNNN is the running production number

> [!NOTE]
> This serial number represents the SMART controller PCB serial number, not the entire device.
>
> Byte 4 will for all practical cases be 0, and can be safely ignored if a 32 bit container variable is more desirable. Although this may be subject to change in the future.

## Header 241 - Request software version number
Return the software version in the device. Return data format is major.minor.build for sensor, controller, and currency version (if applicable) e.g. “0.1.33/1.2.1/1.0.3EU”

**Transmitted data:** None

**Received data:** ASCII

## Header 231 - Modify inhibit status
This command enables or disables the denominations on the SmartSensor for counting, based on the coin inhibit mask transmitted.
Set the coin inhibit mask (non-volatile). The Smart Concept supports up to 30 coins at this moment, hence the 4 inhibit masks. Command will be rejected if the sensor is in store mode or the device is in counting mode (MasterInhibit)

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

**Received data:** NAK
NAK when:
- If the unit is in counting state (MasterInhibit)
- If the unit is in saving data to memory (store mode)

## Header 230 - Request inhibit status
Request the coin inhibit mask. The Smart Concept supports up to 30 coins at this moment, hence the 4 inhibit mask bytes.

**Transmitted data:** None

**Received data:** [inhibit mask 1] [inhibit mask 2] [inhibit mask 3] [inhibit mask 4]

See [Header 231 - Modify inhibit status](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-231---modify-inhibit-status) for more details

## Header 229 - Read buffered credit or error codes
Returns history of event codes for the Smart Concept in a small data buffer. This allows a host device to poll the Smart Concept at a rate lower than that of coin insertion and still not miss any credits or other events.

**Transmitted data:** None

**Received data:** [event counter] [result 1A] [result 1B] [result 2A] [result 2B] ….

The Smart Concept holds the last 10 events to prevent a coin count from being missed by the host system. 

At power up the [event counter] is equal to 0. The [event counter] will reset to 1 after reaching 255.

Each event has an A and a B byte where A describes the event type, and B contains additional information.

**If A = 0 the event is an error**, B contains the status code, see [Error and status message table](https://github.com/CTcoin-Development/SMART-Documentation/wiki/ccTalk-documentation-appendices#error-and-status-table) for more information.

**If A > 0 the event is a counted coin**, B contains the sorter path for the counted coin, (1-8 for configured units).

## Header 228 - Modify master inhibit status
Command which starts or stops a coin count, by starting the pickup wheel and setting the SmartSensor in counting mode. When master inhibit status is deactivated, the SmartSensor will reject all coins passing by the sensor.
Command will be rejected if the SmartSensor is in store mode.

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

**Transmitted data:** [value 1 (lsb)] [value 2] [value 3] [value 4 (msb)]

**Received data:** ACK

> [!NOTE]
> The real time clock is not currently used internally by the SMART controller for core functionality.
> Setting the time is therefore not mandatory.

## Header 115 - Request real time clock
Reads real-time clock as a UNIX time_t value which stores the number of seconds since 1970-01-01 00:00:00, as a 4 byte unsigned integer.

**Transmitted data:** None

**Received data:** [value 1 (lsb)] [value 2] [value 3] [value 4 (msb)]

> [!NOTE]
> The real time clock is not currently used internally by the SMART controller for core functionality.
> It may be useful if the host application does not have its own RTC.

## Header 98 - Execute clean cycle
Start a cleaning cycle on the Smart Concept (not all devices support cleaning).

**Transmitted data:** None

**Received data:** ACK
## Header 97 - Request system state
Request the system state in a binary format.

**Transmitted data:** None

**Received data:** [state 1] [state 2] [state 3] [state 4]
See [System status table](https://github.com/CTcoin-Development/SMART-Documentation/wiki/ccTalk-documentation-appendices#system-status-table) for more details. To get the sensor state convert the last 4 bits of state/byte 4.

## Header 95 - Modify gate enable
Modify the enabled state of the gate handling.

**Transmitted data:** [enable state]

**Received data:** ACK

Enable state 0x00 = disables | 0x01 = enabled This sets the enable state in the Smart Concept controller, which will open the gate when the pickup wheel start and close it when the wheel stops. Therefore, this only needs to be set on application startup, or after a device reboot.

*Only for systems configured with a gate system.

## Header 94 - Request gate enable
Request the enabled state of the gate handling.
**Note: Only for systems configured with a gate system.**

**Transmitted data:** None

**Received data:** [enable state]

Enable state 0x00 = disabled | 0x01 = enabled



## Header 93 - Modify coin output
Change a coin output solenoid enabled state (if any attached are/configured).
If one or more solenoids are enabled they will activate once a count is started with command 228 - Modify master inhibit status.
3 seconds after a count is stopped, with command 228, the enabled solenoids will deactivate again.

You can use [Header 58](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-58---get-coin-path-selector-address) to determine which solenoid address to activate for a given coin path.

**Transmitted data:** [Output number] [state]

Transmitted state 0x00 = deactivate or 0x01 = activate

Setting output number 0 to either false or true will deactivate all solenoids.

**Received data:** ACK or NAK

NAK when:
- Transmitted data is less than 2 bytes
- When the unit only has one output configured
- If the unit is already changing solenoid state
- If the unit is in counting state (MasterInhibit)

## Header 92 - Get solenoid states
Gets the current enabled state of the output solenoids.

**Transmitted data:** none

**Received data:** Solenoid state mask

The returned byte is a bitmask of the enabled states of output solenoids, with bit 1 representing output solenoid 1. 
As bit 0 is reserved for the gate.

## Header 90 - Store data
Stores coin setup data (primarily enabled state) in non-volatile memory. The command will only be accepted, if the inhibit state is false.

**Transmitted data:** None

**Received data:** ACK

## Header 69 - Get coin path output weight limited

*Only relevant when using optional internal coin output tracking*

Gets whether a given coin output path is limited by coin weight or by number of coins.

**Transmitted data:** path number

**Received data:** 0x01 for weight limited, 0x00 for number limited

## Header 68 - Get overflow feature enabled
Queries the device for the presence of the overflow feature.

**Transmitted data:** none

**Received data:** 0x01 if enabled, 0x00 if disabled

If the overflow feature is enabled, the highest number coin path will represent the overflow container. Denominations that are enabled in this coin path will be actively sorted by the reject solenoid.
Note that this feature requires special hardware and software configuration to function correctly.

The overflow path number will be the result of [header 57](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-57---get-coin-path-count).

## Header 67 - Get coin path enabled denominations
Get a mask of which denominations are enabled for a given coin path.

**Transmitted data:** [ path number ]

Where path number is a number from 1 to 9 denoting the path.

**Received data:** [ mask 1 ] [ mask 2 ] [ mask 3 ] [ mask 4 ]

Where mask is a 32 bit value where each bit determines whether the denomination with that position
is enabled for the given path. A binary 1 at bit position n means denomination n is enabled for that
path, a binary 0 means that it is disabled.

## Header 66 - Set coin path output limits

*Only relevant when using optional internal coin output tracking*

Sets the content limits for a given path number. Content limits represent either a number of coins or
a total weight of coins given in centigrams.

**Transmitted data:** [ path number ] [ soft limit LSB ] [..] [..] [ soft limit MSB ] [ hard limit LSB ] [..] [..] [ hard limit MSB ]

Where path number is between 1 and 9 denoting the path, and limits are 32 bit unsigned integers (split into 4).

**Received data:** ACK if accepted, NAK if invalid output, or output not empty.

## Header 65 - Get coin path output limits

*Only relevant when using optional internal coin output tracking*

Gets the content limits for a given path number. Content limits represent either a number of coins or
a total weight of coins given in centigrams.

**Transmitted data:** [ path number ]

Where path number is between 1 and 9 denoting the path.

**Received data:** [ soft limit ] [ hard limit ]

## Header 64 - Get coin path tracker contents

*Only relevant when using optional internal coin output tracking*

Gets the current contents of a given coin path

**Transmitted data:** [ path number ]

Where path number is between 1 and 9 denoting the path.

**Received data:** [ contents 1 (LSB) ] [ contents 2 ] [ contents 3 ] [ contents 4 (MSB) ]

## Header 63 - Adjust coin path tracked contents

*Only relevant when using optional internal coin output tracking*

***NOTE: This feature is introduced in SMART sensor firmware v2.3.0, controller firmware v1.1.0***

Removes a number of a given denomination from path.

**Transmitted data:** [ path number ] [ count 1 ] [ count 2 ]

Where path number is between 1 and 9, and count is an int16 denoting the number of coins to add (if positive) or remove (if
negative).

***NOTE: This command is not supported for outputs that track weight***

**Received data:** ACK or NAK [ Payload 0 is 0 if ACK, error code if NAK]

Error codes are:
* 10 - Path number is < 0 or > 9, or selected output is weight limited (contents of weight limited outputs cannot be adjusted).
* 20 - Adjusting the contents would exceed the output hard limit or bring the contents below 0.


## Header 62 - Clear coin path tracker

*Only relevant when using optional internal coin output tracking*

Clears the contents of coin paths(s)

**Transmitted data:** [ path number ]

Where coin path number is between 1 and 9. Setting to 0 clears all paths.

**Received data:** ACK

## Header 61 - Get coin path status

*Only relevant when using optional internal coin output tracking*

Gets the status of each coin path in the machine

**Transmitted data:** none

**Received data:** [ path 1 status ] [ path 2 status ] ... [ path 9 status ]

The status for each path is encoded in one byte. Possible states are:
* 0 - Enabled, not full
* 1 - Disabled
* 2 - Enabled, soft limit exceeded
* 3 - Enabled, hard limit exceeded (output full)

## Header 60 - Acknowledge sorting status

*[Only relevant when using optional integrated output tracking](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-intended-usage#integrated-output-tracking)*

If any output raises an Output Full error, the unit will stop operations, reject any coins currently on the rail, and refuse to resume operations. This command acknowledges the Output Full error, allowing the unit to resume operations.
Clears output full error status.

**Transmitted data:** none

**Received data:** ACK

## Header 59 - Get Denomination Weight

*Only relevant when using optional internal coin output tracking*

Gets the configured weight of a given denomination.
Weight is used for the optional internal output limiting system.
Weights are returned in centigrams (100ths of a gram), as an unsigned 16 bit integer.

**Transmitted data:** Denomination number, 1-30

**Received data:** [ Weight LSB ] [ Weight MSB ]

## Header 58 - Get Coin Path Selector Address
Gets the solenoid address that enables a given coin path.

**Transmitted data:** Coin path number, 1-9

**Received data:** Address, 2-8

## Header 57 - Get Coin Path Count
Gets the number of configured coin paths.

**Transmitted data:** none

**Received data:** Number of configured coin paths, 0-9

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

## Header 5 - Not acknowledged (NAK)
This header will be used only for response messages, when the command was not accepted for one reason or another.
This can be caused by sending a command when the device was not expecting it (trying to save coin enabled state while transaction is running), or when attempting to access disabled features (commands on unsupported versions, or devices without the feature enabled).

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
* Any other value will respond with NAK and do nothing
