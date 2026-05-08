---
# MIOP terms
methodology_category: sample collection
project: NOAA Pacific Marine Environmental Laboratory Ocean Molecular Ecology Group protocols
purpose: biodiversity assessment objective [OBI:0001969]
analyses: filtration [OBI:0302885], environmental material collection process [OBI:0600012]
geographic_location: North East Pacific Ocean [GAZ:00013765], Bering Sea [GAZ:00008990], Arctic Ocean [GAZ:00000323], Lake Washington [GAZ:00008722]
broad_scale_environmental_context: marine biome [ENVO:00000447], marine photic zone [ENVO:00000209], freshwater biome [ENVO:00000873]
local_environmental_context: oceanic epipelagic zone biome [ENVO:01000035], marine benthic biome [ENVO:01000024], freshwater lake biome [ENVO:01000252], estuary [ENVO:00000045]
environmental_medium: sea water [ENVO:00002149], fresh water [ENVO:00002011]
target: deoxyribonucleic acid (DNA) [NCIT:C449], environmental DNA [NCIT:C169106]
creator: Shannon Brown, Han Weinrich, Zachary Gold
materials_required: filtration [OBI:0302885]
skills_required: sterile technique, pipetting skills, standard molecular technique, research vessel experience
time_required: 75
personnel_required: 1
language: en
issued: 2025-10-06
audience: scientists
publisher: NOAA Pacific Marine Environmental Laboratory Ocean Molecular Ecology Program; University of Washington Cooperative Institute for Climate, Ocean, & Ecosystem Studies
hasVersion: 1
license: CC0 1.0 Universal
maturity level: mature

# FAIRe terms
samp_category: sample
env_broad_scale: marine biome [ENVO:00000447], marine photic zone [ENVO:00000209], freshwater biome [ENVO:00000873]
env_local_scale: oceanic epipelagic zone biome [ENVO:01000035], marine benthic biome [ENVO:01000024], freshwater lake biome [ENVO:01000252], estuary [ENVO:00000045]
env_medium: sea water [ENVO:00002149]
habitat_natural_artificial_0_1: 0
samp_collect_method: CTD Niskin rosette, ROV, hand deploy
samp_collect_device: Niskin bottle
samp_size: 1000
samp_size_unit: mL
---

# NOAA PMEL OME Plankton Net Tow Weight Displacement and Extraction

## PROTOCOL INFORMATION

### Minimum Information about an Omics Protocol (MIOP)

- MIOP terms are listed in the YAML frontmatter of this page.
- See [MIOP_definition.md](https://github.com/BeBOP-OBON/0_protocol_collection_template/blob/main/MIOP_definition.md) for list and definitions.

### Making eDNA FAIR (FAIRe)

- FAIRe terms are listed in the YAML frontmatter of this page.
- See <https://fair-edna.github.io/download.html> for the FAIRe checklist and more information.
- See <https://fair-edna.github.io/guidelines.html#missing-values> for guidelines on missing values that can be used for missing FAIRe or MIOP terms.

### Authors

- All authors known to have contributed to the preparation of this protocol, including those who filled in the template.
- Visit https://orcid.org/ to register for an ORCID.
- Date is the date the author first worked on the protocol.

| PREPARED BY  | AFFILIATION  | ORCID        | DATE       |
| ------------ | ------------ | ------------ | ---------- |
|Shannon Brown | Ocean Molecular Ecology, NOAA PMEL & UW CICOES  | 0000-0001-9808-2638 |2025-10-28|
|Karina Lai | Ocean Molecular Ecology, NOAA PMEL & UW CICOES  | 0009-0008-9236-6128 |2025-10-28|

### Related Protocols

- This section contains protocols that should be known to users of this protocol.
- Include the link to each protocol.
- Include the version number and release date (if available).
- Internal/External: "Internal" are derivative or altered protocols, or other protocols in this workflow. "External" are protocols from manufacturers or other groups.

| PROTOCOL NAME | LINK         | VERSION      | RELEASE DATE | INTERNAL/EXTERNAL |
| ------------- | ------------ | ------------ | ------------ | ----------------- |

### Protocol Revision Record

- Version numbers start at 1.0.0 when the protocol is first completed and will increase when changes that impact the outcome of the procedure are made (patches: 1.0.1; minor changes: 1.1.0; major changes: 2.0.0).
- Release date is the date when a given protocol version was finalised.
- Description of revisions includes a brief description of what was changed relative to the previous version.

| VERSION | RELEASE DATE | DESCRIPTION OF REVISIONS |
| ------------- | ------------- | ------------- |
| 1.0.0 |  | Initial release |

### Acronyms and Abbreviations

| ACRONYM / ABBREVIATION | DEFINITION |
| ------------- | ------------- |
|CICOES| Cooperative Institute for Climate, Ocean, & Ecosystem Studies
| CTD | Conductivity Temperature Depth |
|DNA	|Deoxyribonucleic acid|
|DV	|Displacement volume|
|eDNA	|environmental DNA|
|EtOH| Ethanol|
|NOAA|National Oceanic and Atmospheric Administration
|OME	|Ocean Molecular Ecology|
|PMEL	|Pacific Marine Environmental Laboratory|
|PPE| Personal protective equipment |
|RO| Reverse Osmosis|
|UW| University of Washington

### Glossary

| SPECIALISED TERM | DEFINITION |
| ------------- | ------------- |
| Field blank | Sampling negative control. Typically, distilled or reverse osmosis water is run through a filter like a seawater eDNA sample to control for contamination in the field sampling step.  |


## BACKGROUND

### Summary
This protocol describes the protocol for extraction of zooplankton net tow samples. The protocol includes two types of extractions: a) ethanol and b) zooplankton extraction. 

a) The protocol outlines steps required for extraction from ethanol including weight displacement, ethanol subsampling and filtering. Ethanol extraction using disc filters can be referred to in [NOAA-PMEL-OME-eDNA-DiscFilters-Extraction-Protocol-Centrifuge-BeBOP](https://github.com/HanWeinrich/NOAA-PMEL-OME_eDNA_DiscFilters_Extraction_Protocol_Centrifuge_BeBOP/blob/main/NOAA-PMEL-OME_eDNA_DiscFilters_Extraction_Protocol_Centrifuge.md).

b) The protocol outlines steps required for zooplankton extraction including weight displacement, plankton splitting, and zooplankton extraction using a Qiagen PowerSoil Pro Kit. 

These protocols are used by the NOAA PMEL Ocean Molecular Ecology (OME) Group for all net tow extractions.


### Method Description and Rationale



### Spatial Coverage and Environment(s) of Relevance



### Personnel Required

One person with molecular biology experience. Two people are recommended for the weight displacement and plankton splitting protocols.

### Safety

Buffer AW1 from the DNeasy Blood & Tissue Kit contains guanidine hydrochloride and is classified as category 4 for acute toxicity [(Safety Data Sheet)](https://www.qiagen.com/binary/resource/sds/800000000214-en-GB-IE--1/214-BufferAW1-en-GB-IE--1.00000.pdf). Additional care should be taken when working with this buffer. From the DNeasy PowerSoil Pro Kit, Solution EA and Solution C5 are flammable and should not be exposed to an open flame. Solution CD1 and Solution CD3 contain chaotropic salts, which can form highly reactive compounds when combined with bleach. Additional care should be taken when working with these solutions. For other reagents, standard precautions, including wearing PPE, should be taken to avoid skin and eye exposure to chemicals.



### Training Requirements

Molecular biology training (including, at a minimum, sterile technique and pipetting technique) is required to conduct this protocol. 

### Time Required to Execute the Procedure

The time needed varies widely based on the number and type of samples collected. On average, weight displacement of one sample and sterilization of all equipment used takes 20 minutes. Weight displacement for thicker samples or samples with higher volume will take longer to pass through the sieve. On average, plankton splitting of one sample and sterilization of all equipment used takes 20 minutes.

## EQUIPMENT

- Description: E.g., "filter".
- Product Name and Model: Provide the official name of the product.
- Manufacturer: Provide the name of the manufacturer of the product.
- Quantity: Provide quantities necessary for one application of the standard operating procedure (e.g., number of filters).
- Remark: For example, some of the consumables may need to be sterilized, some commercial solutions may need to be diluted or shielded from light during the operating procedure.

For a singular cast with three unique samples taken (one sample per Niskin):

| DESCRIPTION | PRODUCT NAME AND MODEL | MANUFACTURER | QUANTITY | REMARK |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| **Durable equipment** |
|BioSafety II cabinet|Biological safety cabinet (INT-1100A2)|Kewaunee|1|Can be substituted with generic; internal UV light required.|
| UV crosslinker | UV crosslinker AH (115V), 234100 | Boekel Scientific  | 1 | Recommended not required; can be substituted. |
| 100μm mesh size sieves |  |  | 3 | Must be sterilizable with bleach and UV. |
| Funnels |  |  | 3 | Must be sterilizable with bleach and UV |
| 1L graduated cylinders |  |  | 6 | Must be sterilizable with bleach and UV. |
|Wash bottles|Safety wash bottles, 500 mL, for buffered EtOH, 70% EtOH, 10% bleach|VWR|3|Can be substituted with generic bottles, but we recommend purchasing different-colored bottles for each reagent. Must be sterilized before use. |
| Vacuum manifold |  PVC vacuum manifold, 3-Position, standard cup, 2-way valve  | Sterlitech | 1 | Can be substituted with generic; must fit 3/8” ID vacuum tubing. | 
| Stoppers | Neoprene stoppers, size #08 | Generic | 1 | Can be purchased with a hole, or use a drill to create an appropriately sized hole for the filter cup adaptors. |
| Pump | Standard vacuum pump | Generic | 1 |  |
| Vacuum bottle | Heavy-duty carboy | Millipore Sigma | 1 | Can be substituted with generic; recommend at least 5 L to support the filtering of multiple samples. |
| Nalgene quick disconnect port lid | Quick filling/venting closures | Millipore Sigma | 1 | Must fit 3/8' ID tubing and vacuum bottle. |
| Tubing | Non-phthalate PVC vacuum tubing (10 ft) | Fisher Scientific | 1 | Can be substituted with generic if appropriate diameter for pump. |
| Plankton splitter |  |  | 2 |  |
| Blender |  |  | 1 |  |
| Heatshaker | Fisherbrand incubating mini-shaker | Fisher Scientific | 1 | Can be substituted with generic; hot bath not recommended for sterility reasons. |
| Centrifuge | Eppendorf 5425 R  | Fisher Scientific | 1 | Can be substituted with generic - needs to fit 1.5 mL tubes and 5 mL tubes (exchangeable rotors). |
| Vortex | Analog vortex mixer | Fisher Scientific | 1 | Can be substituted with generic. |
|Pipettor: 20 - 200 μL	|Pipetman P200L|Gilson|	1|Can be substituted with any accurate pipettor.|
|Pipettor: 100-1000 μL	|Pipetman P1000	|Gilson	|1|Can be substituted with any accurate pipettor.|
|Serological pipette controller |United Scientific pinPoint pipette controller|Fisher Scientific|1|Can be substituted with generic. Only required for EtOH aliquoting.|
| Double-ended lab spatula | | Generic | 3 | Must be metal to be flame sterilizable. | 
|Flat-edge forceps | Steel forceps | Generic|2 |Must have tips small enough to fit in a 5 mL tube and safely handle the filter, must be flame sterilizable.|
| Lighter | | Generic | 1 |   |
| Plastic bin | |  | 1 | For sterilizing equipment | 
| **Consumable equipment** |
| 200 μL pipette tips  | TipOne RPT filter tips 200 μL graduated| USA Scientific |96 | Can be subsituted with generic. Must be sterile and filtered. |
| 1000 μL pipette tips  | TipOne RPT filter tips 1000 μL | USA Scientific |220 | Can be subsituted with generic. Must be sterile and filtered. |
|Serological pipettes |50 mL serological pipettes|Fisher Scientific|||
| 50 mL tubes | Falcon 50 mL high clarity conical centrifuge tube | Corning Falcon | Number of samples | Can be substituted with generic. Must be sterile. |
| Foil | Aluminium Foil | Generic | 1 | |
| Kimwipes | Delicate task wipes | Kimtech | 1 | Can be substituted with generic. Must be lint-free.|
| Parafilm | Parafilm  | Sigma Aldrich | | |
| Nitrile gloves | Powder free nitrile gloves | Fisher Scientific |2 pairs | Can be subsituted with generic nitrile gloves. Does not come sterile, must be sterilized before use (10% bleach followed by 70% EtOH) |
| Filter cups | Disposable filter funnel, sterile, 100 ml | Sterlitech | 4 | Can be substituted with generic. If not purchased with 0.2 µm PVDF filter, must replace filter before filtering the sample. |
| 0.2 µm PVDF or PES filter | PVDF or PES membrane filters, 0.2 µm, 47mm, 100/Pk | Sterlitech | 4| Can be substituted with generic; must cover entire surface area of filter cup. |
| Field notebook | Durable, hardcover lab notebook | Generic | 1 | Dedicated to fieldwork | 
| Writing utensils | Pens and sharpies | Generic | 2 |Not made of wood - must be able to be wiped down with bleach/EtOH.  |
| QIAGEN Extraction Kit | Qiagen PowerSoil Pro Kit | QIAGEN | 1 |  |
| *Qiagen kit consumables* |  |  |  |  |
| PowerBead Pro tubes |  | **Included in kit** |  | Kit contains 250 tubes - sufficient for ? extractions using this protocol. |
| Spin columns | MB spin column | **Included in kit** |  |  Kit contains 250 tubes - sufficient for ? extractions using this protocol. |
| Microcentrifuge tubes | 2mL microcentrifuge tube | **Included in kit** |  |  Kit contains 500 tubes - sufficient for ? extractions using this protocol. |
| Elusion tubes | 1.5mL elusion tube | **Included in kit** |  |  Kit contains 250 tubes - sufficient for ? extractions using this protocol. |
| Collection tubes | 2mL collection tube  | **Included in kit** |  |  Kit contains 500 tubes - sufficient for ? extractions using this protocol. |
| *Qiagen kit chemicals* |  |  |  |  |
| Solution CD1 | Qiagen Solution CD1 | **Included in kit, may need to purchase additional** |  | Kit contains 200mL - sufficient for ? extractions using this protocol. |
| Solution CD2 | Qiagen Solution CD2 | **Included in kit, may need to purchase additional** |  | Kit contains 60mL - sufficient for ? extractions using this protocol. |
| Solution CD3 | Qiagen Solution CD3 | **Included in kit, may need to purchase additional** |  | Kit contains 175mL - sufficient for ? extractions using this protocol. |
| Solution EA | Qiagen Solution EA | **Included in kit, may need to purchase additional** |  | Kit contains 175mL - sufficient for ? extractions using this protocol. |
| Solution C5 | Qiagen Solution C5 | **Included in kit, may need to purchase additional** |  | Kit contains 175mL - sufficient for ? extractions using this protocol. |
| Solution C6 | Qiagen Solution C6 | **Included in kit, may need to purchase additional** |  | Kit contains 66mL - sufficient for ? extractions using this protocol. |
| **Chemicals** |
| ELIMINase |  |  |  |  |
| Buffered EtOH |  |  |  |  |
| 70% EtOH | Molecular biology grade ethanol | 10 mL |  |
| 10% bleach | Hypochlorite bleach | Clorox | 400 mL| Remake every ~5 days as bleach decomposes quickly at 10% concentration. The majority is used in bottle/tube sterilization.|
| RO water | Ultrapure 18 MΩ RO water | Generic | 400 mL| Must run through reverse osmosis filter with an irradiated 0.2 micron filter to remove biological contaminants.  |

## STANDARD OPERATING PROCEDURE
### Preparation

**Glove Sterilization**
When sterilizing any equipment or filtering, sterile nitrile gloves must be used. Gloves directly from the box are not considered sterile. To sterilize, squirt 10% bleach solution from a squirt bottle onto new pair of gloves and rub hands together, then squirt with EtOH to get rid of bleach residue. Nitrile gloves should be worn at all times during the sterilization, subsampling, weight displacement, filtration, and extraction steps.

**Workspace Sterilization**
Wipe down countertops with 10% bleach and 70% EtOH. Lay down aluminum squares for sterilized equipment.

### Ethanol Subsampling Protocol
This protocol subsamples ethanol from net tow plankton samples for ethanol filter extractions.
1. Pre-label falcon tubes with the sample number and corresponding field label.
2. Sterilely remove 50 mL from all samples and add liquid to the corresponding falcon tube. Sterilize the surface and hands between samples; change pipette tips.
    + Avoid particulates when pipetting off EtOH. Remove the maximum volume possible (up to 50 mL) without particulates. Note the volume added if it was less than 50mL.
    + If unable to pipette off 50mL, more EtOH can be drained from the weight displacement step. 
4. Wrap all falcon tubes with parafilm and store them at room temperature.
5. Before returning to sample jars to their storage boxes, if EtOH subsampling was complete (50mL was removed and added to a falcon tube), write EtOH SUB ✓ on the jar. 


### Weight Displacement Protocol
This protocol measures the displacement volume (DV) of each plankton net tow sample to determine extraction yields. It is recommended to have an additional person to assist with holding equipment, stirring, and sterilizing equipment. 

### Sterilization for Weight Displacement
**Graduated Cylinder Sterilization**
1. Fill two graduated cylinders with 10% bleach and allow to sit for 10 minutes. 
2. Slowly pour bleach into the next set of cylinders and/or the bin for sterilization of other equipment, ensuring that the cylinder is twisted as blecah is poured so the upper section is rinsed.
3. Rinse 3x with RO directly in sink.
4. UV for 10 minutes upright.

**Sieve and Funnel Sterilization**
1. Prepare 10% bleach solution in a bin.
2. Soak the sieves and funnels in the bleach bin for 10 minutes. Turn equipment to ensure all sides are soaked with bleach.
3. Rinse 3x in RO directly in sink. 
4. UV for 10 minutes on both sides.

**Spatula Sterilization**
1. Soak spatulas in the 10% bleach bin for 10 minutes
2. Rinse 3x in RO directly in sink
3. Before use, flame sterilize the spatula to ensure no particulates or DNA are left behind.

Put all sterilized equipment on top of aluminium foil to maintain sterility.

**Note: This sterilization is required before you start the procedure and every three samples. It is recommended that you sterilize throughout to prevent a backlog! If you step away for several hours, items can be covered in aluminum foil to maintain sterility.**

### Displacement Protocol
1. Invert plankton sample 3x. Remove the lid and wash residual plankton into the sterilized sieve by squirting buffered EtOH. 
2. Pour the sample into the sieve, discarding excess flow through in a sink or waste bucket. Use buffered EtOH to wash excess sample from the sample container into the sieve.
3. Excess flow through can be collected in a 50 mL falcon tube for samples not subsampled in the previous step – store falcon tube as denoted above.
4. Place a sterile funnel on top of a sterile 1 L graduated cylinder. 
5. Flip the sieve over the funnel and then use buffered EtOH and a sterilized spatula to wash the sample from the sieve into the graduated cylinder. Next, wash the residual funnel contents into the graduated cylinder.
    + Ensure cylinder is not overflowing. Spatula can be used to unclog funnel to ensure sample is flowing through.
7. Wash off residual plankton from the sides of the graduated cylinder. 
    + If needed, add more buffered EtOH to fully submerge the plankton.
8. Read the bottom of the meniscus and record the final volume. 
9. Put the sieve and funnel on top of a new sterilized graduated cylinder.
10. Pour the graduated cylinder full of plankton and EtOH into the sieve and funnel.
    + **Do not rinse any plankton into the cylinder.**
11. Allow filtered liquid from the sample to drain into graduated cylinder. Gently tap the sieve or use the spatula to stir to help the draining. 
12. Read the bottom of the meniscus and record the final volume.
13. Subtract the drained volume (liquid only) from the total volume (plankton + liquid) to calculate the plankton DV. 
14. Use the spatula to put the sample back into the sample jar. Rinse residual plankton from the sieve into the jar with buffered EtOH. Top sample off with buffered EtOH.
15. Label the jar with the calculated DV.
16. Before returning to their storage boxes, if EtOH subsampling was complete (either via the stand-alone subsampling step or the sieve step), write EtOH SUB ✓ on the jar.
17. Repeat all steps for the rest of the samples using sterilized equipment for each sample. Sterilize throughout to avoid a backlog.

### Ethanol Subsample Filtering Protocol
Before moving onto QIAGEN DNeasy Blood & Tissue Kit extractions from a disc filter, all the EtOH subsampled needs to be filtered on a 0.2 µm filter and stored at -80°C.

**Filter Cup Preparation**

The filter cups purchased by OME came with 0.45 µm filters, so we manually replaced the filters with the desired 0.2 µm PVDF filters in batches of 50-100 prior to beginning the filtration protocol. This whole filter replacement procedure should take place in a BSC.

1. Put on a pair of sterilized gloves. Then sterilize the BSC by wiping with 10% bleach, followed by 70% EtOH. Prepare a workspace by laying down two large kimwipes.
2. Wipe down forceps with DNAaway then flame sterilize with EtOH. Place cooled forceps on kimwipe.
3. Carefully open the filter cup's bag and remove the filter cup. 
    + Do not damage the bag as you will be resealing the prepared filter here.
7. Working one at a time, twist and remove the top funnel component of the filter cup.
8. Using sterile forceps, remove the existing top filter and dispose of it. Do not remove the backing.
9. Place a new 0.2 µm PVDF filter inside of the cup using the same sterilized forceps.
10. Gently tap along the edges with the forceps to ensure the filter is snugly in place at the bottom of the cup.
11. Resecure the top funnel component of the filter cup by pushing and twisting to ensure a tight seal.
13. Return the filter cup to its original bag and seal securely with lab tape. 
    + Filter cups resealed with lab tape can be stored for no longer than 1 week.

**Filtering Protocol**
1. Wipe down the BSC with 10% bleach and 70% EtOH. Run UV light for 15 min.
2. Set up the filtering manifold with the waste collection carboy and pump. 
3. Pre-label 5 mL tubes with corresponding sample numbers and leave tubes in tube racks before filtering. 
4. Lay down a kimwipe and place 2-3 sterilized forceps on top. Ensure there is easy access to a lighter and ethanol as well as the necessary tubes. Forceps will have to be sterilized between each sample.
5. To begin, remove filter cups from their plastic bag and connect to the manifold via stopper and connector piece. Set up three at a time and turn on the pump.
    + Monitor the pump pressure to ensure it does not exceed a pressure of 10. 
    + If there is a cap, do not throw it away. Place upwards on the BSC for later use.
6. Label the filter cup with the sample number. Uncap and pour in the corresponding falcon tube contents before putting cap back on.
7. Open the valve to start filtering.
8. Allow the sample to filter until it’s dry and then turn off the valve.
9. Carefully remove the filter cup from the manifold and cap the bottom.
10. Twist open the filter cup and throw away the top component. Then use sterilized forceps to remove the filter and place it in the corresponding 5 mL tube.
11. Store tubes in a -80°C freezer.
12. Repeat the process for all samples.

### Ethanol Subsample Filter Extraction Protocol
If extracting subsampled EtOH using a disc filter, use the [NOAA-PMEL-OME-eDNA-DiscFilters-Extraction-Protocol-Centrifuge-BeBOP](https://github.com/HanWeinrich/NOAA-PMEL-OME_eDNA_DiscFilters_Extraction_Protocol_Centrifuge_BeBOP/blob/main/NOAA-PMEL-OME_eDNA_DiscFilters_Extraction_Protocol_Centrifuge.md).

Refer to the next sections for subsampling and extracting zooplankton samples (not ethanol samples). 

### Plankton Splitting Protocol
This protocol aliquots plankton net tow samples for the zooplankton extraction. It is recommended to have an additional person to assist with holding equipment, pouring sample, and sterilizing equipment. 

**Preparation** 
1. Prepare a bin with 10% bleach. 
2. Sterilize 2 plankton splitters by soaking in 10% bleach for 10 minutes, rinsing with RO 3x, and UV for 10 minutes. 
    + Splitter will have to be sterilized between samples. Sterilize throughout to ensure there is always a clean splitter and avoid a backlog.
2. Sterilize 2 funnels by soaking in 10% bleach for 10 minutes, rinsing with RO 3x, and UV for 10 minutes. 

**Splitting Protocol**
1. Remove as much liquid preservative as possible before splitting using a serological pipette. 
    + Ethanol can be saved in a sterile container and return if needed.
2. Add the contents of the jar to a sterilized plankton splitter. 
3. Split into halves until you get to 5-10 mL zooplankton tissue as the final subsample. 
    + Use the DV if available to estimate the number of splits and final DV volume. Record the number of halvings. 
    + You do not need to clean the splitter between halvings.
4. Return 50% of zooplankton splits to the bottle using a funnel. This is very messy as the trough does not have a spout for pouring.
5. Using a funnel, transfer final aliquot from splits to 50 mL falcon tube.
**Recommended (not required):** Demarcate on the trough the 50 mL line to avoid overflow. 
    + If there is too much liquid, use a 1000µL pipette to carefully remove excess preservative prior to pouring.
8. In a falcon tube, record the estimated volume of zooplankton tissue after you allow the sample to settle for 5 minutes. Add buffered EtOH, if needed.
9. Store subsample at room temperature until zooplankton extraction steps.
    + Ensure that stored samples have sufficient ethanol preservative.
10. Sterilize the entire bench and all equipment between samples to avoid contamination.
11. Repeat steps for all samples.

### Zooplankton Extraction Method
This protocol describes a zooplankton extraction using the Qiagen PowerSoil Pro Kit. For break points, samples can be stored at -20°C for < 1 week, or -80°C for longer storage. 

1. Pre-heat incubator to 65°C. 
2.  Cool samples at -20˚C prior to blending to avoid overheating of samples.
3. Place sample in cleaned blender and wet grind at 25,000 RPM for 3 min.
4. Transfer back to original 50 mL container.
5. Re-freeze tube at -20°C.
6. Sterilize blender by running bleach and then RO for 20 seconds. 
7. Repeat steps 2-5 for all samples.
8. Centrifuge 50 mL sample at 3,200 g for 30 min at 4˚C to pellet tissue. 
9. Avoiding tissue pellet, remove preservative with 50mL serological pipette and bulb. Remove additional last few mLs with 1000 µL pipette. Discard preservative into waste container for appropriate disposal.
10. Label 1.5 mL bead tubes tubes from the PowerSoil Kit with sample numbers.
11. Weigh and record each tube. 
12. Remove the lid from voucher and set aside and cover with a  kimwipe. 
13. Place a kimwipe on open 50mL vouchers in the 65°C incubator to evaporate preservative. **Note:** Be careful to avoid contamination with open lids. 
14. Check on samples every 2-3 hours and remove from incubator when dry.
15. Sterilize either forcepts or lab spatula by wiping with ELIMINase, RO, and 100% EtOH. Set aside on a clean kimwipe. 
16. Subsample 500 µL for DNA extraction into the pre-weighed 1.5 mL bead tubes used in Power Soil extraction and store the remaining sample at -80°C for long term storage. 
17. Weigh the tube after evaporation.
    + This will provide an additional mechanism for estimating zooplankton mass. 
19. Make a negative extraction control with a blank bead tube.
20. Continue to the next step or store for break points at -20˚C for short term (< 1 week) or -80˚C for longer.

Follow Qiagen PowerSoil Pro with modifications. One negative control should be made per extraction.

1. Preheat incubator to 56°C.
2. Add 800 µL Lysis buffer CD1 bead tube. Vortex for 10 seconds.
3. Load onto fastprep and run 6m/s for 60 seconds
4. Add 83 µL Qiagen Proteinase K and vortex. 
5. Incubate at 56°C for 1 hour. 
6. Spin down 15,000 X g for 60 seconds
7. Pipette supernatant off to add to the microcentrifuge tube 
8. Heat Solution C6 at 56˚C for final elution
9. Dispense 200 µl of Solution CD2 and vortex at max speed for 5 seconds.
10. Spin down 15,000 X g for 60 seconds.
11. Avoiding the pellet, transfer up to 700 µl of supernatant to a clean 2 ml Microcentrifuge Tube.
12. Add 600 µl of Solution CD3 and vortex for 5 seconds.
13. Load 650 µl of lysate to an MB Spin Column. Centrifuge at 15,000 x g for 1 min.
14. Discard the flow-through and repeat step 8 to ensure that all of the lysate has passed through the MB Spin Column.
15. Carefully place the MB Spin Column into a clean 2 ml Collection Tube. Avoid splashing any flow-through onto the MB Spin Column.
16. Add 500 µl of Solution EA to the MB Spin Column. Centrifuge at 15,000 x g for 1 min.
17. Discard the flow-through and place the MB Spin Column back into the same 2 ml Collection Tube.
18. Add 500 µl of Solution C5 to the MB Spin Column. Centrifuge at 15,000 x g for 1 min.
19. Discard the flow-through and place the MB Spin Column into a new 2 ml Collection Tube.
20. Centrifuge at 16,000 x g for 2 min. Carefully place the MB Spin Column into a new 1.5 ml Elution Tube.
21. Add 50 µl of pre-heated Solution C6 to the center of the white filter membrane.
22. Centrifuge at 15,000 x g for 1 min. Discard the MB Spin Column.
23. Repeat 50 µL elution and spin down.

### Quality Control
A negative control (field blank or extraction blank) is included in every 24 set of extractions (i.e., 23 samples + NC). Samples and controls are quantified to verify DNA concentration using the [NOAA-PMEL-OME-Qubit-Quantification-Protocol-BeBOP](https://github.com/HanWeinrich/NOAA-PMEL-OME-Qubit-Quantification-Protocol-BeBOP/blob/main/NOAA-PMEL-OME_Qubit_Quantification_Protocol.md). Lastly, samples are PCR amplified alongside no template and positive controls.

### Basic Troubleshooting Guide

## References

Buchner et al. 2021
