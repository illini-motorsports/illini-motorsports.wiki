# Introduction
This will serve as the concise set of ideals that we will strive to follow. This is not meant to be informative. One must first research each topic covered here before one can expect to get anything meaningful from this list. The purpose of this list is to keep track of only the most important steps in the process of designing and manufacturing.

# To Resolve
* How to systematically size board caps
* Simulation to verify functionality of board layout

# Board Technical

## Ground
* Minimally unsplit ground pour on both sides of board
  * Solid ground plane with power plane would be overkill for our application where the highest frequency signal we are dealing with is 1 Mbps on CAN
* Tie unconnected areas together with vias

## Traces
* Separate analog and digital signals
* Try to keep all power traces within a single layer
  * Remember vias can only flow so much current
* Avoid 90 degree corners on traces for better manufacturability
* Keep power traces as large as possible within reason (50 mils generally)
* Keep high frequency signals away from low frequency signals

## Pours
* 12 mil separation
* Don’t use thermals
* Allow orphans

## Caps
* Location of high frequency decoupling caps depends on whether power and ground planes planes are being used and if so the spacing between them
* Size caps based on board requirements
* Place bulk caps near power supply
* Place decoupling caps on same side of board as the IC they are for
* Check DC bias effect on capacitance of chosen capacitors (for ceramic X7R will be the best option)

## Crystals
* Ensure there’s a ground pour around a crystal and its associated pins
* Place the crystal near is associated oscillator pins
* Confirm correct load caps
  * Must use variable cap when fine tuning a timer oscillator
  * C1 = C2 = (Cl - Cstray) * 2
* Don’t run sensitive signals underneath the crystal
* Keep away from heat sources
  * Crystals are very sensitive to changes in temperature (operating frequency can change over a large temperature range)
* place on same side of board as the microcontroller or chip being used with

## IC I/O
* Unused PIC I/O pins should be configured as outputs and driven to logic low
* Unused IC input pins should be pulled up to VCC or pulled down to VSS

## Power Dissipation
* When bolting on a heatsink
  * place mica between heatsink and IC
  * use thermal grease on both sides of mica
* Copper on board can act as a heatsink
* Larger enclosures can dissipate more heat
* Keeping ambient temperature in check is critical for correct IC operation

## DRC
* 8mil between traces and space
* 12 mil via size
* 10 mil minimum trace size when possible
* Use tented vias for best readability of silkscreens

# Eagle/Board General
* Use Label only when necessary in the layout
* Leave room for head of bolt on mounting holes
* Make zip tie holes in the board for wire strain relief when neccessary

# CAN
* Nodes can be at most 1 foot from the bus
* For 1Mps bus must be under 40m in length
* Using full speed of bus may result in less reliable communication
* Shield and/or twist wires
* Use split termination to reduce noise (sets up a simple low pass filter)
  * Reference VDD/2 if possible with transceiver or resistors

# Harnessing
* EMI/RFI protection on cam and crank sensor, RS232, CAN bus and wheel speed signals (all high frequency signals will benefit from using a twisted shielded pair)
  * Twisted wires
  * Shielded wires
    * Ground only at one point for each shielded pair
* Tie together the wire bundles with braided nylon lacing cord
* Use labels or colored wires for easy troubleshooting
* Avoid solder joints at all costs
* Use epoxy on heatshrink junctions and on boots
* Always perform a tug test on crimped connections

# Board Construction
* Torque heatsinks to 15 in lbs.
* Hand soldering techniques:
  * Ensure tip is free of oxidation before use
    * Tin tip to make shiny
    * Clean by wiping over wet sponge (distilled water)
    * Always leave the tip tinned when done soldering after turning off the iron (this the best way to prolong the life of the tip)
  * Through hole soldering process (only 2 seconds of heating is preferred):
    * Use lowest temperature possible
    * First, heat both metals
    * Second, form solder bridge between metals (having solder on the iron already makes heating up the metals far easier)
    * Third, feed solder into the opposite side from the iron until there is a sufficient amount of solder in the joint
    * And finally, do not heat up the joint again without the use of flux
  * SMD soldering process (1/32" wide chisel tip):
    * Use lowest temperature possible
    * Place flux on pads and add as necessary during soldering
    * Place small amount of solder on the pad(s)
      * The amount depends on specific package
      * Sometimes it's best to do a single pin at first to place the component and then one can finish it by dragging solder across the rest of the pins
    * Always use extra flux when melting solder on the iron first (flux is in normal solder but as soon as the solder beings to melt the flux is used up and we want the flux to be used when we make a pad to lead connection)
  * Use 600 series tip
  * Use alcohol for cleaning the board when done soldering
  * Core specs
    * Use RMA flux
    * .031” good general purpose size
    * .020” for finer soldering if necessary
  * Use steel wool for cleaning up unshiny metals
* Ensure stress relief on leaded components like resistors
* Do sensitive chips last and small components first
* A good solder joint is characterized as smooth and shiny
  * Confirm all SMD solder joints with a magnifying loupe when learning