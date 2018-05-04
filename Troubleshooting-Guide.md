**[MaslowCNC](https://github.com/MaslowCNC) Wiki:** [Electronics](https://github.com/MaslowCNC/Electronics/wiki) | [Firmware](https://github.com/MaslowCNC/Firmware/wiki)
| **[Mechanics](https://github.com/MaslowCNC/Mechanics/wiki)** | [Software](https://github.com/MaslowCNC/GroundControl/wiki)| [Community Garden](https://github.com/MaslowCNC/CommunityGarden/wiki)

This guide is a starting place to identify and solve issues with your machine. If you encounter and solve an issue which not covered here, and you think you could save some time for the next person please add it!

|                        Issue                          |                         Try:                                |
| ------------------------------------------------------|------------------------------------------------------------:|
| Motors don't move                                     |  Run **Actions->Test Motors**                               |
| All motors fail test                                  |  Check power, check that power is plugged into Maslow shield, not the arduino|
| One motor fails test                                  |  Swap motors to see if problem moves with motor, if not try swapping the motor cables to see if problem moves with cable. Check that motors are in the correct plugs              |
| Seeing "unable to resolve position" error             |  Run **Actions->Calibrate Chain Lengths**                   |
| Inaccurate cutting after previously accurate test shape (you may have had subsequent chain slippage) |  Redo **Actions->Calibrate Chain Lengths** |
| Timeout Errors uploading firmware                     |  Make sure to quit GroundControl                            |
| Connection timed out error                            | * Download latest versions of Ground Control and firmware; load blink sketch to arduino; install GC and firmware <br> * re-route your USB cable away from the power cord <br> * add RF chokes to your power cord <br> * turn off all power-saving options on your laptop to prevent loss of power to the USB port (Hint: some may be in BIOS) |
| Sled tips (not flat against work piece)               | Adjust height of sled connections to chain                  |
| Sled veers off course during cut                      | * Check for anything that could pull on the sled: a lip on the work piece, something catching the cord or vacuum hose <br> * Check the gcode file for anomalies <br> * Reduce the depth of the cut <br> * Try a different (sharper) router bit <br> * Wax sled surface <br> * Check balance of sled by holding sled by chains and seeing if the top or bottom tilts toward work piece |
| Lose power or USB connection during a cut              | Losing power while the machine is moving is going to mess up your home position. The position is saved to nonvolatile memory two seconds after the machine stops so a power outage while the machine is stopped won’t cause any loss of position <br> When you turn the computer back on and launch Ground Control the file you were cutting and it’s position on the sheet will be saved. To resume the cut you will need to do Actions -> Calibrate Chain Lengths Automatic to restore the home position. You can then use these buttons: <br> ![buttons](https://discourse-cdn-sjc2.com/standard11/uploads//maslowcnc/original/2X/4/43e594d6b18e6f7102a1dbadac779690d7a32963.png) <br> to fast forward through the file until the point you want to resume. |

# Bad Cuts
| Description                        | Picture                                  | Cause & Solution                    | 
| -----------------------------------|------------------------------------------|------------------------------------:|
| ‘hooking’ on horizontal cuts at the top of the build area | ![hooking](https://discourse-cdn-sjc2.com/standard11/uploads/maslowcnc/optimized/2X/5/5922d5f2b5fb31118ab6f8df3cefbe01dba684a1_1_666x499.jpg) | sled too heavy or power supply not keeping up<br><br>try lowering the feed rate, check voltage of power supply when it happens, check if what happens for left-to-right vs right-to-left, and top-to-bottom vs bottom-to-top cuts |
| downward cut wanders instead of being straight |                | sled sticks<br><br>sand it, wax it, add a layer of HDPE |
| square corner is rounded<br> squiggly vertical line<br> (typically lower corner of work area) | ![rounded](https://discourse-cdn-sjc2.com/standard11/uploads/maslowcnc/optimized/2X/c/cab5cbcd3b80dad639b6410d7da681f72da4170c_1_375x500.jpg) | sled sticking <br><br> reduce feed rate<br> sand/wax sled<br> make work area more vertical |