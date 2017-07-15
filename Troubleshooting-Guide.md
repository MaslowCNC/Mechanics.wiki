**[MaslowCNC](https://github.com/MaslowCNC) Wiki:** [Electronics](https://github.com/MaslowCNC/Electronics/wiki) | [Firmware](https://github.com/MaslowCNC/Firmware/wiki)
| **[Mechanics](https://github.com/MaslowCNC/Mechanics/wiki)** | [Software](https://github.com/MaslowCNC/GroundControl/wiki)| [Community Garden](https://github.com/MaslowCNC/CommunityGarden/wiki)

This guide is a starting place to identify and solve issues with your machine. If you encounter and solve an issue which not covered here, and you think you could save some time for the next person please add it!

|                        Issue                          |                         Try:                                |
| ------------------------------------------------------|------------------------------------------------------------:|
| Motors don't move                                     |  Run **Actions->Test Motors**                               |
| All motors fail test                                  |  Check power, check that power is plugged into Maslow shield, not the arduino|
| One motor fails test                                  |  Swap motors to see if problem moves with motor, if not try swapping the motor cables to see if problem moves with cable. Check that motors are in the correct plugs              |
| Seeing "unable to resolve position" error             |  Run **Actions->Calibrate Chain Lengths**                   |
| Inaccurate cutting after previously accurate test shape (you may have had subsequent chain slippage) |  Redo **Actions->Calibrate Chain Lengths**                   |
| Timeout Errors uploading firmware             |  Make sure to quit GroundControl                  |