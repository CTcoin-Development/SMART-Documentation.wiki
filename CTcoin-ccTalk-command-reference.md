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