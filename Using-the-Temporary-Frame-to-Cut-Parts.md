**Note: I'm not super pleased with how attaching the chains to the router directly works, I think we can do better. aalbinger had a great idea in this [forum thread](http://www.maslowcnc.com/forums/#!/general:starter-sled) that I think outlines a better approach. This page will probably be updated tomorrow to use his approach.**

We will now use this temporary frame to cut the parts for the larger final frame. In the process we will learn the basics of how to setup and operate the machine.

### Step 1: Reconnect electronics.
If you unplugged your motors to install them on the frame, plug them in again now. Additionally, plug the USB back into your computer.

### Step 2: Open Ground Control.
Launch the Ground Control program

### Step 3: Connect to the machine
In Ground Control, click **Actions -> Ports**. Select your machine then click **Connect**. The port will look different on different computer types. On Linux and Mac computers it will say something like 'dev/tty/...". 

![connect](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Connect.JPG)

### Step 4: Attach chains
The machine needs to know the lengths of the chains accurately, however the encoders measure changes in the chain length. To make accurate cuts the machine needs to know the length of the chains, and the easiest way to do this is to start with a length of zero. Hook the first link of each chain over the sprocket in the 12:00 o'clock position.

![chain on top](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Hooking%20chain%20on%20top.jpg)

### Step 5: Measure correct chain lengths
**Note: when doing this step the chain may get caught on the sprocket and become tangled because it has no load. Gently pulling it can prevent this.** In Ground Control click Actions -> Calibrate Chain Lengths. This will measure out a known length of chain. It will do this on the left motor first, and then on the right. Keep an eye on the chains during this process to ensure that they don't become tangled.

### Step 6: Build a temporary sled
This part is still a little fuzzy. You will want to construct a temporary sled as described in this [forum thread](http://www.maslowcnc.com/forums/#!/general:starter-sled) . Detailed instructions and PDF plans download coming soon. You can find a my temporary draft of a printable template [here](https://github.com/MaslowCNC/Mechanics/blob/add-temp-sled/tempSled.pdf).

### Step 7: Update Machine Dimensions
Because we have built a smaller version of the machine than normal, we need to update the machine settings. Do this by clicking the **Settings** button in Ground Control. Update the settings for your router, do not copy the ones shown below exactly because they may not match your machine's real  world dimensions. Be careful with using 0 as a value because it can cause strange behavior with the machine's internal calculations.
![update settings](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Settings.JPG)

### Step 8: Center the machine
The machine will now use update dimensions to calculate it's position. Clicking the **Home** button repeatedly will allow the machine to center itself. Note the large position error ring which shrinks as the machine gets closer to the correct location.

![Centering the machine](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/temp%20sled.jpg)

You have now built a primitive form of your Maslow machine just good enough to cut out the parts to build the full machine. Be sure to follow all of the safety instructions which came with your router while operating it. 

### Step 9: Open The Sled Gcode
Little bit stuck here. This step needs to be about downloading the gcode for the sled from https://github.com/MaslowCNC/Mechanics/tree/master/Gcode but GitHub doesn't make it easy to download just one file. Maybe in the morning I will be able to find an easier way.

If you are using a quarter inch bit this is the file you want to download and use https://raw.githubusercontent.com/MaslowCNC/Mechanics/master/Gcode/Sled-QuarterInchBit.nc

### Step 11: Cut the sled


### ...to be continued...