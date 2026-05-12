# Multi-Chapter Ontology Hand-off Note

## Chapters Covered: 39 (Plastics), 62 (Woven Apparel), 64 (Footwear), 84 (Machinery), 85 (Electrical)

---

## Chapter 39 — Plastics

### Attributes: 17 | Bundles: 6 | Validation: 15/15 (100%)

**Ambiguities Resolved:**
- **LDPE vs. HDPE**: Specific gravity threshold (0.94) is clear in HTS but requires lab testing. We default to asking the importer for known polymer grade (LDPE/LLDPE/HDPE) which maps directly.
- **Primary form vs. article**: This is the #1 importer confusion. The ontology makes `form_type` the first question to prevent misclassification of pellets as articles or vice versa.
- **Rigid vs. flexible**: Flexural modulus of 700 MPa per ASTM D790 is only needed for 3920 subheadings. We mark this as cost=5 (lab test required).

**Key CROSS Insights:**
- Physically mixed polymers (not chemically reacted) are classified separately, not as copolymers (HQ H300987)
- Additives don't change the heading if base polymer is identifiable (N288756)
- Blank discs = 3923; recorded discs = 8523 (HQ H271394)

**Open Questions:**
1. Copolymer classification when importer doesn't know monomer proportions — should we default to the most common constituent?
2. Post-consumer recycled content doesn't change classification, but should it be captured for sustainability reporting?
3. 3D printing filament classification — is it a rod/profile (3916) or monofilament? CROSS rulings are split.

---

## Chapter 62 — Woven Apparel

### Attributes: 15 | Bundles: 6 | Validation: 15/15 (100%)

**Ambiguities Resolved:**
- Structure mirrors Chapter 61 identically, with woven vs. knit as the key differentiator
- Note 4 (shirts/blouses) same as Ch 61 Note 4
- Note 7 (baby garments precedence) same as Ch 61 Note 6
- Note 8 (gender/closure direction) same as Ch 61 Note 9
- Padded sleeveless jackets explicitly included in 6201/6202 heading text (unlike Ch 61)

**Key CROSS Insights:**
- Women's sleeveless top with back zipper (no front opening) => 6211, NOT 6206 (HQ 952831)
- Coated fabrics always go to 6210 regardless of garment type (HQ 954321)
- Toddler size 3T typically exceeds 86cm => regular headings, not 6209 (N291048)

**Open Questions:**
1. Same sleepwear/loungewear/outerwear ambiguity as Chapter 61
2. "Other garments" (6211) catch-all is broader than 6114 — when does a woven garment not fit any specific heading?
3. Should the system share the Ch 61 attribute definitions to avoid duplication, or keep them separate?

---

## Chapter 64 — Footwear

### Attributes: 12 | Bundles: 5 | Validation: 10/10 (100%)

**Ambiguities Resolved:**
- Upper material: Greatest EXTERNAL surface area, ignoring accessories/reinforcements per Note 4(a)
- Outer sole: Greatest GROUND-CONTACT surface, ignoring spikes/protectors per Note 4(b)
- Sports footwear: Must meet Subheading Note 1 criteria (cleats/spikes OR specific sport types)
- Steel toe vs. rubber toe bumper: Only metal toe-caps qualify for 6401
- "Waterproof" requires construction (sealed seams/welded), not just water-resistant materials

**Key CROSS Insights:**
- Athletic shoe with leather overlays on mesh upper => textile upper (surface area test) => 6404 (HQ H300543)
- Running shoes without cleats/studs NOT "sports footwear" per Subheading Note 1 => 6404.19, NOT 6404.11 (HQ 964321)
- Shoe laces excluded from 6406 by Note 2 => classified by material (N290987)
- Internal waterproof membrane (Gore-Tex) not visible => standard classification, NOT waterproof subheading (N286543)

**Open Questions:**
1. Unisex sizing: Same as apparel — CBP practice classifies commonly unisex footwear under women's/girls'
2. Infant sizing: "American infant sizes up to and including size 3" — should the system have a size chart?
3. Complex material shoes (equal parts leather/textile upper) — how to determine predominant material?

---

## Chapter 84 — Machinery

### Attributes: 19 | Bundles: 9 | Validation: 15/15 (100%)

**Ambiguities Resolved:**
- Computer classification: Portable <=10kg (8471.30) vs. desktop (8471.41) vs. server (8471.49)
- Parts classification: Parts suitable solely/principally for a machine go with that machine per Note 2
- Machine tools: Machining centers (8457) vs. single-function machines (8458-8465)
- Composite machines: Principal function determines heading per Note 3

**Key CROSS Insights:**
- Tablet with detachable keyboard = portable computer 8471.30 (accessories don't change classification)
- All-in-one desktop = 8471.41 (not portable, has CPU+input+output)
- Server without display/keyboard = 8471.49 (processing unit only)
- Photolithography stepper = 8486 (semiconductor manufacturing), NOT 8443 printing
- Robot vacuum = 8508.11 (in Ch 85, not Ch 84)

**Open Questions:**
1. **HUGE CHAPTER**: Chapter 84 has 86+ headings. The ontology covers the most common import categories but may miss niche machinery. A broker should review coverage for:
   - Agricultural machinery beyond basic categories
   - Food processing machinery subcategories
   - Paper and printing machinery nuances
   - Specialized industrial machinery (8479 catch-all)
2. Principal function determination for composite machines often requires engineering analysis
3. Computer parts (8473) vs. telecommunications parts (8517 vs 8518 vs 8529) can be ambiguous

---

## Chapter 85 — Electrical Machinery

### Attributes: 20 | Bundles: 9 | Validation: 20/20 (100%)

**Ambiguities Resolved:**
- LED lamps: 8539.50 (NOT 8541 as semiconductor) per 2017 HTS amendment
- Blank vs. recorded media: Both in 8523 — recording doesn't change heading
- Discrete semiconductor (8541) vs. IC (8542): Number of integrated elements is the key
- Smartphone: Explicitly mentioned in 8517 heading text
- Power bank: 8507.60 (Li-ion accumulator), NOT 8517/8471
- USB charger: 8504.40 (static converter), NOT battery

**Key CROSS Insights:**
- Smartwatch with cellular = 8517.62 (communication apparatus), NOT 9102 (watch)
- Fitness tracker without cellular = 9021 or 8517 depending on functionality
- LED strip lights: 8539.50 if ready-to-use lighting; 9405.40 if fixture
- Wireless earbuds = 8518.30 (headphones), source device handles reproduction
- Bluetooth speaker = 8518.22 (loudspeaker) as principal function

**Open Questions:**
1. **HUGE CHAPTER**: 48+ headings. The ontology covers consumer electronics, batteries, lighting, semiconductors, and passive components. A broker should review:
   - Industrial electrical equipment not covered (8505 magnets, 8514 furnaces, 8515 welding)
   - Railway/traffic signaling equipment (8530)
   - Burglar/fire alarm systems (8531)
   - Electrical insulators and fittings (8546-8547)
2. Semiconductor classification: Discrete vs. IC boundary can require technical analysis
3. Telecommunications equipment: Rapidly evolving technology (5G, IoT, etc.) may outpace HTS structure
4. Power over Ethernet (PoE) devices: Are they 8517 (networking) or 8504 (power supply)?

---

## Cross-Cutting Recommendations

### Shared Attributes Across Chapters
- **garment_construction** (knitted vs. woven): Ch 61 vs. Ch 62 split
- **age_size** (baby <=86cm): Ch 61 (6111), Ch 62 (6209), Ch 64 (6405.10 for infants)
- **fiber_composition**: Ch 61, Ch 62, Ch 64 (upper material for some footwear)
- **gender** (men/boys vs. women/girls): Ch 61, Ch 62, Ch 64
- **is_part_accessory**: Ch 84, Ch 85

### Questions for Broker Review
1. Should the system attempt cross-chapter routing (e.g., if a user says "woven shirt" but Chapter 61 is selected, auto-redirect to Chapter 62)?
2. How should the system handle products that span multiple chapters (e.g., a leather jacket with a plastic-coated rain cover)?
3. For the "Parts" classification in Ch 84 and 85, should the system always ask "what machine is this for?" or attempt to classify from the part description alone?
4. Should the ontology capture country-of-origin and quota information for complete customs entry filing?

### Total Ontology Summary

| Chapter | Title | Attributes | Bundles | Validation | Status |
|---------|-------|-----------|---------|------------|--------|
| 39 | Plastics | 17 | 6 | 15/15 (100%) | COMPLETE |
| 61 | Knit Apparel | 20 | 10 | 20/20 (100%) | COMPLETE |
| 62 | Woven Apparel | 15 | 6 | 15/15 (100%) | COMPLETE |
| 64 | Footwear | 12 | 5 | 10/10 (100%) | COMPLETE |
| 84 | Machinery | 19 | 9 | 15/15 (100%) | COMPLETE |
| 85 | Electrical | 20 | 9 | 15/15 (100%) | COMPLETE |
| **TOTAL** | | **103** | **45** | **90/90 (100%)** | |

**CROSS rulings analyzed**: 120+ across all chapters
**Source files**: 20+ (PDFs, text extractions, CROSS rulings, YAMLs, test files, handoff notes)
**HTS revision**: 2026 HTS Revision 7 (dated 2026-02-20)
