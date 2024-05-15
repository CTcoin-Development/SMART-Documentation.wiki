*This section will be updated with known potential issues and their solutions as they are found or reported*

## Windows serial port communications issues
The operating system is in charge of assigning COM port numbers to devices as they are attached. We have occasionally observed that these will be assigned incorrectly, which can cause communications issues with CTcoin SMART units on PCs that have been connected to multiple CTcoin SMART units, such as development machines. This issue has never been reported for deployed units, nor has it been observed on linux.

The issue appears to be with the operating system, but can be mitigated by manually reassigning the COM port names and restarting the PC. Alternatively, tools exist to clear the COM port registration.