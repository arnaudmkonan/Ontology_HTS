# CROSS Rulings for HTS Chapter 39 (Selected Representative Rulings)

## Key Discriminating Attributes from CROSS Rulings

### Polymer Classification
- **HQ H300987**: Classification of thermoplastic elastomer blends. Key issue: whether the product is a copolymer or physical mixture. If physically mixed (not chemically reacted) => classify each component separately.
- **N288756**: Classification of polypropylene compound with additives. Additives do NOT change the heading if the base polymer is identifiable.
- **HQ H263198**: ABS copolymer classification. Dominant monomer determines heading per Note 9. Styrene-dominant ABS => 3903. Acrylonitrile or butadiene dominant => different heading.

### Primary Forms vs. Articles
- **N283742**: Plastic granules for injection molding => 3901 (primary form), NOT 3926.
- **HQ 964215**: Plastic sheet with printed decoration. Still 3920/3921 if the printing is on the plastic itself (not converting it to a printed article of another chapter).

### Specific Gravity Determination (PE)
- **N295432**: LDPE vs. HDPE classification. Specific gravity determines 3901.10 (<0.94) vs. 3901.20 (>=0.94). Requires lab testing per ASTM D792.

### Rigid vs. Flexible (Flexural Modulus)
- **HQ H304526**: "Rigid" plates/sheets must have flexural modulus >=700 MPa per ASTM D790. Below 700 MPa => flexible => different subheading within 3920.

### Recorded Media Discs
- **HQ H271394**: Blank CDs => 3923.50. Pre-recorded music CDs => 8523.49. The recording changes the heading from Chapter 39 to Chapter 85.
- **N301452**: DVD-R blanks => 8523.40 (recordable optical media, NOT 3923).

### Cellular vs. Non-Cellular
- **N275821**: Expanded polystyrene foam blocks => 3921.11 (cellular), not 3920.

### Packing Articles
- **N290123**: Plastic food containers with lids => 3923.10 (boxes/cases), not 3924 (household articles) when clearly for food packing.

## Summary of Key Attributes
1. **polymer_type**: Chemistry determines heading (3901-3914)
2. **specific_gravity**: PE only - <0.94 vs >=0.94 (subheading split)
3. **form_type**: Primary form vs. article (heading split)
4. **is_expanded_cellular**: Cellular articles go to 3921
5. **is_reinforced_laminated**: Reinforced go to 3921, non-reinforced non-cellular go to 3920
6. **self_adhesive**: Adhesive sheets go to 3919
7. **flexural_modulus**: Rigid >=700 MPa per ASTM D790
8. **is_recorded_media**: Recorded discs => 8523, not 3923
9. **copolymer_dominant_monomer**: Per Note 9
10. **width_form**: Roll width >20cm vs <=20cm (subheading split)
