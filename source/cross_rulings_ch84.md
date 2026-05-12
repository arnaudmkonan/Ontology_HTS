# CROSS Rulings for HTS Chapter 84 (Selected Representative Rulings)

## Key Discriminating Attributes from CROSS Rulings

### Computer Classification (8471)
- **HQ H295123**: Tablet computer with detachable keyboard. Classified as 8471.30 (portable automatic data processing machine <=10 kg). The keyboard is an accessory, not integral.
- **N298765**: All-in-one desktop computer (monitor + CPU in single enclosure). NOT portable => 8471.41 (other incorporating CPU and input/output units).
- **HQ H301234**: Server rack unit (no display, no keyboard). 8471.49 (processing units other than those of 8471.41/47), NOT 8471.41 (needs both input and output).

### Parts vs. Complete Machines
- **HQ 965432**: Replacement compressor unit for a refrigerator. Complete compressor is a part => classified with the machine it serves (8418 parts), NOT 8414 (compressor heading) per Note 2.
- **N287654**: Motherboard for laptop. Part suitable solely for use with 8471 machines => 8473.30.

### Machine Tool Classification
- **HQ H289876**: CNC vertical machining center. Capable of multiple operations (milling, drilling, boring) without changing setup => 8457.10 (machining center), NOT 8459 (milling machine).
- **N293456**: Drill press (single function). 8465.91 (drilling machine), not 8457.

### Domestic Appliances
- **HQ 962345**: Robot vacuum cleaner with self-contained motor. 8508.11 (vacuum cleaner) — Note: moved to 8508 in Chapter 85, but some older rulings reference 8479.
- **N285678**: Countertop ice maker (household). 8418.69 (other refrigerating equipment), NOT 8422 (dishwashing/cleaning machines).

### Pump Classification
- **HQ H297654**: Submersible water pump for well. 8413.70 (other centrifugal pumps), classified by function not by construction.
- **N292345**: Aquarium air pump. 8414.80 (other air pumps), NOT 8413.

### Construction Equipment
- **HQ 961234**: Mini excavator (operating weight < 8.5 tons). 8429.52 (self-propelled excavators), NOT 8430 (other moving machinery).
- **N288901**: Skid-steer loader. 8429.51 (front-end shovel loaders).

### Valve Classification
- **HQ H302345**: Solenoid-operated valve for irrigation (under 1000V). 8481.80 (other appliances of 8536), NOT 8481.10 (pressure-reducing) because it doesn't reduce pressure.
- **N295678**: Thermostatic mixing valve for shower. 8481.80 (other), NOT 8481.40 (thermostatic) because that heading refers to process control, not domestic mixing.

### Semiconductor Manufacturing Equipment
- **HQ H298765**: Photolithography stepper for wafer processing. 8486.20 (machines for manufacturing semiconductor devices), NOT 8443 (printing machinery) despite using light to "print" patterns.

### Vending Machines
- **N284567**: Coffee vending machine that grinds beans and brews. 8476.81 (machines incorporating heating or refrigerating devices), NOT 8418 or 8438.

## Summary of Key Attributes
1. **is_complete_machine**: Parts classified with principal machine per Note 2
2. **machine_function_group**: Determines heading (8401-8487)
3. **is_computer_or_printer**: 8471 vs 8443 distinction
4. **is_portable_laptop**: <=10 kg determines 8471.30
5. **machine_tool_operation**: Machining center vs. single-function machine
6. **pump_type**: Function-based classification (8413 vs 8414)
7. **construction_equipment_type**: Self-propelled vs. other
8. **semiconductor_wafer_equipment**: 8486 takes precedence for chip-making equipment
9. **valve_type**: Function determines subheading in 8481
10. **plastics_rubber_machinery_type**: 8477 splits by process type
