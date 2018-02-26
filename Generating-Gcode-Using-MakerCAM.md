Maslow (and almost all other CNC routers) use a file type called Gcode. A gcode file is a set of very simple instructions which tell the machine how to move as it cuts out your parts. There are a lot of programs out there which can generate gcode. You can find a list of free programs that our community is using [here](https://github.com/MaslowCNC/GroundControl/wiki/CAM-(G-code-generation)-programs).

These instructions will show you how to generate gcode to cut out your sled using an online gcode generating program called MakerCAM.

### Step 1: Download the files

You can download the files for the most up to date version of the sled by clicking [here](https://github.com/MaslowCNC/Mechanics/blob/master/SVG%20Files/SledFiles.zip) and using the "download" button on the right side.

{picture to download the files}

### Step 2: Open svg file in MakerCAM

Navigate to [www.MakerCAM.com](www.MakerCAM.com) in your browser, then click **File -> Open**

{picture of opening file}

### Step 3: A note about preferences

If you ever get to this step and notice that your file is not the right size especially if the file was saved from inkscape, the issue probably has to do with MakerCAM's preferences. Clicking **Edit -> Preferences** and then changing the value for **SVG Import Default Resolution** to 96 will fix the issue. You shouldn't need to do that in this case, but I want to mention it because it is a common issue.

### Step 4: Drill holes

There are three types of cutting operations that MakerCAM can do. It can
1.Drill a hole - When drilling the bit will move straight down to the target depth and then back up to drill a hole
2.Cut a profile - When cutting a profile the machine will cut around the edge of a shape on the inside or outside of a line. The width of the bit is accounted for.
3. Cut a pocket - When cutting a pocket a spiral or zigzag pattern is used to remove all of the material inside a shape

We will use all three of these operations to make the sled. Let's start with the drilling the holes. 

Select each of the eight small holes on the file by holding control and clicking on each one. Tip: It can be easier to drag a small box across each one to select them instead of clicking on them.

{photo of eight holes selected}

Then to tell MakerCAM that we want to drill a hole at each of these locations select 
