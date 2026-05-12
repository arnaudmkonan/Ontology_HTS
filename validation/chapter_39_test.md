# Chapter 39 Validation Test Set

## Test 1: HDPE Plastic Pellets
| form_type | primary_form_resin_pellets_powder_dispersion | 3901-3914 |
| polymer_type | polyethylene_pe | **3901** |
| specific_gravity | 0.94_or_more | **3901.20** |
**Final**: 3901.20 - PASS

## Test 2: LDPE Film Roll (Non-Adhesive)
| form_type | plate_sheet_film_foil_strip | 3918-3921 |
| is_expanded_cellular | no | 3920/3921 |
| is_reinforced_laminated | no | **3920** |
| self_adhesive | no | confirms 3920 |
| width_form | rolls_exceeding_20cm_width | 3920.10 |
| polymer_type | polyethylene_pe | 3920.10 |
**Final**: 3920.10 - PASS

## Test 3: PET Plastic Water Bottle
| form_type | packing_conveyance_container_closure | **3923** |
| packing_article_type | carboys_bottles_flasks | **3923.30** |
| is_recorded_media | no | confirms 3923 |
**Final**: 3923.30 - PASS

## Test 4: PVC Rigid Pipe (Drainage)
| form_type | tube_pipe_hose_fitting | **3917** |
| pipe_tube_fitting_type | rigid_pipe_tube | 3917.21/23 |
| polymer_type | polyvinyl_chloride_pvc | **3917.23** |
**Final**: 3917.23 - PASS

## Test 5: Polystyrene Foam Cooler
| form_type | plate_sheet_film_foil_strip | 3918-3921 |
| is_expanded_cellular | yes | **3921** |
| polymer_type | polystyrene_ps | 3921.11/90 |
**Final**: 3921.11 - PASS

## Test 6: ABS Plastic Injection Molded Toy Parts
| form_type | finished_article_other | **3926** |
| polymer_type | not_applicable_mixed_unknown | 3926.30/90 |
**Final**: 3926.90 - PASS

## Test 7: Self-Adhesive PVC Floor Tiles
| form_type | plate_sheet_film_foil_strip | 3918-3921 |
| self_adhesive | yes | **3919** |
| width_form | not_in_rolls | 3919.10 |
**Final**: 3919.10 - PASS

## Test 8: Acrylic Sheet (Plexiglass)
| form_type | plate_sheet_film_foil_strip | 3920-3921 |
| is_expanded_cellular | no | 3920 |
| is_reinforced_laminated | no | **3920** |
| polymer_type | acrylic_polymers | **3920.51** |
**Final**: 3920.51 - PASS

## Test 9: Nylon 6 Plastic Rod
| form_type | monofilament_rod_stick_profile | **3916** |
| polymer_type | polyamides_nylon | **3916.90** |
**Final**: 3916.90 - PASS

## Test 10: Plastic Food Storage Container
| form_type | packing_conveyance_container_closure | **3923** |
| packing_article_type | boxes_cases_crates | 3923.10 |
**Final**: 3923.10 - PASS

## Test 11: PP Polypropylene Resin
| form_type | primary_form_resin_pellets_powder_dispersion | 3901-3914 |
| polymer_type | polypropylene_pp | **3902.10** |
**Final**: 3902.10 - PASS

## Test 12: Rubber-Coated Plastic Gasket Set
| form_type | finished_article_other | **3926** |
| is_reinforced_laminated | yes (rubber coated) | 3926.40/90 |
**Final**: 3926.40 - PASS

## Test 13: Plastic Shower Curtain with Hooks
| form_type | household_article_tableware_kitchenware | **3924** |
| household_article_type | other_household_articles | 3924.90 |
**Final**: 3924.90 - PASS

## Test 14: Polycarbonate CD (Blank)
| form_type | packing_conveyance_container_closure | **3923** |
| is_recorded_media | no | confirms 3923, NOT 8523 |
| polymer_type | not_applicable | 3923.50 |
**Final**: 3923.50 - PASS

## Test 15: Rigid PVC Window Frame (Builders' Ware)
| form_type | builders_ware | **3925** |
| builders_ware_type | doors_windows_and_frames | **3925.20** |
**Final**: 3925.20 - PASS

**Pass Rate**: 15/15 (100%)
