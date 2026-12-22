# Initial Handshake

The charger sends a pulse periodically to initiate communication with a battery. It is a LOW pulse of around 1500 µs and testing shows that this can be between 200 µs - 2000 µs. The battery waits several hundred µs before sending any data back to the charger, this delay likely identifies the battery capacity. After this pulse, the battery responds with data that has been found to have a relationship with both thermistor voltage and pack voltage. The exact conversion is not yet known.

### Example Charging Start Handshake

<img width="1117" height="701" alt="image" src="https://github.com/user-attachments/assets/7e2735e4-8e9b-443a-a11e-1ba5d1cedb48" />

The vertically shorter pulses in this image are from the battery and the vertically taller ones are from the charger. There is an initial pulse of around 1500 µs from the charger and the sequence is as follows:
1. The battery sends 19 bits.
2. The charger sends 19 bits.
3. The battery sends 19 bits.
4. The battery enters a mode where it sends charging state.

In normal operation the pulse amplitudes for the battery and charger are the same. The above photo was accomplished by placing a resistor in the signal path to the battery, as can be seen below. The yellow alligator clip is the charger connection, the white is the battery, and the black was used to measure the signals on an oscilloscope.

<img width="1000" height="800" alt="IMG_9620" src="https://github.com/user-attachments/assets/37135b42-d47f-4865-897c-07ccee129ac9" />

### Bit Encoding

Each bit is the time between two consecutive edges, regardless of whether the line is high or low:

| Time between edges | Bit |
| ------------------ | --- |
| 200 µs             | 1   |
| 400 µs             | 0   |

A message starts at the first falling edge and has 19 bits, so 20 edges in total. Both the battery and the charger use this format, most significant bit first:

| Bits  | Content    |
| ----- | ---------- |
| 0-7   | Byte A     |
| 8-9   | Always `11` |
| 10-17 | Byte B     |
| 18    | Always `1` |

A 4Ah battery measured on a test bench gave intervals of 195-203 µs and 394-401 µs. A tolerance of ±25 µs works well.

### Thermistor Reading

Some of the bits in the first message from the battery are related to the thermistor ADC. The number of bits this occupies and the relationship to temperature is not yet known.

This is an example message. Ignoring the first 0 in the message (which is an artifact from reading the signal incorrectly) this message consists of the blue and green being parts of the thermistor reading.

<img width="632" height="80" alt="Thermistor" src="https://github.com/user-attachments/assets/9dca8cf3-2a4d-46b2-841a-d3cf22bb603b" />

### Charger Response to Battery

The charger responds after the first message from the battery. The response uses the same 19 bit format and starts about 300 µs after the last edge of the battery's message. Bytes A and B are each calculated from the matching byte in the battery's message:

```c
uint8_t responseA(uint8_t a) {
    uint8_t x = (a < 127) ? a + 0x19 : a - 0x19;
    return (x ^ 0x99) | 0x20;
}

uint8_t responseB(uint8_t b) {
    uint8_t x = b & 0xBF;
    x = (x << 4) | (x >> 4);  // swap nibbles
    return x ^ (b < 159 ? 0x99 : 0x00);
}
```

For example, a battery message of A = `0xDA`, B = `0x5D` needs the response A = `0x78`, B = `0x48`. This has been tested on a 4Ah battery, which accepted the response every time. It has not been tested against every possible value.

If the charger responds with the correct bits, the battery enters a charging mode, otherwise this state is not entered.
 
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
| 8Ah                | 1000      | 4                                | 12                          | INR21700-40T   | Samsung    | FALSE     |
| 12Ah               | 1200      | 6                                | 18                          | INR21700-40T   | Samsung    | TRUE      |


### Example Readings

These were read from the same 4Ah battery a few minutes apart. The meaning of the second message is not yet known.

| First message A | First message B | Second message A | Second message B |
| --------------- | --------------- | ---------------- | ---------------- |
| `0xDA`          | `0x5D`          | `0x3F`           | `0xB0`           |
| `0xDB`          | `0x5D`          | `0x3A`           | `0xB0`           |

# Post Handshake Protocol
After this initial handshake is completed twice, the charger begins charging and the communication becomes very simple with only a few possible states. After the initial handshake, the battery is the only one that pulls the signal bus low and the charger just listens on the bus.

On a 4Ah battery, the battery started sending its state after a single handshake, about 1.3 ms after the end of its second message.

### Ending the Charging State

Holding the bus low resets the battery and stops the state signal, after which a new handshake can be started. On a 4Ah battery, holding it low for 20 ms or more worked every time, while 10 ms or less was not reliable. Without this reset, most new requests are ignored.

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

**Pack charged and out of temperature window:**

Our charger code also handles a signal with a 50ms period as charged and out of temperature. This has not been confirmed with a capture.
