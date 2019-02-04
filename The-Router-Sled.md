**[MaslowCNC](https://github.com/MaslowCNC) Wiki:** [Electronics](https://github.com/MaslowCNC/Electronics/wiki) | [Firmware](https://github.com/MaslowCNC/Firmware/wiki)
| **[Mechanics](https://github.com/MaslowCNC/Mechanics/wiki)** | [Software](https://github.com/MaslowCNC/GroundControl/wiki)| [Community Garden](https://github.com/MaslowCNC/CommunityGarden/wiki)


## Router Sled considerations:


  While the default instructions for the Router Sled [as explained here](https://github.com/MaslowCNC/Mechanics/wiki/How-To-Assemble-The-Frame/) are the most current suggested design, please note that the optimal configuration of the Router Sled is still in flux as of this writing (7/16/17). 
  
Multiple paths of research are being undertaken by many MaslowCNC users and this page attempts to explain the issues at play, and possible solutions that may improve the MaslowCNC Router Sled part. 

[Chain Alignment](https://github.com/MaslowCNC/Mechanics/wiki/_new#chain-alignment-with-the-work-surface) | [CoG](https://github.com/MaslowCNC/Mechanics/wiki/_new#router-sled-center-of-gravity) | [Friction](https://github.com/MaslowCNC/Mechanics/wiki/_new#minimizing-friction-between-router-sled-and-work-surface) | [Torque](https://github.com/MaslowCNC/Mechanics/wiki/_new#torque-at-router-sled-attachment-points) | [Weight](https://github.com/MaslowCNC/Mechanics/wiki/_new#router-sled-weight)
  
--- 
### Chain alignment with the work surface.

  It is important that the chains remain in the same plane to each other, and parallel to the work surface. This  minimizes friction on the gear/motor assembly and keeps consistent pressure from the Router Sled on to the work surface.  
  
  If the chain is severely out of alignment there can be excessive torque exerted on the motors, motor mounting points and the arm assembly. Similarly, if the chain is out of alignment, it is also possible that the Router Sled will not maintain full contact with the work surface, jump or cut to inconsistent depths, or cause a recessed countersink to become snagged on the work surface.
  
  Further, when different thickness of stock is used, it is possible that it might be necessary to move the chain attachment points to restore this alignment. 
  
*  MaslowCNC can cut standard thickness plywood (6-18mm) without any adjustment beyond the initial setup.
* When cutting much thicker stock, the chain attachment points on the Router Sled may need to be moved lower, towards the surface of the sled. 
* When cutting thinner stock, chain attachment points to the Router Sled may need to be moved higher on the sled mounting brackets, away from the surface of the sled
   
---
### Center of Gravity (CoG).
  
  Accurately measuring and calculating the Router Sled's Center of Gravity (CoG) is important both to maintain the Router Sled flush with the work surface, and for accuracy of the motor control, and the machine overall.
  Errors cause by the CoG being wrong will show up as distortions in positioning in the bottom corners of the workspace.
  
--- 
### Minimizing Sled Friction 

  It is important that this contact point be as friction free as possible, as well as a smooth surface, free of any interior pockets that could possibly snag a corner of newly cut, or outer edges of the work surface. 
  
  It is also important to keep any exposed counter sinks, or holes, free of sawdust and any other debris. This could further increase the friction between the Router Sled and work surface, or lift the Router Sled off of the work surface. 
 
  Multiple MaslowCNC builders and developers are currently (7/16/17) experimenting with different materials for the Router Sled's surface contact with the work surface, however the current design of simply rounding over the plywood Router Sled's outer edge and making sure that any counter sinks for mounting points keep hardware clear of the work surface is currently the recommended standard. 

  Once a compellingly more efficient design has been adopted this document should be updated. 
  
---
### Torque, at Router Sled attachment points.

  It is important to minimize any torque that can occur at the chain attachment points to the Router Sled. Multiple MaslowCNC developers are working on mechanical solutions, as well as via software compensation, it is possible that the eventual solution to this problem will increase MaslowCNC's overall accuracy. 
  
---
### Router Sled weight.
  
  Router Sled weight is the primary means of maintaining a flush connection to the work surface and maintaining accuracy at the outer edges of the full 4'x8' work surface.  
  
  With regards to flushness to the work surface a great deal of weight isn't completely necessary, but an underweight or over-weight sled may not sit flush on the work surface. 
  
  With regards to accuracy, once one chain is fully extended (with the Router Sled in the opposite bottom corner of the work surface) sufficient weight in the router Router Sled currently is most important to maintain accuracy. 
  
  Unfortunately, when in the opposite situation near the top of the work surface, Router Sled weight creates torque on the chains that can have similar detrimental effects on accuracy. 
   
  Ideal sled weight currently is somewhere near 18lbs (8.2 KG), as described in the Assembly instructions, but developers and builders have experimented with weights much lower, approaching only the weight of the Ridgid 22002 router and sled alone. (approx 8-9lbs (3.6-4.1 KG)
  
  Sled weight isn't a huge problem, and the standard design is sufficient, but operators should be aware of these considerations when determining the amount of weight they add (as bricks or other forms of weight) to their Router Sled. 