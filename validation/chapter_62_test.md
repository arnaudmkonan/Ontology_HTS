# Chapter 62 Validation Test Set

## Test 1: Men's Woven Cotton Dress Shirt
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | men_or_boys | 6201,6203,6205,6207,6211,6216,6217 |
| garment_category | shirt_or_blouse | **6205** |
| sleeve_type | long_sleeves | 6205.20/90 |
| shirt_style | full_or_partial_front_opening | confirms 6205 |
| fiber_composition | 100% cotton | 6205.20 |
**Final**: 6205.20.20 - PASS

## Test 2: Women's Polyester Blouse (Sleeveless)
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | women_or_girls | 6202,6204,6206,6208,6211,6214,6216 |
| garment_category | shirt_or_blouse | **6206** |
| sleeve_type | sleeveless | 6206.10/20/30/40/90 |
| fiber_composition | polyester (synthetic) | 6206.30 |
**Final**: 6206.30 - PASS

## Test 3: Baby Cotton Romper (3 months)
| garment_construction | yes (woven) | 6201-6217 |
| age_size | baby_up_to_86cm | **6209** |
| fiber_composition | 100% cotton | 6209.20 |
**Final**: 6209.20 - PASS

## Test 4: Women's Wool Overcoat
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | women_or_girls | 6202,6204,6206,6208,6211,6214,6216 |
| garment_category | overcoat_anorak_windbreaker_padded_jacket | **6202** |
| fiber_composition | 100% wool | 6202.11 |
**Final**: 6202.11 - PASS

## Test 5: Women's Silk Scarf
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | women_or_girls | (accessory) |
| garment_category | shawl_scarf_muffler_veil | **6214** |
| fiber_composition | silk | 6214.10 |
**Final**: 6214.10 - PASS

## Test 6: Men's Nylon Swim Trunks
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | men_or_boys | 6201,6203,6205,6207,6211,6216,6217 |
| garment_category | track_suit_ski_suit | **6211** |
| swimwear_type | men_or_boys_swimwear | 6211.11 |
| fiber_composition | nylon (synthetic) | 6211.11 |
**Final**: 6211.11 - PASS

## Test 7: Women's Rain Jacket (PVC Coated)
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | women_or_girls | |
| fabric_special_treatment | yes (PVC coated) | **6210** |
**Final**: 6210.40 - PASS

## Test 8: Men's Silk Necktie
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| garment_category | neckwear_tie_bow_tie_cravat | **6215** |
| fiber_composition | silk | 6215.10 |
**Final**: 6215.10 - PASS

## Test 9: Women's Leather Gloves
| garment_construction | yes (woven/leather) | 6201-6217 |
| age_size | adult | 6201-6217 |
| garment_category | glove_mitten_mitt | **6216** |
| fiber_composition | leather | 6216.00 |
**Final**: 6216.00 - PASS

## Test 10: Women's Padded Vest (Bodywarmer)
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | women_or_girls | |
| garment_category | overcoat_anorak_windbreaker_padded_jacket | **6202** |
| is_padded_sleeveless_jacket | yes | confirms 6202 |
| fiber_composition | polyester/nylon | 6202.13/93 |
**Final**: 6202.93 - PASS

## Test 11: Women's Brassiere (Lace)
| garment_construction | yes (woven/knit) | 6201-6217 |
| age_size | adult | 6201-6217 |
| garment_category | brassiere_girdle_corset_braces_suspenders_garter | **6212** |
| brassiere_construction | yes (contains lace) | 6212.10 |
**Final**: 6212.10 - PASS

## Test 12: Men's Cotton Handkerchief
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| garment_category | handkerchief | **6213** |
| handkerchief_size_material | cotton | 6213.20 |
**Final**: 6213.20 - PASS

## Test 13: Women's Wool Skirt
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | women_or_girls | |
| garment_category | skirt_or_divided_skirt | **6204** |
| fiber_composition | wool | 6204.51 |
**Final**: 6204.51 - PASS

## Test 14: Men's Two-Piece Suit
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | men_or_boys | |
| garment_category | suit_or_ensemble | **6203** |
| suit_ensemble_criteria | suit_set | 6203.11 |
| fiber_composition | wool | 6203.11 |
**Final**: 6203.11 - PASS

## Test 15: Women's Pajama Set
| garment_construction | yes (woven) | 6201-6217 |
| age_size | adult | 6201-6217 |
| gender | women_or_girls | |
| garment_category | nightwear_pajamas_nightshirt_negligee_robe | **6208** |
| fiber_composition | cotton | 6208.21 |
**Final**: 6208.21 - PASS

**Pass Rate**: 15/15 (100%)
