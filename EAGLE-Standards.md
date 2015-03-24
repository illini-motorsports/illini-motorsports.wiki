The following are conventions and standards to use when creating parts for the FSAE part library or when making EAGLE schematics and layouts. It is important to follow these guidelines closely. Note that this list is intentionally concise to avoid wordiness. This means that it will be worthwhile to be well acquainted with the features of EAGLE first before trying to understand the implications of these rules.

# Part Creation
## Packages
 1. Find the official name of a package type and use this for the name of the package
 * When no package drawing is given...
   * For through hole pads use a drill size 9 mil greater than the nominal diameter of the leads
 * Use 24 mil for text size
 * Draw a package using the rules listed below for what goes in each layer

| Layer | Content |
| --- | --- |
| tNames | text (>NAME) |
| tValues |text (>VALUE) |
| tPlace | The part outline and/or pictorial representation of the part (what must be printed) |
| tDocu | All auxiliary/extra drawings (ex. pins) |

## Symbols
When creating a symbol remember that there are a few widely accepted standards for electrical symbols (resistors, capacitors etc.). We don't reference any of these standards directly, but what's important is that libraries that come with EAGLE or are supplied by other people (element 14 and SparkFun) tend to conform to these standards already. So it is usually a good idea to look at these provided libraries first to get a good idea for what the generally accepted electrical symbol is for a given part.

 1. When configuring visibility of labels on pins...
   * For a part where the pins have no special name (pins of a connector) only display the pad's name
   * For all other parts where the pins have special names (ICs) display the pad's and pin's names
 * Use the default grid size (100 mil) for placing pins to ensure the part can be used in schematics that use the default grid size (100 mil)
 * Use 70 mil for text size
 * When naming a symbol...
  * Use the generally accepted symbol name when generic
  * Otherwise when dealing with a specific part use a base/partial part number (this is usually shown next to the part's symbol drawing in its datasheet)
 * Give appropriate pin types to each pin in the symbol (when generic use pas)
 * Draw a symbol using the rules listed below for what goes in each layer

| Pine Type | Meaning (for ERC) |
| --- | --- |
| nc | not connected |
| pas | passive (for resistors, capacitors etc.) |
| hiz | high impedance output (e.g. 3-state) |
| in | input |
| out | output (totem-pole) |
| io | in/output (bidirectional) |
| pwr | power input pin (Vcc, Gnd, Vss, Vdd, etc.) |
| sup | general supply pin (e.g. for ground symbol) |
| oc | open collector or open drain |

NOTE: only include >VALUE when the symbol is generic (i.e. not a voltage regulator)

| Layer | Content |
| --- | --- |
| Names | text (>NAME) |
| Values | text (>VALUE) |
| Symbols | Draw the symbol |

## Devices
 1. Only turn on values for generic parts (capacitors, resistors, etc.)
 * When naming a device...
  * Use the manufacturer's full part number if the part is not generic for our application
  * Use the symbol name followed by the package name if generic (ex. CAPACITOR-1206)
 * When creating a device, be sure to specify a prefix as defined by the table below:

| Prefix | Part Type |
| --- | --- |
| U | IC |
| R | Resistor |
| C | Capacitor |
| L | Inductor |
| X | Crystal |
| JP | Test Point |
| J | Connector |
| S | Switch |
| D | Diode, LED |
| Q | Transistor |
| K | Relay |
| F | Fuse |

# Layout
 1. Start with the default grid size (50 mil) and only go smaller when necessary
  * Divide by two when going down in grid size (50 mil -> 25 mil -> 12.5 mil -> 6.25 mil)
  * 6.25 mil will probably be smallest necessary grid size for our application
 * Smash all parts in order to...
  * Avoid placing labels on vias and on the silkscreen of other parts
  * Delete all part names
  * Delete part values when the part is not generic
 * Put all extra text in tDocu and bDocu
  * Import the team logo along with our team name (chevron with "Illini Motorsports")
  * Include the name of the engineer who designed the board
  * Include the current second semester year (for 2014-2015 academic year use 2015)
  * Include the revision of the board
    * start with Rev. 0
 * Chamfer board dimension corners
 * For polygons...
  * Don’t use thermals
  * Don't allow orphans
 * Use 15 mil drill size for signal vias
 * Use round vias

# Schematic
 1. Use default grid size (100 mil)
 * Break up the schematic into logical parts (ex. In the PDM one would place the uC in sheet 1 and the MOSFET switches for low side switching in sheet 2)
 * Each sheet must have a list of inputs and a list of outputs from the POV of the current sheet
  * Each signal should be terminated on both sides by a junction
  * Each signal must be labeled with its name
 * Use a letter size frame in each sheet of the schematic
  * Give all frames a meaningful title
 * Use 150 mil text size for circuit section titles and frame titles
 * In addition to any specific sections like a section for the uC and it supporting components, generally it makes sense to divide a circuit up into these sections:
  * LED Indicators
  * Decoupling Capacitors
  * Wire Connection Points
  * Connectors
  * Test Points
 * Place all decoupling caps in a section separate from their ICs
 * For non-generic parts with generic symbols that require a value leave the value blank