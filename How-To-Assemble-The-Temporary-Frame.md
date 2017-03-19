**Note: These instructions are a work in progress. This note will be removed once I have confirmed that the instructions work. The photos in these instructions currently show the machine being built from OSB (oriented strand board) instead of regular plywood. This is because I want to work out the process once with a piece of wood which doesn't matter, then go back and take the pictures again with regular plywood.**

# Why A Self Assembling Design

One of the main goals of the Maslow project is to make a CNC router which is affordable, simple to use, and which can be built by anyone who is interested in building things. To keep the cost of shipping down, Maslow has to ship in a small box and get bigger when it arrives. To keep it accessible we couldn’t count on the person assembling the machine to have special skills or access to special tools. The solution is that Maslow relies on the one tool we know you have which is Maslow itself. Maslow has to build itself. 3D printers have been self replicating for years, we took it one step further and made Maslow build itself from scratch (with some help from you). 

# How The Process Works
It’s actually pretty simple (and you know how we love simple). You attach the motors to the corners of a sheet of plywood. Attach the chains to the handles of your router and you have a primitive version of Maslow, capable of cutting the parts needed to build the rest of the machine. As far as we know, Maslow is the first machine to work like this. As always, your feedback about what we can do to make the process smoother is welcome.

![temp frame overview](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Temp%20Frame%20Overview.jpg)

# Assembling The Frame

### Step 1: Buy Parts
Buy two sheets of 3/4inch (18mm) plywood, two red bricks, and three 10 foot 2x4s. The dimensions of these parts are not critical. We understand that the weight of bricks and dimensions of lumber can very significantly from one part of the world to another so we've done our best to create a design which works with those constraints.

![parts to buy](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/parts.jpg)

### Step 2: Collect Tools
To assemble your machine you will need a Philips screwdriver, a saw capable of cutting a 2x4, and a pair of pliers. A power drill is nice, but not necessary.

![tools](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Tools.jpg)

### Step 3: Set aside parts we don't need now
Set aside one sheet of plywood, one 10' 2x4, and both bricks. We will need these parts later, but for now they are in the way.

### Step 4: Cut 2x4s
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

### Step 5: Get the 3 Hardware Bags
You will need the parts in these bags.

(insert photo of hardware bag)

### Step 6: Create temporary motor mounting points
Attach the approximately 10.5 inch (27cm) pieces left from the cutting process to the upper corners of the plywood using the provided short wood screws. If you have access to a drill, drilling pilot holes for the screws can help prevent the wood from splitting.

![temp motor mount](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Motor%20Mount%20Point.jpg)

### Step 7: Attach the motor bracket
Attach the motor brackets to the 2x4s in the upper corners of the sheet of plywood using the wood screws provided. The front of the bracket should be flush with the sheet of plywood.

![](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Motor%20Bracket.jpg)

### Step 8: Attach the motors
Attach the motors to the brackets using the small screws. Note that each screw comes with a compression washer.

![attaching motor](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Attaching%20Motor.jpg)

### Step 9: Attach the sprockets
Attach the sprocket using the set screw and the included Allen wrench.

![attaching sprocket](https://github.com/MaslowCNC/Mechanics/blob/master/Documentation/Attaching%20Sprocket.jpg)

First complete Steps 10-17 on the left side of your sheet of plywood, then the right.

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


You have now completed building the basic version of the machine. In the next step we will use it to cut out parts for the full version.
