# Initial Handshake

The charger sends a pulse periodically to initiate communication with a battery. It is a LOW pulse of around 1500 µs and testing shows that this can be between 200 µs - 2000 µs. The battery waits several hundred µs before sending any data back to the charger, this delay likely identifies the battery capacity. After this pulse, the battery responds with data that has been found to have a relationship with both thermistor voltage and pack voltage. The exact conversion is not yet known.

### Example Charging Start Handshake

<img width="1117" height="701" alt="image" src="https://github.com/user-attachments/assets/7e2735e4-8e9b-443a-a11e-1ba5d1cedb48" />

The smaller pulses in this image are from the battery and the larger ones from the charger. There is an initial reset pulse after which the battery sends some info followed by the charger and the battery again before charging starts. 


In normal operation the pulse amplitudes for the battery and charger are the same. The above photo was accomplished by placing a resistor in the signal path to the battery, as can be seen below. The yellow alligator clip is the charger connection, the white is the battery, and the black was used to measure the signals on an oscilloscope.


<img width="1000" height="800" alt="IMG_9620" src="https://github.com/user-attachments/assets/37135b42-d47f-4865-897c-07ccee129ac9" />

### Thermistor Reading

The thermistor value is sent as a raw unsigned ADC value from the battery in the initial handshake. When using a tool the value is located in the same position in the message but is sent as a signed integer. When plugged into the charger the battery switches and will continue to send the unsigned version during the initial handshake until plugged into a tool.

This is an example message. Ignoring the first 0 in the message (which is an artifact from reading the signal incorrectly) this message consists of the blue and green parts with the 11 in-between being constant.

<img width="632" height="80" alt="Thermistor" src="https://github.com/user-attachments/assets/9dca8cf3-2a4d-46b2-841a-d3cf22bb603b" />


### Thermistor Checksum

There is a checksum that is sent from the charger dependent on the thermistor ADC value which is sent in the initial message from the battery after the reset pulse. If the value does not match what the battery is expecting it prevents charging.
 
### Battery Model Identification

Within this initial handshake, the battery model is identified as the first part of the message. Directly following the reset pulse sent by the charger, the battery ID can be found by measuring the duration of the initial high signal in microseconds.

<img width="1170" height="963" alt="image" src="https://github.com/user-attachments/assets/4415d586-002b-4110-bc86-eed640ed4888" />


The table below shows the Unique IDs in microseconds that each battery produces. Currents are derived from cell datasheets and the _Tested?_ column indicates if the _Unique ID_ was verified by reading the value from a physical battery, or if it is an educated guess. It is also possible that these values are some sort of charge current rate when divided by 10, although that has not been verified.

| Capacity           | Unique ID | Pack standard charge current (A) | Pack max charge current (A) | Cell model     | Cell brand | Tested?   |
| ------------------ | --------- | -------------------------------- | --------------------------- | -------------- | ---------- | --------- |
| 2Ah                | 250       | Unknown                          | Unknown                     | Unknown        | HighStar?  | TRUE      |
| 2.5Ah Discontinued | 250       | 1.25                             | 4                           | INR18650-25R   | Samsung    | FALSE     |
| 4Ah                | 800       | 2                                | 6                           | INR21700-40T   | Samsung    | TRUE      |
| 5Ah Discontinued   | 450       | 2.5                              | 8                           | INR18650-25R   | Samsung    | FALSE     |
| 5Ah                | 450       | 2.5                              | 8                           | ISR-18650-2500 | HighStar   | TRUE      |
| 8Ah                | 800       | 4                                | 12                          | INR21700-40T   | Samsung    | FALSE     |
| 12Ah               | 1200      | 6                                | 18                          | INR21700-40T   | Samsung    | TRUE      |


# Post Handshake Protocol
After this initial handshake is completed twice, the charger begins charging and the communication becomes very simple with only a few possible states. After the initial handshake, the battery is the only one that pulls the signal bus low and the charger just listens on the bus.

### Charging Message

The first state is the charging signal which consists of a 50% duty cycle square wave with a 20ms period. This signal is sent until the battery is fully charged, or it hits an error state. An example signal can be seen below:

<img width="899" height="575" alt="image" src="https://github.com/user-attachments/assets/7582798d-5786-47af-b14f-d9420b023594" />

### Charged Message

Once the pack is done charging, it sends back this message which is a square wave with 10ms high and 20ms low pulses over a 30ms period.

<img width="891" height="615" alt="image" src="https://github.com/user-attachments/assets/31f3a8b9-7819-45f8-8ebc-cf5c0b30d4ae" />


### Charging Error Messages

**Pack out of temperature window:**

This error occurs if the battery is too hot or cold. The battery changes the square wave to a 25% duty cycle consisting of 10ms high and 30ms low per 40ms period.

<img width="1148" height="479" alt="image" src="https://github.com/user-attachments/assets/884105b1-b787-4415-b5b8-f733a604e993" />
