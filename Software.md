## CTcoin SmartSuite

SmartSuite is CTcoin's application for configuration of CTcoin SMART units, and demonstrating operations.

You can find the latest release in the partner section <a href="https://www.ctcoin.com/partner/" target="_blank">on our website</a>.

Manual and usage guide are under development.

### Prerequisites
**Windows**

Silicon Labs CP210x driver can be found <a href="https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads" target="_blank">here</a>, and must be installed for the device to work.

**Linux**

Support for the Silicon Labs CP210x USB-Serial converter has been included in the Linux kernel since version 2.6.12.
It may be necessary to add the user to the *tty* and *dialout* groups:

```bash
sudo usermod -a -G tty <USER_NAME>
sudo usermod -a -G dialout <USER_NAME>
```

### OS Support

SmartSuite is developed and primarily tested under Microsoft Windows 10/11 (64-bit). Current versions will primarily target this platform.

Windows 32-bit releases will eventually be available publicly.

Linux x86(-64) releases will be available once functionality has been properly validated.

**NOTE: There is a potential known issue in SmartSuite v0.10.x+ that causes communications issues with the CTcoin SMART units on systems with AMD Ryzen processors. This is likely caused by USB port management systems, but hasn't been resolved yet.**

### CTcoin SMART firmware support

SmartSuite is designed for the latest versions of CTcoin firmware, and may have issues running with older firmware versions.

This may result in application crashes or other unexpected behavior. Please contact support if you encounter these issues and we'll work with you on finding a solution.