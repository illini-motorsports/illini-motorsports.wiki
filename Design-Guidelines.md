# To Resolve
* how to systematically size board caps
* uses of diodes on power traces
* simulation to verify functionality of board layout

# Board Technical

## Ground
* minimally unsplit ground pour on both sides of board
  * solid ground plane with power plane would be overkill
* tie unconnected areas together with vias

## Traces
* separate analog and digital signals
* keep all power traces within a single layer
  * remember vias can only flow so much current
* avoid 90 degree corners on traces for better manufacturability
* power traces as large as possible within reason
* high frequency signals away from low frequency signals

## Pours
* 12 mil separation
* don’t use thermals
* allow orphans

## Caps
* location of high frequency decoupling caps depends on whether power and ground planes planes are being used and if so the spacing between them
* size caps based on board requirements
* bulk caps near power supply
* place on same side of board as the IC they are for
* check DC bias effect on capacitance of chosen capacitors

## Crystals
* ensure there’s a ground pour around crystal and its associated pins
* crystal near oscillator pins
* confirm correct load caps
  * must use variable cap when fine tuning a timer oscillator
  * C1 = C2 = (Cl - Cstray) * 2
* don’t run signals underneath the crystal
* keep away from heat sources
* place on same side of board as the microcontroller or chip being used with

## IC I/O
* Unused PIC I/O pins should be configured as outputs and driven to logic low
* Unused input pins should be pulled up to VCC or pulled down to VSS

## Power Dissipated
* attach a heatsink
  * place mica between heatsink and IC
  * use thermal grease on both sides of mica
* use cooper on board as heatsink

## DRC
* 8mil between traces and space
* 12 mil via size
* 10 mil wide traces where possible
  * when more current needed at same or smaller width increase trace thickness
    * 1 oz/ft^2 is default
* use tented vias

# Eagle/Board General
* use net classes to set trace thickness
  * only for autorouter
* avoid vias on silkscreen
* label everything
* leave room for head of bolt
* make zip tie holes for wire strain relief

# CAN
* nodes can be at most 1 foot from the bus
* for 1Mps bus must be under 40m in length
* using full speed of bus may result in less reliable communication
* shield and/or twist wires
* use split termination to reduce noise
  * reference VDD/2 if possible with transceiver or resistors

# Harnessing
* EMI/RFI protection on cam and crank sensor, RS232, CAN bus and wheel speed signals
  * twisted wires
  * shielded wires
    * ground the CAN and RS232 shield back to 0V comms on Motec
    * ground the engine sensors to something else on Motec
* don’t put noisy wires next to sensitive ones
* tie together the wire bundles with Braided nylon lacing cord
* heatshrink on wire going into connectors
* labels or colored wires for troubleshooting
* use epoxy on heatshrink junctions and on boots

# Board Construction
* torque heatsinks to 15 in lbs.
* hand soldering techniques
  * ensure tip is free of oxidation before use
    * tin tip to make shiny
    * clean by wiping over wet sponge (distilled water)
  * through hole soldering process (only 2 seconds of heating is preferred)
    * use lowest temperature possible
    * first, heat both metals
    * second, form solder bridge between metals
    * third, feed solder into opposite side from the iron
    * lastly, add enough solder until all the metals are covered with solder
    * and finally do not heat up the joint again without flux
  * SMD soldering process (1/32" wide chisel tip)
    * use lowest temperature possible
    * place flux on pads and add as necessary during soldering
    * place small amount of solder on the pad(s)
      * depends on specific package
    * heat up component and create connections on all leads
  * use 600 series tip
  * use alcohol for cleaning the board
  * core specs
    * use RMA flux
    * .031” good general purpose size
    * .020” for finer soldering if necessary
  * use steel wool for cleaning up unshiny metals
* ensure stress relief on leaded components like resistors
* do sensitive chips last and small components first