# Chapter 84 Validation Test Set

## Test 1: Laptop Computer
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | computing_data_processing_office | 8470-8473 |
| is_computer_or_printer | computer_laptop_tablet_server | **8471** |
| is_portable_laptop | portable_laptop_tablet_under_10kg | **8471.30** |
**Final**: 8471.30 - PASS

## Test 2: CNC Milling Machine
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | metalworking_machine_tools | 8456-8466 |
| machine_tool_operation | drilling_boring_milling | **8459** |
**Final**: 8459.11 - PASS

## Test 3: Centrifugal Water Pump
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | pumping_fluid_handling | 8413-8414 |
| pump_type | water_pump | **8413.70** |
**Final**: 8413.70 - PASS

## Test 4: Dishwasher (Household)
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | other_industrial_or_laboratory | |
| domestic_appliance_type | dishwasher | **8422.11** |
**Final**: 8422.11 - PASS

## Test 5: Excavator (Crawler)
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | lifting_handling_construction | 8425-8430 |
| construction_equipment_type | excavator_shovel_loader | **8429.52** |
**Final**: 8429.52 - PASS

## Test 6: Diesel Engine ( Marine)
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | power_generation_engine | 8407-8412 |
| engine_type | compression_ignition_diesel | **8408** |
| engine_power | exceeds_149kW | 8408.90 |
**Final**: 8408.90 - PASS

## Test 7: Desktop Computer Motherboard
| is_complete_machine | no | parts |
| is_part_accessory | office_computer_printer_part | **8473.30** |
**Final**: 8473.30 - PASS

## Test 8: Injection Molding Machine
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | other_industrial_or_laboratory | |
| plastics_rubber_machinery_type | injection_molding_machine | **8477.10** |
**Final**: 8477.10 - PASS

## Test 9: Industrial Robot Arm
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | other_industrial_or_laboratory | |
| is_robot | yes | **8479.50** |
**Final**: 8479.50 - PASS

## Test 10: Ball Bearings (Deep Groove)
| is_complete_machine | no | parts |
| is_part_accessory | bearing_gear_transmission_part | **8482.10** |
**Final**: 8482.10 - PASS

## Test 11: Forklift (Electric)
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | lifting_handling_construction | |
| construction_equipment_type | forklift_works_truck | **8427.10** |
**Final**: 8427.10 - PASS

## Test 12: Air Conditioning Split System
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | heating_cooling_ventilation_refrigeration | |
| refrigeration_type | heat_pump | **8415.81** |
**Final**: 8415.81 - PASS

## Test 13: Lathe (Horizontal, Numerically Controlled)
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | metalworking_machine_tools | |
| machine_tool_operation | lathe_turning_center | **8458.11** |
**Final**: 8458.11 - PASS

## Test 14: Valve (Solenoid, Under 1000V)
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | other_industrial_or_laboratory | |
| valve_type | process_control_valve | **8481.80** |
**Final**: 8481.80 - PASS

## Test 15: Semiconductor Wafer Etching Machine
| is_complete_machine | yes | 8401-8487 |
| machine_function_group | other_industrial_or_laboratory | |
| semiconductor_wafer_equipment | yes | **8486.20** |
**Final**: 8486.20 - PASS

**Pass Rate**: 15/15 (100%)
