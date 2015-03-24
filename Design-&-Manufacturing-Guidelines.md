This will serve as the concise set of ideals that we will strive to follow. This is not meant to be informative. One must first research each topic covered here before one can expect to get anything meaningful from this list. The purpose of this list is to keep track of only the most important steps in the process of designing and manufacturing.

# To Resolve
* How to systematically size board caps
* Layout simulation to verify functionality
* How to efficiently analyze ground return paths for ground pours

# PCB Design
## Ground
* Tie unconnected areas together with vias
* Avoid routing ground traces
  * Solid ground plane with power plane would be overkill for our application where the highest frequency signal we are dealing with is on the order of megahertz
  * Minimally unsplit ground pour on both sides of board is ideal for simple 2 layer boards

## Traces
* Separate analog and digital signals
* Try to keep all power traces within a single layer
  * Remember vias can only flow so much current
* Avoid 90 degree corners on traces for better manufacturability
* Keep power traces as large as possible within reason (50 mils generally for digital ICs; otherwise allowable voltage drop must be determined to size the trace correctly)
* Keep high frequency signals away from low frequency signals
* Keep digital communication traces short and routed with a minimal number of vias

## Capacitors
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
* Don’t run powerful digital signals underneath the crystal (the crystal produces a very weak signal on the order of hundreds of millivolts)
* Keep away from heat sources
  * Crystals are very sensitive to changes in temperature (operating frequency can change over a large temperature range)
* place on same side of board as the uC or chip being used with

## IC I/O
* Unused PIC I/O pins should be configured as outputs and driven to logic low
* Unused IC input pins should be pulled up to VCC or pulled down to VSS

## Power Dissipation
* When bolting on a heatsink
  * place mica between heatsink and IC
  * use thermal grease on both sides of mica
* Larger enclosures can dissipate more heat
* Keeping ambient temperature in check is critical for correct IC operation
* When calculating the level of heatsinking necessary we care about:
  * Maximum power to be dissipated
  * Thermal resistance (usually we only care about what's connected to the tab of chip when dealing with chips that can dissipate a lot of heat like a DDPAK)

##  General
* Leave room for head of bolt on mounting holes
* Make zip tie holes in the board for wire strain relief when necessary
* A four layer board can be used to reduce the size of boards dense with signals
* Use surface mount parts as much as possible to reduce board size
* Use hot glue (or a potting specific epoxy) when strain relief is necessary and zip ties cannot be used
* Avoid soldering wires to boards

# PCB Manufacturing
* Torque heatsinks to 15 in lbs.
* Hand soldering techniques:
  * Ensure tip is free of oxidation before use
    * Tin tip to make shiny
    * Clean by wiping over wet sponge (distilled water)
    * Always leave the tip tinned when done soldering after turning off the iron (this is the best way to prolong the life of the tip)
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
      * Sometimes it's best to do a single pin at first to place the component and then one can finish it by dragging solder across the rest of the pins
    * Always use extra flux when flowing solder on the iron first (flux is in solder, but as soon as the solder begins to flow the flux is used, and it's most important for the flux to be in use on the solder joint)
  * Use 600 series tip
  * Use isopropyl alcohol for cleaning the board when done soldering (the sooner the better for cleaning; it's far easier to clean immediately after soldering or even along the way for a big board)
  * Core specs
    * Use RMA flux
    * .031” good general purpose size
    * .020” for finer soldering if necessary
  * Use steel wool for cleaning up unshiny metals
* Ensure stress relief on leaded components like resistors
* Do sensitive chips last and small components first
* A good solder joint is characterized as smooth and shiny
  * Confirm all SMD solder joints with a magnifying loupe when learning

# CAN
* Nodes can be at most 1 foot from the bus
* For a 1 Mbps bus it must be under 40 m in length
* Using full speed of bus may result in less reliable communication
* Use split termination to reduce noise (sets up a simple low pass filter)
  * Reference VDD/2 if possible with transceiver or resistors

# Harnessing
## General Rules
* Use EMI/RFI protection on cam and crank sensors, RS232, CAN, and wheel speed signals (all high frequency signals)
  * Twisted pair if possible
  * Braided shielding grounded at a single point
* Tie together the wire bundles with braided nylon lacing cord (thread also works)
* Colored wires can make assembly simpler (usually not used for troubleshooting)
* Avoid solder joints and use crimp splices instead
* Use epoxy on heatshrink junctions and on boot to connector junctions
* Perform tug test on crimped connections
* The exposed conductor of a properly stripped wire will be tightly bound together in a spiral fashion
* Avoid twisting wires after stripping
* Create bundles of wires in heatshrink when possible and feasible (however don't bundle the power harness with the ECU harness)
* Follow chassis tubes
* Don't make a wire do a 180 degree turn (use splices to accomplish this)

## ECU Harness Steps

This harness takes special attention because of the multitude of wires that makes organization imperative. Despite this being specifically for the ECU harness it’s possible to follow this guideline for other harnesses (in those cases it might allowable to skip steps).

1) Create paper design
* Create pin-out schematic
* Create bundle diagram with AWG numbers
* Create junction diagram

2) Cut wires and create junctions
* Reference CAD model and last year’s car for wire paths
* Prioritize junction locations; this leaves excess on both sides of the harness

3) Bundle wires
* Group together connector A and connector B wires separately
* Don’t fix the location of any wires

4) First mock-up
* Place junctions in exact locations
* Force wires to follow chassis tubes
* Place ECU in exact mounting location
* Pull wires tight
* Trim all spliced wires to exact length on ECU side
* Add heatshrink to everywhere that won’t be able to get heatshrink after terminals are added

5) Crimp ECU terminals
* Crimp all wires on ECU side
* Pin the ECU connectors with the wires in the correct locations
* Directly reference ECU datasheet for pin-outs
* Place contact plugs in empty pin holes

6) Second mock-up
* Place junctions in exact locations
* Place ECU in exact mounting location
* Force wires to follow chassis tubes
* Pull wires tight
* Trim signal wires to exact length on sensor side
* Place heatshrink everywhere now and add boots

7) Crimp sensors terminals
* Place seal first then crimp contact
* Directly reference sensor datasheets for pin-outs