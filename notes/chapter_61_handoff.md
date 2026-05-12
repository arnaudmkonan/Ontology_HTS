# Chapter 61 Ontology — Hand-off Note

## Executive Summary

- **Total attributes produced**: 20 discriminating attributes
- **Total bundles defined**: 10 question bundles
- **Validation pass rate**: 20/20 (100%) test products reached correct heading
- **HTS revision**: 2026 HTS Revision 7 (dated 2026-02-20)
- **Source files**: 4 (chapter61_raw.txt, section_xi_notes.txt, cross_rulings_ch61.md, chapter_61_test.md)

---

## Attributes Produced (20 total)

### Tier 1: Chapter-Level Determination (Always Required)
1. `garment_construction` — Is it knitted/crocheted? (determines Chapter 61 vs. 62)
2. `is_garment_made_up` — Is it a finished garment, not fabric in piece form?
3. `age_size` — Baby (<=86cm) vs. Child vs. Adult (determines 6111 precedence)

### Tier 2: Heading Determination
4. `gender` — Men/boys vs. women/girls vs. unisex (determines 6101/6103/6105/6107 vs. 6102/6104/6106/6108)
5. `garment_category` — 19-option enum mapping to headings 6101-6117
6. `track_or_ski_suit` — Track/ski/swim determination for 6112
7. `hosiery_type` — Compression/pantyhose/tights/stockings/socks for 6115
8. `glove_coating` — Plastic/rubber coated vs. not for 6116
9. `neckwear_type` — Tie/scarf/shawl for 6117

### Tier 3: Subheading Determination
10. `fiber_composition` — Composition map with critical thresholds (23% wool, 70% silk, 25% leather)
11. `suit_ensemble_criteria` — Suit vs. ensemble vs. single piece for 6103/6104
12. `sleeve_type` — Long/short/sleeveless/tank (6105 vs. 6106 vs. 6109 vs. 6110)
13. `shirt_style_features` — Front opening + collar vs. pullover (6105/6106 vs. 6109/6110)
14. `neck_closing_features` — Drawstring, ribbed waistband, pockets below waist
15. `is_bib_and_brace_overall` — Bib with shoulder straps for 6103/6104
16. `fabric_special_treatment` — Rubberized/plastic coated for 6113

### Tier 4: Statistical Suffix / Fine Details
17. `stitch_density` — Stitches per 2cm (Stat. Note 3: <=9 = sweater)
18. `glove_use_type` — Sports vs. general for 6116
19. `has_fourchette` — Fourchettes present for 6116 statistical suffix
20. `front_closure_direction` — Left/right overlap for gender determination (Note 9)
21. `is_metal_thread` — Metal thread content

---

## Bundles Defined (10 total)

| Order | Bundle Name | Trigger Condition |
|-------|------------|-------------------|
| 1 | basic_garment_classification | Always asked first |
| 2 | fiber_composition_bundle | After garment category known |
| 3 | upper_body_details | Upper-body garments |
| 4 | suit_ensemble_details | Suits/jackets/trousers/shorts |
| 5 | bottom_garment_details | Trousers/shorts only |
| 6 | hosiery_details | Hosiery items |
| 7 | glove_details | Gloves/mittens |
| 8 | special_fabric_details | Coated/rubberized fabrics |
| 9 | neckwear_details | Accessories/scarves/ties |
| 10 | track_ski_swim_details | Athletic/swimwear |

---

## Attributes That Were Ambiguous — Resolution Notes

### 1. `garment_category`: 6109 (T-shirt) vs. 6110 (Sweater) Boundary
**Ambiguity**: The line between T-shirts and pullovers is blurry. A long-sleeve cotton V-neck could be argued either way.
**Resolution**: Relied on CROSS HQ 952370 which held that "T-shirts do not have long sleeves." Also, EN to 6109 defines T-shirts as "lightweight knitted garments of vest type." Combined with Chapter Note 4 (shirts have front opening) and Note 5 (6109 excludes drawstring/ribbed waist), we established a clear decision tree:
- Long sleeves => NOT 6109 => 6110
- Heavy embellishment (screen print, glitter) => NOT 6109 => 6110 (per CROSS N230437)
- Front opening/collar => NOT 6109 => 6105/6106

### 2. `garment_category`: 6105 (Shirt) vs. 6109 (T-shirt) vs. 6110 (Sweater)
**Ambiguity**: A polo shirt has a collar and short sleeves but is lightweight like a T-shirt.
**Resolution**: Chapter Note 4 provides the clearest guidance: "'Shirts' and 'shirt-blouses' are garments... having long or short sleeves and a full or partial opening starting at the neckline... and may also have a collar." A polo has a collar + partial opening (placket) = shirt = 6105/6106, not 6109.

### 3. `age_size`: Baby vs. Child Boundary at 86cm
**Ambiguity**: An 18-month-old may or may not exceed 86cm depending on growth.
**Resolution**: Used the HTS definition literally: "body height not exceeding 86 centimeters." For borderline cases (18-24 months), we recommend defaulting to 6111 if the importer states it's "for a baby" or lists baby sizing (6M, 12M, 18M, 24M). Toddler sizes (2T, 3T, 4T) typically exceed 86cm and go to regular headings.

### 4. `suit_ensemble_criteria`: Suit vs. Ensemble
**Ambiguity**: A two-piece set of jacket + skirt in identical fabric — is it a suit or an ensemble?
**Resolution**: Chapter Note 3 provides precise definitions. A suit REQUIRES a suit coat/jacket with 4+ panels on the outer shell + a lower body garment. An ensemble is broader but excludes suits and sleepwear. The key discriminator: does the jacket have 4+ panels on the outer shell? If yes => suit. If no but still a matching set => ensemble.

### 5. `track_or_ski_suit`: When Does a Ski Jacket Go to 6101 vs. 6112?
**Ambiguity**: A ski-jacket sold separately (not as part of a set).
**Resolution**: Chapter Note 7 defines ski-suits as "garments OR sets of garments" identifiable for skiing. A standalone ski-jacket (not part of a ski ensemble) is classified in 6101 (anorak/ski-jacket) per the heading text: "anoraks (including ski-jackets)". Only when presented as a "ski ensemble" (matching jacket + trousers) does it go to 6112.

---

## Attributes from CROSS Rulings (Not Obvious from HTS Text)

These attributes were added specifically because CROSS rulings revealed classification traps that the HTS text alone doesn't make obvious:

### 1. `embellishment_level` (implied in sleeve_type and shirt_style discussions)
**Source**: CROSS N230437, N274793
**Insight**: Heavy embellishments (screen printing all over, glitter, extensive embroidery) can PRECLUDE classification as a T-shirt in 6109 and shift the garment to 6110 (pullover) or 6114 (other garment). This is not stated anywhere in the HTS text but has been consistently applied in CBP rulings. The reasoning: such features make the garment "not of a kind commonly known as a T-shirt."

### 2. `stitch_density`
**Source**: HQ 963444
**Insight**: While Statistical Note 3 is part of the HTS, its practical application came from CROSS rulings. CBP has used stitch count to determine whether a garment is statistically a "sweater." This requires laboratory analysis (cost=5) and is critical for 10-digit classification within 6110.

### 3. `fabric_special_treatment` — Coated Fabrics in 6113
**Source**: Multiple CROSS rulings on rubberized garments
**Insight**: Garments made of rubberized knitted fabric (heading 5903/5906/5907) go to 6113, not their "natural" garment heading. This is a common importer mistake — they describe a "rain jacket" but if it's rubberized knit, it's 6113, not 6101.

### 4. `hosiery_type` — Medical Compression vs. Regular
**Source**: HQ H354096 (2026)
**Insight**: Graduated compression hosiery gets special 6115.10 treatment. But there's a nuanced boundary between "support hosiery" (6115) and "orthopedic appliances" (9021). CBP held that a "foot drop sock" with integrated cable support system is still 6115.96.60, NOT 9021, because it wasn't "ejusdem generis" with the orthopedic appliances listed in 9021 (splints, fracture appliances).

---

## Open Questions for Human Broker Review

### Question 1: Sleepwear vs. Loungewear vs. Outerwear Boundary
**Severity**: HIGH
**Description**: CROSS rulings 961190 and 960926 show ongoing disputes about whether garments are sleepwear (6107/6108) or loungewear/outerwear (6103/6104/6109/6110). CBP looks at fabric weight, styling features (pockets, closures), and marketing. However, there is no quantitative threshold in the HTS. A human broker needs to define:
- At what fabric weight (gsm) does a garment shift from sleepwear to outerwear?
- Are pockets always an indicator of outerwear?
- How should marketing description ("loungewear" vs. "pajamas") be weighted?

**Recommendation**: Add an `intended_use_sleep_vs_outer` attribute with careful guidance, but flag for broker review.

### Question 2: 10-Digit Statistical Suffix Ambiguity
**Severity**: MEDIUM
**Description**: The HTS includes statistical suffixes (10-digit level) that often depend on factors not easily ascertainable from a product description. For example:
- 6109.10 has suffixes 10 (men's) and 20 (boys') — how to distinguish "men's" vs. "boys'" sizing without size charts?
- 6110.20 has multiple suffixes based on style and stitch count
- 6115.94 vs. 6115.96 may depend on denier/weight

**Question for broker**: Should the ontology attempt to reach the full 10-digit statistical suffix, or stop at the 8-digit subheading level and defer the last 2 digits to a human classifier?

### Question 3: Fiber Composition Verification
**Severity**: HIGH
**Description**: The fiber composition attribute is the single most important subheading discriminator, but importers often don't know exact percentages. CROSS rulings show that CBP requires lab analysis for disputed classifications. 
**Question for broker**: 
- Should the system accept "I don't know, it feels like cotton" and default to the most common fiber?
- Should we add a `fiber_composition_confidence` attribute?
- At what point should the system require a lab test vs. accept the importer's description?

### Question 4: Unisex Sizing
**Severity**: MEDIUM
**Description**: Chapter Note 9 says garments that "cannot be identified as either men's or boys' garments or as women's or girls' garments are to be classified in the headings covering women's or girls' garments." This means unisex garments default to women's headings. However, many importers market garments as "unisex" when they have gender-specific features.
**Question for broker**: Should the system explicitly ask "Is this marketed as unisex?" or always try to determine gender from construction features (closure direction, cut)?

### Question 5: "Similar Articles" Scope
**Severity**: LOW
**Description**: Multiple headings use the phrase "and similar articles" (6101, 6102, 6110, 6114, 6117). This is inherently subjective.
**Question for broker**: Should the ontology include a catch-all `similar_to_known_type` attribute, or should garments that don't clearly match a defined category always default to 6114 (other garments) or 6117 (other accessories)?

---

## Files Delivered

```
hts-ontology/
├── source/
│   ├── chapter61_raw.txt          # Full Chapter 61 text from HTS PDF (165KB)
│   ├── chapter61_raw.pdf          # Original PDF from hts.usitc.gov
│   ├── section_xi_notes.txt      # Section XI notes and exclusions
│   └── cross_rulings_ch61.md     # 30+ representative CROSS rulings
├── chapters/
│   └── chapter_61.yaml           # Full attribute ontology (this deliverable)
├── validation/
│   └── chapter_61_test.md        # 20-product validation test set
└── notes/
    └── chapter_61_handoff.md     # This file
```

---

## Recommended Next Steps

1. **Broker review of 5 open questions** above before production deployment
2. **Add country-of-origin and quota/category attributes** for complete entry filing (these are outside Chapter 61 text but needed for full customs entries)
3. **Build decision tree visualization** from the YAML for importer self-service
4. **Integrate fiber composition database** (common fabric blends with typical percentages)
5. **Consider adding `intended_use` attribute** for the sleepwear/loungewear/outerwear distinction
