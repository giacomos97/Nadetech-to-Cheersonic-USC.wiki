## Setup Overview

The following circuit diagram shows the connections between the Arduino, MOSFET, resistors, Cheersonic control line, and Nadetech RS485 interface.

![Schematic overview of the standard and the new setups](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/upgrade_overview.png)

### Standard Setup

* Computer -> Nadetech electronics -> PiezoDrive USC generator -> Default Nadetech nozzle.

### New Setup

* Computer -> Nadetech electronics -> Arduino -> Cheersonic USC generator -> Cheersonic nozzle.
* The Arduino acts as an intermediary to facilitate communication between the Nadetech electronics and the Cheersonic USC generator.
