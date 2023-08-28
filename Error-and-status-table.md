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
| 14  | Sensor blocked                           | Observe                  | X         |
| 15  | Rail stop                                | Observe                  | X         |
| 24  | Reject coin repeat (possible fraud)      | -                        | -         |
| 25  | Reject slug                              | -                        | -         |
| 26  | Reject sensor blocked                    | Observe                  | -         |
| 33  | Supply voltage outside operating limits  | Observe                  | X         |
| 35  | Motor exception                          | Retry start              | -         |
| 40  | All bags full                            | Empty bags               | -         |
| 41  | Bag hard limit reached                   | Acknowledge and/or empty | -         |
| 161 | Bowl open                                | Retry clean              | X         |
| 162 | Sensor entering store mode               | Wait                     | -         |
| 163 | Sensor leaving store mode                | -                        | -         |
| 180 | Controller-sensor communication timeout  | Retry                    | -         |