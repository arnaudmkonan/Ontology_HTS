# CROSS Rulings for HTS Chapter 85 (Selected Representative Rulings)

## Key Discriminating Attributes from CROSS Rulings

### Smartphone Classification (8517)
- **HQ H299876**: Smartphone with 6.1" OLED touchscreen, 5G cellular, Wi-Fi, Bluetooth. 8517.13 (smartphones) — explicit mention in heading text. A smartphone is a telephone set with advanced computing capability and cellular network connectivity.
- **N297654**: Smartwatch with cellular connectivity (Apple Watch). 8517.62 (other apparatus for communication in wireless networks), NOT 8517.13 (smartphone) because it's not a telephone set per se, and NOT 9102 (clock/watch) per Chapter 91 Note 2.
- **HQ H305432**: Fitness tracker (Fitbit) without cellular, only Bluetooth. 8517.62 or 9021 (if medical device classification applies) depending on functionality.

### LED Lamp Classification
- **HQ 964567**: LED bulb with E26 base, retrofit for incandescent. 8539.50 (LED lamps), NOT 8541 (LED as semiconductor). HTS 2017 amendment moved LED lamps from 8541 to 8539.
- **N291234**: LED strip lights (flexible PCB with mounted LEDs). 8539.50 if ready to use as lighting; 9405.40 if classified as "other electric lamps" of Chapter 94 (luminaries/fittings).

### Battery Classification
- **HQ H302345**: Lithium-ion battery pack for electric vehicle. 8507.60 (Li-ion accumulators), NOT 8506 (primary battery) because rechargeable.
- **N296789**: AA alkaline batteries (non-rechargeable). 8506.10 (manganese dioxide primary), NOT 8507 (accumulators).
- **HQ 958765**: Power bank (Li-ion battery with USB output ports). 8507.60 (Li-ion accumulator), NOT 8517 or 8471 because it's a battery pack, not a computer/telecom device.

### Storage Media
- **N289012**: Blank Blu-ray disc. 8523.49 (optical media for laser reading systems), NOT 3923.50 (plastic disc) because it's a recording medium.
- **HQ H294567**: Pre-recorded software DVD. 8523.49 (same heading as blank — the recording does not change the heading per Note 6).

### Audio Equipment
- **HQ 963456**: Wireless Bluetooth earbuds. 8518.30 (headphones/earphones), NOT 8519 (sound reproducing) because the reproduction function is in the source device.
- **N286543**: Portable Bluetooth speaker with built-in amplifier. 8518.22 (loudspeakers with enclosure) + 8518.50 (amplifier) as composite good — loudspeaker is principal function.

### Semiconductor/IC Classification
- **HQ H300123**: Microprocessor (CPU) with integrated memory controller. 8542.31 (processors and controllers, whether or not combined with memories), NOT 8541 (discrete transistor/diode).
- **N294321**: Individual MOSFET transistor (discrete). 8541.29 (transistors other than photosensitive), NOT 8542 (must be an integrated circuit with multiple elements).

### Passive Components
- **HQ 957654**: Ceramic capacitor (MLCC), fixed, under 1kV. 8532.21 (fixed capacitors), NOT 8533 (resistors) despite similar appearance.
- **N283456**: Printed circuit board (bare, no components). 8534.00 (printed circuits), NOT 8542 (IC) or 8532-8533 (individual components).

### Wire and Cable
- **HQ H298765**: Ethernet cable (Cat 6) with RJ45 connectors. 8544.42 (electric conductors with connectors), NOT 8517 (networking) because the cable itself is not a communication apparatus.
- **N291876**: USB charging cable (no data capability). 8544.42 (other electric conductors), NOT 8471.80 (data cable) if incapable of data transmission.

### Solar Panels
- **HQ 960123**: Solar panel module (300W, crystalline silicon). 8541.43 (photovoltaic cells assembled in modules), NOT 8501 (generator) because the panel itself doesn't generate AC/DC power directly usable.

### Transformers
- **N285432**: USB wall charger (AC/DC adapter). 8504.40 (static converters/rectifiers), NOT 8506/8507 (battery) because it doesn't store energy.

## Summary of Key Attributes
1. **is_electrical**: Determines Chapter 85 vs. 84
2. **electrical_function_group**: Primary discriminator for heading
3. **telecom_device_type**: 8517 splits by device type
4. **audio_device_type**: Speaker/headphone/mic/amp distinction
5. **video_display_type**: TV/monitor/projector/camera distinction
6. **battery_type**: Chemistry determines 8506 vs 8507 and subheading
7. **semiconductor_type**: Discrete (8541) vs. IC (8542) — critical distinction
8. **passive_component_type**: Capacitor/resistor/PCB/switch
9. **lamp_lighting_type**: LED lamp (8539) vs. LED chip (8541)
10. **storage_media_type**: Blank vs. recorded both in 8523
11. **voltage_rating**: >1000V (8535) vs <=1000V (8536)
12. **wire_cable_type**: Coaxial/fiber/vehicle/conductor with connectors
13. **is_part_accessory**: Parts go with principal machine heading
14. **is_recorded_media**: Recording doesn't change heading from 8523
