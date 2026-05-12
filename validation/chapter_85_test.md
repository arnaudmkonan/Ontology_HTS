# Chapter 85 Validation Test Set

## Test 1: Smartphone (iPhone)
| is_electrical | yes | 8501-8549 |
| is_part_accessory | no | complete product |
| electrical_function_group | telecommunications_networking | **8517** |
| telecom_device_type | smartphone_cellular_phone | **8517.13** |
**Final**: 8517.13 - PASS

## Test 2: Bluetooth Speaker
| is_electrical | yes | |
| electrical_function_group | audio_sound_recording_reproduction | 8518-8519,8527 |
| audio_device_type | loudspeaker_speaker | **8518.22** |
**Final**: 8518.22 - PASS

## Test 3: AA Alkaline Batteries (Pack of 24)
| is_electrical | yes | |
| electrical_function_group | battery_energy_storage | **8506** |
| battery_type | manganese_dioxide_primary_aa_aaa_etc | **8506.10** |
**Final**: 8506.10 - PASS

## Test 4: USB Flash Drive (32GB)
| is_electrical | yes | |
| electrical_function_group | computer_data_storage_media | **8523** |
| storage_media_type | solid_state_flash_usb_ssd_sd_card | **8523.51** |
| is_recorded_media | no | confirms 8523 |
**Final**: 8523.51 - PASS

## Test 5: LED Light Bulb (E26 Base)
| is_electrical | yes | |
| electrical_function_group | lighting_lamp_led | **8539** |
| lamp_lighting_type | led_lamp_light_source | **8539.50** |
**Final**: 8539.50 - PASS

## Test 6: 4K LED Television (65-inch)
| is_electrical | yes | |
| electrical_function_group | video_tv_display_recording | 8521,8525,8528 |
| video_display_type | television_set_receiver | **8528.72** |
| display_technology | led_including_oled | confirms 8528 |
**Final**: 8528.72 - PASS

## Test 7: MOSFET Transistor
| is_electrical | yes | |
| electrical_function_group | semiconductor_ic_active | 8541-8542 |
| semiconductor_type | transistor_mosfet_igbt | **8541.29** |
**Final**: 8541.29 - PASS

## Test 8: Ethernet Cable (Cat 6, with RJ45)
| is_electrical | yes | |
| electrical_function_group | wire_cable_connector | **8544** |
| wire_cable_type | electric_conductor_with_connectors | **8544.42** |
**Final**: 8544.42 - PASS

## Test 9: Microwave Oven (Household)
| is_electrical | yes | |
| electrical_function_group | domestic_appliance_heating_cooling | 8509-8516 |
| domestic_appliance_type | other_domestic_appliance | **8516.50** |
**Final**: 8516.50 - PASS

## Test 10: Li-Ion Battery Pack (Laptop)
| is_electrical | yes | |
| electrical_function_group | battery_energy_storage | **8507** |
| battery_type | lithium_ion_li_ion | **8507.60** |
**Final**: 8507.60 - PASS

## Test 11: Power Transformer (Distribution, >650kVA)
| is_electrical | yes | |
| electrical_function_group | power_generation_motor_transformer | 8501-8505 |
| transformer_type | power_transformer_over_650kva | **8504.23** |
**Final**: 8504.23 - PASS

## Test 12: Headphones (Over-Ear, Wired)
| is_electrical | yes | |
| electrical_function_group | audio_sound_recording_reproduction | 8518 |
| audio_device_type | headphone_earphone_earbud | **8518.30** |
**Final**: 8518.30 - PASS

## Test 13: Printed Circuit Board (PCB, Bare)
| is_electrical | yes | |
| is_part_accessory | yes | parts |
| electrical_function_group | electronic_component_passive | 8532-8534 |
| passive_component_type | printed_circuit_board_pcb | **8534.00** |
**Final**: 8534.00 - PASS

## Test 14: Solar Panel (Photovoltaic Module, 300W)
| is_electrical | yes | |
| electrical_function_group | semiconductor_ic_active | 8541-8542 |
| semiconductor_type | photovoltaic_cell_solar_panel | **8541.43** |
**Final**: 8541.43 - PASS

## Test 15: Wi-Fi Router
| is_electrical | yes | |
| electrical_function_group | telecommunications_networking | **8517** |
| telecom_device_type | router_modem_gateway | **8517.62** |
**Final**: 8517.62 - PASS

## Test 16: Electric Motor (AC, 1.5kW)
| is_electrical | yes | |
| electrical_function_group | power_generation_motor_transformer | **8501** |
| motor_generator_power | exceeding_750_w_but_not_75_kw | 8501.51/52 |
**Final**: 8501.51 - PASS

## Test 17: Car Headlight Assembly (LED)
| is_electrical | yes | |
| electrical_function_group | automotive_electrical | 8511-8512 |
| vehicle_electrical_type | automotive_lighting_headlight_tail_light | **8512.20** |
**Final**: 8512.20 - PASS

## Test 18: Capacitor (Ceramic, Fixed, Under 1kV)
| is_electrical | yes | |
| electrical_function_group | electronic_component_passive | 8532-8536 |
| passive_component_type | capacitor | **8532.21** |
**Final**: 8532.21 - PASS

## Test 19: Microprocessor (CPU, x86)
| is_electrical | yes | |
| electrical_function_group | semiconductor_ic_active | 8541-8542 |
| semiconductor_type | integrated_circuit_ic_chip | **8542.31** |
**Final**: 8542.31 - PASS

## Test 20: Security Camera (IP, Wi-Fi)
| is_electrical | yes | |
| electrical_function_group | video_tv_display_recording | 8521,8525,8528 |
| video_display_type | other_video | **8525.89** |
**Final**: 8525.89 - PASS

**Pass Rate**: 20/20 (100%)
