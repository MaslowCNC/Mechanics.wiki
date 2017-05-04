We will now use the temporary frame and temporary sled to cut the parts for the larger final frame. In the process we will learn the basics of how to setup and operate the machine.

### Step 1: Reconnect electronics.
If you unplugged your motors to install them on the frame, plug them in again now. Additionally, plug the USB back into your computer.

### Step 2: Open Ground Control.
Launch the Ground Control program

### Step 3: Connect to the machine
In Ground Control, click **Actions -> Ports**. Select your machine then click **Connect**. The port will look different on different computer types. On Linux and Mac computers it will look different `dev/tty/...` 

![connect](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Connect.JPG)

### Step 4: Setup machine dimensions (video)

Maslow needs to have an accurate understanding of it's dimensions for the internal calculations to be able to accurately relate the motion of the motors to the routers movements. This [video](https://www.youtube.com/watch?v=VWqbb3J3UW8) will walk you through measuring your machine's dimensions, precisely measuring out the chain, and calibrating the motors. 

The first step is to open the machine settings and enter your machine's dimensions.

![settings](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Settings.JPG)

We will test our calibration later on to make sure everything is correct.

### Step 5: Calibrate chain lengths

Maslow needs to know how long it's chains are when you first set it up. Rather than ask you to measure the chains directly which could be difficult, Maslow will measure it's own chains. To do this hook the first link of each chain on to the motor sprockets in the twelve o'clock position. Then click **Actions->Calibrate Chain Lengths**. 

![hook chain on top](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Calibrate%20Chains%20Setup.jpg)

![calibrate chain lenths button](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Calibrate%20Chain%20Lengths%20Menu.JPG)

### Step 6: Load second sheet of plywood to cut

Attach the second sheet of plywood to the frame, ready to cut. This can be done with 'C' clamps or wood screws in the corners.

![Load plywood to cut](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Load%20Plywood%20To%20Cut.jpg)

### Step 7: Attach Sled

Attach the temporary sled to the chains using the large cotter pins. Clicking the 'Home' repeatedly in Ground Control will return the sled to the center of the plywood sheet.

![sled hung](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Sled%20Hung.jpg)

### Step 8: Calibrate motors

Maslow needs to calibrate it's motors to the weight of your router and sled. It to start the automatic calibration process click **Actions -> Calibrate Motors**.

![Calibrate motors ](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Calibrate%20Motors.JPG)

### Step 9: Download the g-code files

Download the Gcode files [here](https://github.com/MaslowCNC/Mechanics/blob/master/Gcode/All%20Gcode%20Files.zip). Unzip the folder and take a look at the files inside. Each file lists a bit size that it is meant to be cut with, this is because gcode takes into account the size of bit you are using to make sure parts are the correct size. If the size of bit you are using is not available, make a request for by filing an issue or posting in the forums and we will add it, or you can generate your own G-code using the .svg files available [here](https://github.com/MaslowCNC/Mechanics/blob/master/SVG%20Files/AllPartsSVG.zip).

### Step 10: Check the calibration

Before we start cutting parts, it's important to be sure that the calibration we did in Step 4 is correct. To do that we're going to cut a test shape with a known size, then measure it to make sure everything is correct. Open the **Test Shape** file in the gcode folder in Ground Control by clicking **Action -> Open File**. Our test shape is a 6 inch square, with a circle inside it. If you would like to use a different size bit for this step #11 can guide you through the process of generating gcode. It should look like this when you open it in Ground Control:

![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Test%20Shape%20in%20GC.JPG)

Next, cut the test shape. You can use a piece of scrap wood if you have one for this. You can start the cutting program by clicking the *Run* button.

If when you cut your test part it does not come out perfectly square, we can use the information about how it is distorted to dial in the machine calibration. The most critical dimension is the **Distance Between Sled Mounting Points** measurement. If your test shape is tall and narrow, reduce the value entered for the distance between sled mounting points. If it is short and wide, increase the value and try again. It can help to take notes on which values you have tried. Repeat this process until your achieve a square, then we're ready to cut out the temporary sled.

![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Tuning%20Calibration.jpg)

_Note: If you come back later and re-cut the test shape for calibration and you see distortion when previously you didn't, you may have slipped chain links (i.e. you have different number chain links between your sled and the motor shafts when in sled is in center position). Before you adjust **Distance Between Sled Mounting Points**, re-run through the measuring of chain lengths step!_

### Step 10: Plan the layout

Before we start cutting parts, let's think for a second about where we want to cut each part to them to make them all fit.

You can plan to place your parts any way you would like, but I'm going to place mine like this:

![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/All%20Parts%20Laid%20Out.JPG)

### Step 11: Generate g-code

Next, we need to generate g-code to let us cut the parts for the rest of the machine. We are going to generate gcode for our parts using the website www.MakerCAM.com and the .svg files available [here](https://github.com/MaslowCNC/Mechanics/blob/master/SVG%20Files/AllPartsSVG.zip). You can find a complete walk through for how to generate gcode for each part [here](https://github.com/MaslowCNC/GroundControl/wiki/Generating-G-Code-Using-www.MakerCAM.com)

![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Cutting%20Parts%20With%20Temporary%20Frame/Gcode%20in%20GC.JPG)


### Step 12: Move to where you want to cut

Move the router to where you want to begin cutting the part. Notice that when the gcode file loads it is positioned above and to the right of the center of the sheet. Move the router to slightly below and to the left of where you would like to cut the part using the **arrow buttons**.
![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Cutting%20Parts%20With%20Temporary%20Frame/Move%20Machine%20Over.JPG)

### Step 13: Re-position the G-code

Re-position the gcode to the current position of the router by clicking the **Define Origin** button in Ground Control. Note that the part will now be cut up and to the right of where the router is.

![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Cutting%20Parts%20With%20Temporary%20Frame/Gcode%20Moved%20Over.JPG)

### Step 14: Cut the part

You are now ready to cut your part. You can begin the cut when you are ready by pressing the **Run** button. You can re-position the design on your wood by moving the machine using the arrow buttons and then clicking the **Define Origin** to move the design to the router's current location. It's a good idea to do a practice run before cutting the part with the router off to get a feel for the process, or cut a practice part from some scrap wood.

### Step 15: Repeat

Repeat steps 11-15 for each of the parts of the frame.

![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Cutting%20Parts%20With%20Temporary%20Frame/All%20Parts%20Cut.jpg)

Notes on this process: When I was using the temporary sled and temporary frame to cut parts, the small size of the temporary sled was an ongoing issue that needed attention. When cutting a part close to where another part had been cut the temporary sled had a tendency to want to tilt into the opening, but could be guided by placing both hands on the router handles. I did this process without first attaching the z-axis which was somewhat tedious.

Using the temporary frame and sled, not all of my parts were of the best quality. I would recommend proceeding to constructing the final frame, then re-cutting any parts that you think could be improved. For example, one of the corners of the temporary sled caught while I was cutting this bracket resulting in a large gash. 

![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Cutting%20Parts%20With%20Temporary%20Frame/Part%20With%20Gash.jpg)

Now we are ready to proceed to assembling the final frame! Instructions can be found [here](https://github.com/MaslowCNC/Mechanics/wiki/How-To-Assemble-The-Frame).