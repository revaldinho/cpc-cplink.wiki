
# CPC-CPLink V1.0 Construction

## PC Component Placement

![Component Placement ](https://github.com/revaldinho/cpc-cplink/blob/master/doc/cplink_v1.0_placement.png)

Refer also to the photographs in the gallery below to see the the final board build. 

All components _except_ for the Co-processor connector (HDR2) are fitted to the top side of the PCB as shown in the photograph and in the Eagle PCB image below. The co-processor connector should be mounted on the back of the card for direct mounting of a RaspberryPi Zero. 

All ICs should preferably be mounted in sockets. Take care to align all ICs in the correct orientation.

Note that the connector on the bottom edge should be a right-angled type (as listed in the BOM) to be able to plug into any of the backplane solutions.

## Bill of Materials

A complete Bill of Materials is provided at [Digi-key](https://www.digikey.co.uk/short/pnv7fc)

All programs and data files in this project are made available under the terms of the [GNU General Public License v3.](https://github.com/revaldinho/cpc_ram_expansion/blob/master/LICENSE)

## Build Options

The co-processor header, HDR2, provided in the BOM is a female socket intended to allow a RaspberryPi Zero with a male pin header to be mounted directly on the back of the card. Other connectors may be used and can be front or back mounted for use with other co-processors. The pin-out described on the main wiki page details the pin names as viewed from the front (IC side) of the card.

Jumper J2 is the power connector for HDR2, allowing the FIFO card to power the coprocessor. These pins can instead be replaced with a Schottky diode, anode connected to the FIFO board 5V supply (lower pin) and cathode connected to the HDR2 (upper pin). Using a Schottky eliminates any electrical issues when power is supplied both to the FIFO board and to the co-processor separately. However, when the FIFO board is used to power the co-processor there will be approximately 450mV drop over this diode, so the co-processor will receive only 4.5V rather than the full 5V.



