# General installation

1. Plug the CTcoin SMART coin acceptor into a PC using a USB-B to USB-A cable.

2. Connect your application to the device using the settings described [here](https://github.com/CTcoin-Development/SMART-Documentation/wiki/CTcoin-ccTalk-command-reference#communication-characteristics).

## Windows

You may need to install drivers for the USB-Serial converter. You can find the drivers on [Silicon Labs' website](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads).

Once installed, find the the dual serial device in Windows Device Manager:

![image](https://github.com/CTcoin-Development/SMART-Documentation/assets/94459949/b7972236-eedf-46cc-b684-121f81abf5b1)

**The COMxx number will vary depending on how many VCOM devices have previously been attached to the PC**

The CTcoin coin acceptor exposes a ccTalk API on the `Silicon Labs Dual CP2105 USB to UART Bridge: Standard COM Port` device.

For automated port detection, you can look in the Windows registry for the key `Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USB\VID_10C4&PID_EA70&MI_01\HW_ID\Device Parameters`
Where `HW_ID` is variable from device to device.

You might also have success by looking at the output of the `chgport` terminal command. This is untested.

## Linux

Drivers should not be necessary on linux as they seem to have been a part of the kernel since version 2.6.12 (2005-06-18).

The device should appear as `dev/ttyUSBx`.

You can determine which device hosts the ccTalk API by running `udevadm info -a /dev/ttyUSBx | grep "Standard Com Port"` which will only return a value for the ccTalk device.

```bash
// Correct port
$ udevadm info -a /dev/ttyUSB1 | grep "Standard Com Port"
    ATTRS{interface}=="Standard Com Port"

// Incorrect port
$ udevadm info -a /dev/ttyUSB0 | grep "Standard Com Port"
```
