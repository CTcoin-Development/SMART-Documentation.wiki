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

***This section is relevant for CTcoin models with selectable routing, either non sorting (CTcoin Basic/Compac 2x models), or sorting (CTcoin Basic/Compac units with multi-bagging solenoids***

As discussed in the section [Coin output routing](https://github.com/CTcoin-Development/SMART-Documentation/wiki/List-of-CTcoin-concepts#coin-output-routing), CTcoin units can be outfitted with a set of solenoids to affect which outputs are accessible.

<details>
<summary><b>Structure and procedure</b></summary>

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
</details>

## Integrated output tracking
***This section is relevant when using the optional integrated coin output tracking***

All up-to-date CTcoin SMART units will be preconfigured by CTcoin to report where each coin of each denomination is output.
For standard sorting units, this will simply be the output number of the deflector, and will never change unless the unit is reconfigured.

It's also possible to configure the unit with alternative output paths for each denomination, such as when the unit has selectable coin routing via solenoids, or an overflow system.
In these cases, it's possible to either permanently route denominations to the overflow output (this is commonly used for denominations that are difficult to sort by diameter), or to use the overflow output as a backup output for situations where another output cannot accept additional coins.

The following sections will describe how to use this system.

<details>
<summary><b>Read configuration</b></summary>

### Load output tracking configuration

Once the connection has been established to the unit, your application should read the output tracking configuration of the connected device.
The following are the relevant commands to execute, in no particular order:

* [Header 67 - Get coin path enabled denominations](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-67---get-coin-path-enabled-denominations) reads which denominations are enabled for a given output path. Each bit of the returned pattern refers to a known denomination. A set bit means that the given output accepts that denomination. A pattern of 0 means that this output is disabled.
* [Header 68 - Get overflow feature enabled](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-68---get-overflow-feature-enabled) returns whether the overflow feature is enabled for the connected unit. If this feature is enabled, the highest numbered enabled output is the overflow output. This will typically be output 5 for a CTcoin Basic/Compac 04O, and output 9 for a CTcoin Basic/Compac 08O.
* [Header 69 - Get coin path output weight limited](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-69---get-coin-path-output-weight-limited) can be used to determine if an output is limited by weight (1), or by number of coins (0).
* [Header 65 - Get coin path output limits](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-65---get-coin-path-output-limits) is used to get the limits of a given output, which will either be the number of coins accepted, or the weight in centigrams accepted, before the output is considered full.
* [Header 59 - Get Denomination Weight](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-59---get-denomination-weight) returns the weight of a given denomination in centigrams. A 0 response means this has not been configured for the unit.

Any output with a hard limit of 0 is treated as having no limit.

Use any relevant combination of the above commands to get a representation of your device's capabilities. It's suggested that these are only loaded once upon connection, as they are not intended to change (apart from output limits, which are user configurable).

</details>

<details>
<summary><b>Status commands</b></summary>

### Read output tracker status information

Unlike the configuration described above, the output states are expected to change during operations, mostly as outputs reach their configured limits.
If any output reaches its configured soft limit during counting, its status will change. Reaching the configured hard limit will change the output's status, and raise an error event that needs to be addressed.

The output tracker states can be monitored with the following commands:

* [Header 64 - Get coin path tracker contents](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-64---get-coin-path-tracker-contents) gets the current contents (either weight or number of coins) of a given output tracker. This may make sense to check occasionally, or on application restart to get an up-to-date initial count.
* [Header 61 - Get coin path status](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-61---get-coin-path-status) returns a set of 9 bytes, each containing a status code for one output. This can be used to get a quick overview of the fill status of each output, or to identify which output an error code relates to. It may make sense to check this regularly, or only when an output triggers a filled error.

</details>

<details>
<summary><b>Situational commands</b></summary>

These commands are used to change the state or configuration of the output tracking system, which may be needed in some cases.

* [Header 60 - Acknowledge sorting status](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-60---acknowledge-sorting-status) if any output raises an **Output Full** error, the unit will stop operations, reject any coins currently on the rail, and refuse to resume operations. This command acknowledges the **Output Full** error, allowing the unit to resume operations. Use this command if another output path has been configured to accept the unsortable denomination(s). If no other paths can accept the denominations, either set those denominations to be rejected, or clear an output before continuing.
* [Header 62 - Clear coin path tracker](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-62---clear-coin-path-tracker) is used to clear an output tracker, setting its contents to 0. Use this command once the coin container has been replaced or emptied.
* [Header 66 - Set coin path output limits](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-66---set-coin-path-output-limits) can be used to modify the limits of an output. If soft limit is set to 0, status will not change until hard limit is reached. If both limits are set to 0, output will accept any number of coins, and will never be considered full. Command will be rejected if output is not cleared. Remember to follow this with a save command if you want the changes to persist after a device restart.
* [Header 63 - Adjust coin path tracked contents](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#header-63---adjust-coin-path-tracked-contents) adjusts the tracked contents of an output. This can be used to subtract coins from the tracked amount if the output is a hopper, or to add additional coins to an output without running them through the machine. **NOTE: Adjusting the contents does not affect counted coins, and will not trigger coin counted events. Use with care, as any changes to the contents are final, there is no integrated rollback procedure.**

</details>