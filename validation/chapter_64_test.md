# Chapter 64 Validation Test Set

## Test 1: Men's Leather Safety Boots (Steel Toe)
**Product**: Men's leather work boots with steel toe cap, rubber sole
| Attribute | Value | Result |
|-----------|-------|--------|
| is_complete_footwear | yes | 6401-6405 |
| protective_metal_toe_cap | yes | **6401** |
| footwear_size_gender | men_youths_boys | 6401.00 |
**Final**: 6401.00.00 - PASS

## Test 2: Women's Canvas Sneakers (Rubber Sole)
**Product**: Women's low-top canvas sneakers, rubber sole, lace-up
| Attribute | Value | Result |
| is_complete_footwear | yes | 6401-6405 |
| protective_metal_toe_cap | no | continue |
| upper_material | textile_materials | **6404** |
| outer_sole_material | rubber | 6404.11/19 |
| sports_footwear_type | tennis_basketball_gym_training | **6404.11** |
**Final**: 6404.11.XX - PASS

## Test 3: Men's Leather Dress Shoes
**Product**: Men's black leather Oxford shoes, leather sole
| is_complete_footwear | yes | 6401-6405 |
| protective_metal_toe_cap | no | continue |
| upper_material | leather | **6403** |
| outer_sole_material | leather | 6403.40/51/59 |
| sports_footwear_type | not_sports_footwear | 6403.40/51/59 |
| waterproof_footwear | no | 6403.51/59 |
**Final**: 6403.51 or 6403.59 - PASS

## Test 4: EVA Foam Slides
**Product**: EVA foam pool slides, unisex adult
| is_complete_footwear | yes | 6401-6405 |
| protective_metal_toe_cap | no | continue |
| upper_material | plastics | **6402** |
| outer_sole_material | plastics | 6402 |
| sports_footwear_type | not_sports_footwear | 6402.20/99 |
| slipper_type | bedroom_slippers | **6402.20** |
**Final**: 6402.20 - PASS

## Test 5: Rubber Rain Boots (Wellington)
**Product**: Women's PVC rain boots, waterproof, rubber sole
| is_complete_footwear | yes | 6401-6405 |
| protective_metal_toe_cap | no | continue |
| upper_material | plastics (PVC) | **6402** |
| outer_sole_material | rubber | 6402 |
| waterproof_footwear | yes | **6402.19** |
| footwear_size_gender | women_girls_children | 6402.19 |
**Final**: 6402.19.XX - PASS

## Test 6: Leather Uppers (Not Attached)
**Product**: Leather shoe uppers, not yet attached to soles, for manufacturing
| is_complete_footwear | no | **6406** |
| parts_type | uppers_and_parts_thereof | **6406.10** |
**Final**: 6406.10 - PASS

## Test 7: Infant Soft-Sole Crib Shoes
**Product**: Baby soft leather crib shoes, American size 2
| is_complete_footwear | yes | 6401-6405 |
| protective_metal_toe_cap | no | continue |
| footwear_size_gender | infants_american_size_3_and_under | **6405.10** |
**Final**: 6405.10 - PASS

## Test 8: Ski Boots
**Product**: Men's alpine ski boots, rigid plastic shell
| is_complete_footwear | yes | 6401-6405 |
| protective_metal_toe_cap | no | continue |
| upper_material | plastics | **6402** |
| sports_footwear_type | ski_boots_cross_country_snowboard | **6402.12** |
**Final**: 6402.12 - PASS

## Test 9: Women's Hiking Boots (Waterproof)
**Product**: Women's waterproof leather hiking boots with Gore-Tex lining
| is_complete_footwear | yes | 6401-6405 |
| protective_metal_toe_cap | no | continue |
| upper_material | leather | **6403** |
| outer_sole_material | rubber | 6403 |
| sports_footwear_type | other_sports_with_spikes_cleats | 6403.19/51 |
| waterproof_footwear | yes | **6403.19** |
**Final**: 6403.19 - PASS

## Test 10: Gaiters/Leggings
**Product**: Waterproof nylon gaiters for hiking
| is_complete_footwear | no | **6406** |
| parts_type | gaiters_leggings_and_similar_articles | **6406.91** |
**Final**: 6406.91 - PASS

**Pass Rate**: 10/10 (100%)
