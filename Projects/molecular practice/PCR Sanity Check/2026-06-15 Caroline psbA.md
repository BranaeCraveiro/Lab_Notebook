Caroline did ITS2 & psbA on my samples so we could compare- I ran the gel for her

top = ITS2 (same samples as [2026-06-12 Testing Caroline's ITS2 Primers](2026-06-12%20Testing%20Caroline's%20ITS2%20Primers.md))
bottom = psbA using samples I was successful at amplifying 
## 6/15/2025 Gel

![2026_06_15_Gel](gel%20images/2026_06_15_Gel.png)
*Notes: Caroline think I should rerun the psbA gel in a 1% gel and increase DNA load in each well to 2 uL instead of 1 uL* 

## *6/16/2026 Gel Image* 
*![2026_06_16_Gel](gel%20images/2026_06_16_Gel.png)*
*Notes: I think this looks better and will try this again for future psbA gels*
## my previous psbA results for comparison
![2026_06_16_psbA_Comparison](gel%20images/2026_06_16_psbA_Comparison.png)
# From Caroline's Lab Notebook 
## ITS2
Copied from: https://github.com/cdesouza02/Lab-Notebook/blob/main/Coral-Lab-Notebook/PAN_BDT/06.15.2026%20ITS2.md 

Samples

1. 072024_T2_612_CNAT
2. 102023_T1_90_CNAT
3. 102023_T3_355_CNAT
4. Negative
#### I. PCR

- **Repeat 3x for all samples that are to be included in the metabarcode library**
- _always include water (negative control - indication of no contamination) and very dilute positive controls (1-5ng of DNA) in every experiment_
- **Mix the following agents via vortex:** Buffer, MgCl2, primers
- **DO NOT vortex:** BSA or Hot Start Polymerase
    - Polymerase should _never_ be left at room temperature - **stays in freezer or in freezer box**
- use aliquoted reagents (limits contamination)
- **all PCR prep is done in the biosafety cabinet in the lab***

copy & paste table off of mm_calculations, note which primer you are using each day (0N,1N...)

|Reagent|Amount per 1 rxn (uL)|MasterMix Amount (uL) + 5%|Triplicate (uL) + 5%|
|---|---|---|---|
|Buffer|5|15.75|47.25|
|dNTP (10mM)|0.5|1.575|4.725|
|F Primer (10uM)|1|3.15|9.45|
|R Primer (10uM)|1|3.15|9.45|
|DNA|1|3.15|9.45|
|Polymerase|0.25|0.7875|2.3625|
|Water|16|50.4|151.2|
|Albumin|0.25|0.7875|2.3625|
|Total|25|78.75|236.25|

1. Create master mix for each sample
    1. after adding Buffer, dNTP, and Primers vortex master mix
    2. Pipette up and down to mix after adding polymerase and albumin, DO NOT vortex
2. Pipette 24uL of master mix into each replicate tube (3 replicates per sample)
3. Pipette 1uL of DNA into each replicate tube
    1. use new pipette tip for each replicate
4. briefly centrifuge pcr tubes before thermocycler
5. run thermocycler program:
    1. 98 for 30 sec
    2. **98 for 10 sec**
    3. **69 for 30 sec**
    4. **72 for 20 sec** _repeat 2-4 for 28 cycles (# of cycles varies depending on input)_
    5. 72 for 2 min
    6. 8 for Forever
## psbA
Copied from: https://github.com/cdesouza02/Lab-Notebook/blob/main/Coral-Lab-Notebook/PAN_BDT/6.15.2026%20psba.md

Samples:
1. 072024_PAN_BDT_T2_666_ORBI
2. 1:10 072024_PAN_BDT_T2_662_ORBI
3. 092022_PAN_BDT_T2_48_CNAT
4. 092022_PAN_BDT_T3_38_CNAT

| Reagent         | Amount per 1 rxn (uL) | MasterMix Amount (uL) + 10% | Triplicate (uL) + 10% |
| --------------- | --------------------- | --------------------------- | --------------------- |
| Buffer          | 2.5                   | 11                          | 33                    |
| dNTP (10mM)     | 0.5                   | 2.2                         | 6.6                   |
| F Primer (10uM) | 1                     | 4.4                         | 13.2                  |
| R Primer (10uM) | 1                     | 4.4                         | 13.2                  |
| DNA             | 2                     | 8.8                         | 26.4                  |
| Polymerase      | 0.125                 | 0.55                        | 1.65                  |
| Water           | 17.75                 | 78.1                        | 234.3                 |
| Albumin         | 0.125                 | 0.55                        | 1.65                  |
| Total           | 25                    | 110                         | 330                   |

Samples 1-3 use 2 ul DNA 
Sample 4 use 4 ul DNA

1. Add Buffer, dNTP, and Primers vortex to Eppendorf tube. Vortex Briefly  
	*(DO NOT vortex polymerase or albumin)*
2. Add water, pipette up and down to mix.
3. Add polymerase and albumin, pipette mixture up and down to mix
	*albumin is viscous so pipet slowly*
4. Pipette 24µL of master mix into each replicate tube
	*always mix master mix by pipetting up and down before filling each tube*
5. Pipette 1µL of DNA into each tube
6. briefly centrifuge pcr tubes before thermal cycler
7. run thermocycler program: *35 cycles takes ~ 2 hours 21 minutes* 
    1. 95°C for 30 seconds
    2. 95°C for 30 seconds
    3. 45-68°C for 1 minute *(53.6°C optimal for clade D/B primers)*
    4. 68°C for 1.5 minute *repeat 2-4 for 35 cycles*
    5. 68°C for 5 minutes
    6. 8°C for Forever