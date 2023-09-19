# CTcoin SMART hardware/software features
This section describes the currently available add-ons to the standard coin-counting functionality of CTcoin SMART units.

Some of these features require additional hardware, others do not, some features are optional add-ons, and some are required to achieve a certain functionality.

# Coin output routing
Standard CTcoin SMART units (Basic/Compac 01) only have one destination for accepted coins, which is a mixed-coin output chute.

We also offer a variety of different configurations for coin routing as configurations for our standard units.

This section will describe the concepts involved, and give a high level overview of how to use the functionality when integrating into your applications.

## Types of output routing

CTcoin offers standard sorting units (Basic 05/09, Compac 08, among others), where coins will be sorted into a number of output chutes by diameter, using a set of deflectors placed along the coin rail.

Multi-output non-sorting units are also available (Basic 22/24/28, Compac 22, among others) where all coins are deposited into one container at a time, with the ability to redirect to new outputs as containers are filled.

We also offer Multi-output sorting units, where one or more denomination can be sorted to additional outputs as containers fill, by activating secondary deflectors.

Finally, CTcoin offers overflow functionality, which can be used to selectively route coins to a special output. This functionality can be used to accurately sort otherwise tricky to sort coins, or as a backup container in case other containers are full.

## General info on coin paths

For the purposes of this documentation, a coin path is any path that the coin may take once it has been counted. These paths are accessed either by deflectors, solenoid activated deflectors, or active sorting (currently only overflow).

A coin path may lead to a bag, box, hopper, or some other container, but that is outside of the scope of the CTcoin unit.

Numbering of coin paths is from the path farthest from the sensor, increasing with proximity to the sensor.
The smallest coin will usually be sorted into the path with the lowest number. This is the case for all CTcoin SMART devices.

A CTcoin SMART device will currently have a maximum of 9 sorter paths.

The overflow functionality will use the first path after the sensor. The path number of the overflow container will vary depending on the hardware configuration, but will always be the highest available path number.

If configured to do so, the CTcoin SMART concept will determine the sorting path of counted coins, which will be reported along with coin accepted events in the event buffer. A sorting path for a given coin does not guarantee that it can actually be found in the associated output however, as the device cannot actually track the physical coin, nor is active sorting supported other than for overflow.

## CTcoin built-in sorting configuration
CTcoin SMART units have built in software support for tracking how many coins have gone to each output.
Each coin path is configured with a set of accepted coins, for example:
A standard Euro configuration for a Basic 09 will assign one of the 8 euro denominations to each path, with one left disabled.

This lets the unit accurately report where it thinks each counted coins has been deposited.

Each path can also have a set of limits applied.

As an alternative to this system, implementers can build their own output tracking system. See the [coin routing](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-intended-usage#coin-routing) section under the **Intended usage** page.

### Hard limit
If the tracked output of any path reaches or exceeds the configured hard limit, a **Coin output full** error will be raised, which will cause the unit to stop operations.

Once this limit has been reached for any coin path, the unit will refuse to accept any coins, until new space has been made available for the denominations that would be sorted into that path.

### Soft limit
The soft limit is an optional extra limit that can be applied to any path. Exceeding this limit will not raise an error, but it will cause the path's status to change from **Normal** to **Soft limit**.

Implementers can use this limit as a warning that the machine will reach the hard limit soon. This could be used to let the user finish a current deposit, and then disable deposits until the machine is emptied.

### Weight or coin based limits
The above limits can either be interpreted as a limit on the number of coins allowed through a coin path, or as a limit on the total weight deposited through that path.

This can be configured as a parameter alongside the limit levels.

### CTcoin preconfiguration
The configuration of sorting units will be done by CTcoin for each ordered unit, depending on the customer's requirements.

This configuration includes a number of settings:
* Number of coin paths available (depending on hardware)
* Which paths accept which denominations (based on customer wishes and physical limits)
* Tuning of overflow functionality
* Weights of configured denominations

The CTcoin API allows implementers access to the following functionality:
* Configuration and reading of path limits as well as a path's weight/coin number limit setting
* Reading of path accepted denomination configuration
* Reading of number of coin paths
* Reading of enabled state of overflow feature
* Clearing of paths' tracked outputs
* Removing a number of coins from a path's tracker **UPCOMING** (useful when unit can pay out coins)
* Clearing a **Coin output full** error
* Reading path tracker contents
* Reading path statuses