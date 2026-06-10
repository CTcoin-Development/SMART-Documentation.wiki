# Error and status table

> [!NOTE]
> Status code numbers are specified here in base 10, some systems may prefer to use base 16.
>
> The full 0-255 (0x00-0xFF) range is valid for status codes, although most are currently unused. Additional codes may be added in the future.

| No  | Description                              | Recover                  | In status |
|-----|------------------------------------------|--------------------------|-----------|
| 0   | No error                                 | -                        | X         |
| 1   | Coin rejected                            | -                        | -         |
| 2   | Inhibited coin                           | -                        | -         |
| 3   | Multiple windows                         | -                        | -         |
| 8   | Sensor userstate unknown                 | Reboot                   | X         |
| 9   | Sensor main unknown state                | Reboot                   | X         |
| 10  | Sensor coin unknown state                | Reboot                   | X         |
| 11  | Sensor not ready                         | Wait                     | X         |
| 12  | Reject coin not cleared / Sensor blocked | Observe                  | X         |
| 13  | Validation sensor not ready              | Wait                     | X         |
| 14  | Sensor blocked or turned sideways        | Unblock or turn sensor   | X         |
| 15  | Rail stop                                | Observe                  | X         |
| 24  | Reject coin repeat (possible fraud)      | -                        | -         |
| 25  | Reject slug                              | -                        | -         |
| 26  | Reject sensor blocked                    | Observe                  | -         |
| 33  | Supply voltage outside operating limits  | Observe                  | X         |
| 35  | Motor exception                          | Retry start              | -         |
| 40  | Cannot sort coin                         | Coin output path full! Use "header 62 - Clear coin path tracker" to set coin output path content to zero| -         |
| 41  | Coin path hard limit reached             | Acknowledge and/or empty | -         |
| 161 | Bowl open                                | Retry clean              | X         |
| 162 | Sensor entering store mode               | Wait                     | -         |
| 163 | Sensor leaving store mode                | -                        | -         |
| 180 | ccTalk communication timeout             | Retry                    | -         |

# System status table

| Byte | Bit | Description                                                  |
|------|-----|--------------------------------------------------------------|
| 0    | 0   | Motor 1 running                                              |
| 0    | 1   | Motor 2 running                                              |
| 0    | 2   | Motor 3 running                                              |
| 0    | 3   | Motor 4 running                                              |
| 0    | 4   | Bowl open (only devices with cleaning system)                |
| 0    | 5   | Coins in bowl (only devices with detection sensor installed) |
| 0    | 6   | Gate open (only devices with gate attached)                  |
| 0    | 7   | Power failure state                                          |
| 1    | 0   | Reserved                                                     |
| 1    | 1   | Reserved                                                     |
| 1    | 2   | Reserved                                                     |
| 1    | 3   | Reserved                                                     |
| 1    | 4   | Reserved                                                     |
| 1    | 5   | Reserved                                                     |
| 1    | 6   | Reserved                                                     |
| 1    | 7   | Clean cycle running (only devices with cleaning system)      |
| 2    | 0   | Rail stop                                                    |
| 2    | 1   | Reserved                                                     |
| 2    | 2   | Reserved                                                     |
| 2    | 3   | Reserved                                                     |
| 2    | 4   | Reserved                                                     |
| 2    | 5   | Reserved                                                     |
| 2    | 6   | Sensor blocked                                               |
| 2    | 7   | No communication to sensor                                   |
| 3    | 0   | Any coin path limit reached                                  |
| 3    | 1   | Reserved                                                     |
| 3    | 2   | Reserved                                                     |
| 3    | 3   | Reserved                                                     |
| 3    | 4-7 | Sensor state (See sensor state table)                        |

# Sensor state table
From system status table convert the last 4 bits of byte 4, to get the correct sensor state.
| No | Description                  |
|----|------------------------------|
| 0  | Sensor in count mode         |
| 1  | Sensor in test mode          |
| 2  | Reserved                     |
| 3  | Reserved                     |
| 4  | Sensor in calibration mode   |
| 5  | Sensor calibration mode done |
| 6  | Reserved                     |
| 7  | Sensor in stop mode          |
| 8  | Reserved                     |
| 9  | Sensor in store data mode    |