# Arduino board preparation

1. Connect the Arduino board to your computer via USB.

2. Flash the [firmware](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/Nadetech_Cheersonic_interface/Nadetech_Cheersonic_interface.ino) on your Arduino board.

3. Your board is ready to be used.

# Nadetech hardware preparation

1. On the top of the Nadetech equipment, remove the metal panel to access the ultrasonic generator hardware compartment.

![Picture of the ultrasonic generator compartment](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/US_generator_compartment.png) 

2. Unpulg the 220 V socket. You will later connect it to the Cheersonic system.

Option 1: remove all the hardware related to the original US generator system. In this case, you will be able to place the Cheersonic US generator inside the Nadetech equipment.

Option 2 (this guide): place the Cheersonic US generator outside the Nadetech equipment (as shown in the picture), leaving all the previous hardware in place. In this case, you will need to drill a hole in the metal panel to pass cables through it.

![Picture of possible placements of the Cheersonic system](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/US_generator_configuration.png) 

3. After flashing the Arduino firmware, connect the electrical components as represented in the following [circuit diagram](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/schematic.png). You can place the Arduino and the breadboard inside top compartment of the Nadetech equipment.

   ![Schematic of electronic circuit](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/schematic.png) 

Perform connections between the Seeed Studio Grove board and the A/B/GND pins of the RS485 interface. Do not forget to add the 120 Ω resistor.

  ![RS485 interface](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/RS485_connections.png) 

Also connect the two wires of the Cheersonic control line, as represented in the circuit diagram. Be careful to respect the color code of the two wires, as inverting the polarity would lead to incorrect operation of the MOSFTE component.

  ![Cheersonic control line](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/Cheersonic_control_line.jpg) 

Now, you need to provide power the the Arduino board. To do so, open the lateral panel to access the electronics cabinet of the Nadetech equipment. As shown in the picture, connect the USB cable to the available port. This will only be used to power the Arduino, and not to transfer data. Then, pass the USB cable to the hole to reach the Arduino board located inside the upper compartment. Close the lateral compartment.

  ![Power the Arduino board via USB](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/USB_cable_connections.png) 

Finally, pass the cable that will connect the US nozzle to the US generator. You can follow the path of the cable already installed.

4. Inside the deposition chamber, replace the original Nadetech nozzle with the new one from Cheersonic. In our case, the mount holes did not match between the Cheersonic nozzle and the Nadetech equipment, thus we 3D printed the adapter shown in the following picture. You can download the 3D moldels here: [left part](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/US_head_adapter_left.stl), [right part](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/US_head_adapter_right.stl).

 ![Cheersonic nozzle installed](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/Cheersonic_nozzle_detail.jpg)

5. Close the upper compartment. You should pass through it: the 220 V power socket (from step 2), the two-wires Cheersonic control line (from step 3) and the US nozzle cable (also from step 3). Place the Cheersonic US generator on top of the upper compartment, and connect the required cables.

  ![Cheersonic US generator installed](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/Cheersonic_generator_installed.png)

**Optional**: Secure the device in place to prevent accidental falling. You may 3D print four pieces of [this corner bracket](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/corner_bracket.stl), and use double adhesive tape to attach them. 

**Optional**: print [this sign](https://github.com/giacomos97/Nadetech-to-Cheersonic-USC/blob/main/resources/documentation_sign.pdf) and attach it to the instrument to provide future users with a reference to this Github guide!