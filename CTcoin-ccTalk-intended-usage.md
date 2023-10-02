## General

CTcoin suggests frequently polling the device for updated information about its state.

Poll [Header 97 - Request system state](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-97---request-system-state) to see if there are any issues present that would prevent the device from starting. Calling [Header 248 - Request status](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-248---request-status) can tell you the specific error code that may be present.
These commands should be used throughout operations to ensure the device is functioning correctly, and is in the correct state (such as the motors actually running during a count).

[Header 229 - Read buffered credit or error codes](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-229---read-buffered-credit-or-error-codes) should be used during a transaction to read the contents of the internal buffer, where recognized coins and new errors are reported. Polling the buffer every 100 ms during a transaction should be sufficient to ensure up to date information.

[Header 10 - Request inputs](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-10---request-inputs) can be used to poll the device for the current state of its inputs. This could be used to detect the triggering of a door switch, or the influx sensor.

## Accepting coins

Start accepting coins by setting [Master inhibit state to 1](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-228---modify-master-inhibit-status).

The pickup wheel will start, and the sensor will begin accepting coins. It's normal for the pickup wheel to occasionally reverse direction for a moment. This is done if the device has not detected a coin for a few seconds, in an attempt to shake any stuck coins loose.

To avoid issues that might arise from a connection issue between the PC and the unit, the CTcoin SMART unit will automatically stop accepting coins if it doesn't receive a command for 500 ms.

Monitor the event buffer for incoming coins or error events with [header 229](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-229---read-buffeed-credit-or-error-codes). Create a loop where this check runs regularly, we suggest every 100 ms, which will keep the connection to the unit alive, and make sure any events are detected.

**NOTE: CTcoin uses an event buffer with space for 10 events, other manufacturers use different event buffer sizes**

It may also make sense to monitor other device information like [device status](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-248---request-status) to check for any errors, [device state](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-97---request-system-state) for other device information, or [input state](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-10---request-inputs) if using any of the digital inputs e.g. for door switches.

When you wish to stop accepting coins, set master inhibit to 0.

## Coin routing

As discussed in the section [Coin output routing](https://github.com/CTcoin-Development/SMART-Documentation/wiki/List-of-CTcoin-concepts#coin-output-routing), CTcoin units can be outfitted with a set of solenoids to affect which outputs are accessible.

These solenoids are accessed using [ccTalk header 93](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-93---modify-coin-output). Setting any solenoid active using this command will cause it to activate the next time the unit starts counting.

For multi-output sorting units, it makes sense for multiple solenoids to be active at a time, while multi-output non-sorting units should only have one solenoid active at at time.

You can use ccTalk [header 92](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-92---get-solenoid-states) to see the current state of the output solenoids.

### Solenoid addresses
CTcoin SMART units support up to 8 solenoids, which it uses for input gate/conveyor control, and output routing, these are addressed as output 1-8.
Address 1 is reserved for the gate/conveyor feature, so coin routing solenoids are addressed 2-8.

Each output solenoid will be associated with a given output path, which it will allow access to when that solenoid is activated.

For a CTcoin x28 unit, the output addresses will be:

| Output no        | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|------------------|---|---|---|---|---|---|---|---|---|
| Solenoid address | 0 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 0 |

Note that output 9 is inactive here.
For a CTcoin x09 with four multi-output denominations:

| Output no        | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|------------------|---|---|---|---|---|---|---|---|---|
| Solenoid address | 0 | 2 | 0 | 3 | 0 | 4 | 0 | 5 | 0 |

Note that output 1 will always have address 0, as it is the default output, and cannot be directly controlled.

An output can be queried for its solenoid address with [header 58](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-58---get-coin-path-selector-address), a 0 response here means that access to that output is controlled by another output.

CTcoin configures all output paths for a given unit during production. You can query an outputs allowed denominations using [header 67](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-67---get-coin-path-enabled-coins).
You can also query the unit for the number of configured outputs with [header 57](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-57---get-coin-path-count).

### Suggested implementation
Startup: 
1. Query unit for number of configured coin paths *n* - [header 57](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-57---get-coin-path-count).
2. Query unit output path 1 -> n for mask of enabled denominations - [header 67](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-67---get-coin-path-enabled-coins).
3. Query unit output path 1 -> n for solenoid addresses - [header 58](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-58---get-coin-path-selector-address).
Use this information to configure your application's internal coin tracking.

Once the output container is considered full, use header 93 to set a solenoid active that accepts those coins
