**Note: These instructions are a work in progress. This note will be removed once I have confirmed that the instructions work. Update: after following these instructions I've decided that this approach isn't very easy and I think there is a better way. I'm not going to take this page down, but please know that these instructions are in teh process of being re-written so there is a disconnect in the middle between my first and second take on writing them.**

Note, if you are looking for the part of the instructions that just disappeared you can find them [here](https://github.com/MaslowCNC/Mechanics/wiki/How-To-Assemble-The-Temporary-Frame---Old). I apologize for changing the plan midway in, I know a lot of you are already in progress.

# Why A Self Assembling Design

One of the main goals of the Maslow project is to make a CNC router which is affordable, simple to use, and which can be built by anyone who is interested in building things. To keep the cost of shipping down, Maslow has to ship in a small box and get bigger when it arrives. To keep it accessible we couldn’t count on the person assembling the machine to have special skills or access to special tools. The solution is that Maslow relies on the one tool we know you have which is Maslow itself. Maslow has to build itself. 3D printers have been self replicating for years, we took it one step further and made Maslow build itself from scratch (with some help from you). 

# How The Process Works
It’s actually pretty simple (and you know how we love simple). You attach the motors to the corners of a sheet of plywood. Attach the chains to the handles of your router and you have a primitive version of Maslow, capable of cutting the parts needed to build the rest of the machine. As far as we know, Maslow is the first machine to work like this. As always, your feedback about what we can do to make the process smoother is welcome.

{add new photo of temporary frame assembled}

# Assembling The Frame

### Step 1: Buy Parts
Buy two sheets of 3/4inch (18mm) plywood, two red bricks, and three 10 foot 2x4s. The dimensions of these parts are not critical. We understand that the weight of bricks and dimensions of lumber can very significantly from one part of the world to another so we've done our best to create a design which works with those constraints.

![parts to buy](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/parts.jpg)

### Step 2: Collect Tools
To assemble your machine you will need a Philips screwdriver, a saw capable of cutting a 2x4, and a pair of pliers. A power drill is nice, but not necessary.

If you have a drill, pilot holes for all of your screws is very strongly recommended. A pilot hole will help to reduce the chance of wood splitting and make driving screws much easier. [How to make a pilot hole](http://www.wikihow.com/Make-a-Pilot-Hole).

Woodworking tip: Rub candle wax into the screw threads to provide lubrication.

![tools](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Tools.jpg)


### Step 3: Cut 2x4s
Cut the two 10' 2x4s to the correct length segments. From your two 2x4s you will need to make pieces of the following lengths. 

| Number Needed | Length (cm) | Length Inches | 
|---------------|:-----------:|:-------------:|
|       2       |     26.5    |      10.4     |
|       2       |     63.5    |       25      |
|       2       |    146.5    |     57.75     |
|       2       |    41.25    |     16.25     |
|       2       |    ~27.0    |     ~10.5     |

None of these lengths is a critical dimension. The design does not rely on the ends of the cuts being perfectly square. The dimensions of the piece left at the end of cutting are particularly non-critical.

These pieces will form the legs of the machine like this:

![leg diagram](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/LegDiagram.JPG)

We recommend cutting both ten foot 2x4s like this:

![2x4 lengths](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/How%20to%20cut%20up%202x4.JPG)

![parts cut](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/parts%20cut.jpg)

### Step 4: Get the 3 Hardware Bags
You will need the parts in these bags.

(insert photo of hardware bag)

### Step 5: Create top brace
Attach two 25in (63.5cm) 2x4 sections to the 10 foot 2x4 approximately 32 inches in from each end using six of the long wood screws provided. If you have a drill, drilling pilot holes are a good idea. The exact dimension is not critical, but try to make it even.

![top brace together ](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/top%20bar%20together.jpg)

### Step 6: Attach top brace to plywood
Attach the top brace to the sheet of plywood with approximately a 12in (30cm) gap between the top of the plywood and the bottom of the 2x4 using ten of the short wood screws provided. 

![top bar mounted](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/top%20bar%20in%20place.jpg)

### Step 7: Stand it up
Stand the sheet of plywood vertically so that the 2x4 assembly is on top. This is much easier with the help of a second person.

{insert photo of frame stood vertically}

### Step 7: Attach the motor bracket
Attach the motor brackets to the 2x4s in the upper corners using the wood screws provided. The front of the bracket should be flush with and parallel to the 2x4.

![Bracket installed](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/bracket%20installed.jpg)

**This is as far as I have gotten on my second pass through the instructions. I will keep going tomorrow morning. The process will be largely the same as what is described below with two exceptions. The chains will probably not need to be shortened, and the dimensions entered in the Ground Control settings will be different.**

### Step 8: Attach the motor
Attach the motor to the bracket using the small screws. Note that each screw comes with a compression washer.

![attaching motor](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Attaching%20Motor.jpg)

### Step 9: Attach the sprocket
Attach the sprocket using the set screw and the included Allen wrench. [Blue Loctite](https://www.lowes.com/pd/LOCTITE-Multipurpose-Adhesive/50083054) or other removable thread locker is VERY strongly recommended for metal-to-metal connections that 'move,' to prevent loosening by vibration and motion. The thread locker doesn't need to be added at assembly time -- it can be added later by putting a dot of the liquid on top of the set screw, and it will 'wick' into the threads. But if you add the locker later also give the set screw an additional tightening.

![attaching sprocket](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Attaching%20Sprocket.jpg)


### Step 10: Attach Cup Hook to top of Plywood Sheet
Attach 1 Cup Hook (found in the Small Hardware Bag) to the top left corner of the sheet of plywood below and slightly to the right of the motor shaft.

![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Adding%20top%20cup%20hook.jpg)

### Step 11: Attach 2 Cup Hooks to bottom of Plywood Sheet
Place one in the corner and the other roughly 3 inches (7 centimeters) to the right of the first.

![adding bottom cup hooks](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Adding%20Bottom%20Cup%20Hooks.jpg)

### Step 12: Shorten Chain
Because we are building a smaller version of the machine, we don't want to use the full chain length. Measure in approximately 27 inches (68 centimeters) from the end of the chain then attach 1 of the circular cotter pins to that point in the chain. The circular cotter pins can be found in the Medium Hardware Bag.

![measuring chain](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Shortening%20Chain.jpg)

### Step 13: Attach chain
Hook the circular cotter pin in the chain on the top cup hook with the longer segment of chain hanging to the left side of the cup hook. Let the left side of the chain hang down approximately 2 feet and then loop it back up to wrap over the Motor Sprocket.

![chain top](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Chain%20closeup%20of%20top.jpg)

![chain overview](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Chain%20overview.jpg)

### Step 14: Assemble chain tensioner
Place the Chain Sprocket into the left hanging side of the chain, then place the S-hook through the hole in the sprocket. Finally, place the pulley on the lower segment of the S-Hook. All of these items can be found in the Small Hardware Bag.

![chain tensioner](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Chain%20tensioner.jpg)

### Step 15: Tie the Stretchy String
Because we are building a smaller version of the full machine we will need to shorten the bungee. Measure approximately 21 inches (53 centimeters) from one end of your Stretchy String. Fold the Stretchy String over at this point and tie a basic knot, leaving a loop (photo shown below). Note, you will need to untie this knot later to use the full bungee so don't tie it too tight.

![shortening bungee ](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Shortening%20bungee.jpg)

### Step 16: Place Pulley on the inner bottom Cup Hook
The bungee will run over this pulley to tension the chain.

![add cable pully](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Adding%20cable%20pully.jpg)

### Step 17: Attach the Stretchy String at all points
Hook the tied loop of the Stretchy String to the Cup Hook at the top of the plywood. Pull the longer end down toward the inner bottom Cup Hook. Wrap the Stretchy String around the Pulley on the inner bottom Cup Hook. Loop the Stretchy String back up to the Pulley on the S-Hook. Loop the Stretchy String over the Pulley on the S-Hook, then pull the Stretchy String to the outer bottom Cup Hook and tie it to this cup hook. 

![bungee tied top](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Bungee%20hooked%20top.jpg)
![chain tension bungee](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Chain%20tensioner%20bungee.jpg)
![bungee tied](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Bungee%20tied.jpg)
![system overview](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Chain%20system%20overview.jpg)

### Step 18: Repeat

Repeat steps #7-#17 symmetrically on the right side of the machine.

{Picture of complete assembly}

You have now completed building the basic version of the machine. In the next step we will use it to cut out parts for the full version.
