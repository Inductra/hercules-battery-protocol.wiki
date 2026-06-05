### Communication Bus Circutry

<img width="340" height="309" alt="image" src="https://github.com/user-attachments/assets/1b25c619-9eb5-43dd-97d5-cd898fe8ff14" />

The communication circuit, seen in the schematic above, is mainly based around the tool but the charger works very similarly. 

The tool has a pin dedicated to pulling the bus high to enable communication. This way when the tool is inactive with a battery connected it can pull the bus low to save power and keep from draining the battery. This also means that when the battery is disconnected there is no risk of an additional load placed on the cells in storage. 

The other pin is used for bidirectional communication. It both sends out pulses by pulling the bus low and then listens for replies in between sending messages. This is the same approach that our library takes to handling the communication.
