*Note: retry of [2026-07-13 Bead Cleanup 1](2026-07-13%20Bead%20Cleanup%201.md) but with 0.5 x bead conc.
trying diluting my samples with molecular water to 50 uL since previous cleanups on these samples didn't work for some reason

| PCR_Tube_number | MonthYear | colony | Tubelabel_species           | Health_Status | Extracted | Raw_ng_ul | Extraction_physical_location | Extraction_notes | Condition |
| --------------- | --------- | ------ | --------------------------- | ------------- | --------- | --------- | ---------------------------- | ---------------- | --------- |
| 1               | 102023    | 3_71   | 102023_PAN_BDT_T3_310_CNAT  | Healthy       | 6_25_2025 | 35.8      | UML_PENGUIN_B1               |                  | Healthy   |
| 2               | 092022    | 1_14   | 92022_PAN_BDT_T1_46_ORBI    | Healthy       | 4_06_2026 | 9.84      | UML_PENGUIN_B2               |                  | Healthy   |
| 3               | 072024    | 1_17   | 072024_PAN_BDT_T1_1020_MCAV | Healthy       | 4_17_2026 | 19.1      | UML_PENGUIN_B2               |                  | Healthy   |
| 4               | 072024    | 1_11   | 072024_PAN_BDT_T1_1026_MCAV | Healthy       | 4_17_2026 | 25.8      | UML_PENGUIN_B2               |                  | CLP       |
## Temperature Gradient 
A: 66°C -- Sample 1
B: 65.7°C
C: 65.1°C
D: 64.1°C
E: 63°C -- Sample 1, 2, Negative
F: 62.2°C
G: 61.5°C -- Sample 3, 4
H: 61°C

# 7/13/2026 Gel Image
![](2026%20Gel%20Images/2026_07_13_Gel_2.png)

Note: talked to Sarah and she said that the tiny bit of primer dimer doesn't matter as long as the majority of it washes away; should stick to 0.6x concentration for the future but can send these out for sequencing 

## Nanodrop Results
| PCR_Tube_number | colony | Tubelabel_species           | Concentration |
| --------------- | ------ | --------------------------- | ------------- |
| 1A              | 3_71   | 102023_PAN_BDT_T3_310_CNAT  | 18.5          |
| 1E              | 3_71   | 102023_PAN_BDT_T3_310_CNAT  | 23.7          |
| 2E              | 1_14   | 92022_PAN_BDT_T1_46_ORBI    | 7.2           |
| 3G              | 1_17   | 072024_PAN_BDT_T1_1020_MCAV | 1.6           |
| 4G              | 1_11   | 072024_PAN_BDT_T1_1026_MCAV | 1.8           |
note: samples 3 & 4 are too low in concentration to send for sequencing- will redo PCR and bead cleanup to send those out
## Sequencing info 
calculation done here: https://docs.google.com/spreadsheets/d/1O_NJCFvnBztKm_G88Sx-gEKD7CwR44iEaRjyxS_N32E/edit?gid=92320545#gid=92320545
### Sample 1A: 
| Solution | Amount      |
|----------|-------------|
| sample   | 1.081081081 |
| primer   | 2.5         |
| water    | 11.41891892 |

Forward Barcode: AT03901519
Reverse Barcode: AT03901520
### Sample 1E: 
| Solution | Amount       |
|----------|--------------|
| sample   | 0.8438818565 |
| primer   | 2.5          |
| water    | 11.65611814  |

Forward Barcode: AT03901521
Reverse Barcode: AT03901522

### Sample 2E: 
| Solution | Amount      |
|----------|-------------|
| sample   | 2.777777778 |
| primer   | 2.5         |
| water    | 9.722222222 |

Forward Barcode: AT03901523
Reverse Barcode: AT03901524

NOTE: the courier pick up changed from today to tmrw (7/15); the samples sat in the box for about 3 hours and then I put them in the fridge

# Protocol 
## III. Purification with ampure beads
https://www.beckman.com/reagents/genomic/cleanup-and-size-selection/pcr/bead-ratio
### Purification Preparation
- UV 1x # of samples in strip tubes 
- label and cross-link strip tubes start with the manufacturer protocol using 1.8X-1.0X DNA to bead ratio and 10uL-25uL PCR product 
- ratio of beads will change the band size you select for 
	*may need to re-clean samples if gel images show that multiple bands were not removed*
	- *1.0x will get rid of <200 bp dimers, 1.8X will get rid of dimer <100 bp* 
	- *for psbA usually use 0.6x but always double check sample gel image to pick ratio
- all calculations can be done here: [https://docs.google.com/spreadsheets/d/1O_NJCFvnBztKm_G88Sx-gEKD7CwR44iEaRjyxS_N32E/edit?gid=1947158502#gid=1947158502](https://docs.google.com/spreadsheets/d/1O_NJCFvnBztKm_G88Sx-gEKD7CwR44iEaRjyxS_N32E/edit?gid=1947158502#gid=1947158502) 
### Purification 
1. make fresh 80% ethanol in a 50mL tube (label and parafilm when not in use)
    - paste filled out table here

| Number of Samples | 80% EtOH for each sample (uL) | Total 80% EtoH needed (uL) | Volume 100% EtOH (uL) | Volume H2O (uL) |
|-------------------|-------------------------------|----------------------------|-----------------------|-----------------|
| 5                 | 360                           | 1800                       | 1440                  | 360             |
|                   |                               | in mL                      |                       |                 |
|                   |                               | 1.8                        | 1.44                  | 0.36            |
Note: did 3 washes and made 5 mL of 80% ETOH (4 mL 100% ETOH & 1 mL molecular water)

2. Determine whether or not a plate transfer is necessary. If the PCR reaction volume multiplied by 2.8 exceeds the volume of the PCR plate, a transfer to larger tubes is required.
3. Gently shake the Clean NGS Mag PCR Clean-up aliquot to resuspend any Magnetic particles that may have settled.
    1. Add CleanNGS Mag PCR Clean-up volume table below:

| Bead Concentration | PCR volume (uL) | Added beads volume (uL) | Total # Samples | Total Bead Volume (uL) |
|--------------------|-----------------|-------------------------|-----------------|------------------------|
| 0.5                | 50              | 25                      | 5               | 125                    |

  
**Note:** The volume of CleanNGS Mag PCR Clean-up for a given reaction can be determined from the following equation:  
_(Volume of Mag Beads per reaction) = (Bead Concentration) x (PCR Reaction Volume)

3. Mix reagent and PCR reaction thoroughly by pipette mixing 5 times.
4. Incubate the mixed samples for 5 minutes at room temperature for maximum recovery. 
	*This step allows the binding of PCR products 125bp (based on concentration) and greater to the Magnetic beads. After mixing, the color of the mixture should appear homogenous.*
5. Place the reaction plate onto a 96 well Magnet Plate for 3 minutes or wait until the solution is clear.
	*Wait until the solution is clear before proceeding to the next washing step. Otherwise there may be beads loss.*
6. Aspirate the cleared solution from the reaction plate and discard
	*This step must be performed while the reaction plate is placed on the 96 magnetic plate. Avoid disturbing the settled magnetic beads. If beads are drawn into tips, leave behind a few microliters of solution.*
	*Since the target DNA is on the bead, pipette tips can be reused between samples as long as beads are not disturbed - ALWAYS check tips for beads before going to the next sample* 
7. Dispense **180 uL of 80% ethanol** to each well of the reaction plate and incubate for **1 min** at room temperature. 
8. Aspirate out the ethanol and discard. Repeat for a total of two washes. 
	*It is important to perform these steps with the reaction plate on a 96 well Magnetic Plate. Do not disturb the settled Magnetic beads (again can reuse tips as long as beads are not disturbed.*
    1. Remove all of the ethanol from the bottom of the well to avoid ethanol carryover. 
	    *Bump pipette tip up to 200 uL, may need to use p20 multichannel*
    2. **NOTE:** *A 1 minute air dry at room temperature is recommended for the evaporation of the remaining traces of ethanol when using ~20 uL of beads.* **Do not overdry the beads** *(the layer of settled beads appears dull or cracked) as this will significantly decrease elution efficiency.
9. Take off the plate from the Magnetic plate, add same volume or less than starting sample uL of elution buffer (Reagent grade water, TRIS-HCl pH 8.0, or TE buffer) to each well of the reaction plate and pipette mix 5 times.
    *mix until homogeneous and there are no beads on tube wall*
10. Incubate at room temperature for 10 minutes.
	*if beads over dried incubate for longer*
11. Place the plate on a magnetic separation device to magnetize the CleanNGS particles. 
12. Incubate at room temperature until the CleanNGS particles are completely cleared from solution.
13. Transfer the cleared supernatant containing purified DNA and/or RNA to a new (RNase-free) 96-well microplate and seal with non-permeable sealing film.
14. Store the plate at 2-8°C if storage is only for a few days. For long-term storage, samples should be kept at -20°C.
### Gel Electrophoresis
1. Refer to step II 
2. Run a gel to confirm bead size selection worked
### Sequencing Prep
1. Assess need for Gel Extraction
    1. If need gel extraction refer to [Qiagen Gel Extraction](Qiagen%20Gel%20Extraction)
    2. If no need, skip to step 2
2. Nanodrop each indexed sample
3. Calculate amount of sample needed to send out for sequencing
	*For Sanger-EZ, create a sample with 10 uL DNA + 5 uL Primer (5 uM)*
	*this is what will go into the easy sanger tubes that will be sent for sequencing*
	calculations can be done here: https://docs.google.com/spreadsheets/d/1O_NJCFvnBztKm_G88Sx-gEKD7CwR44iEaRjyxS_N32E/edit?gid=92320545#gid=92320545
4. Fill out necessary sequencing paperwork 
	*For Sanger-EZ, login into Genewiz account and request courier pickup for the Olsen hall drop box, then place samples into drop box at the end of the hall on the 6th floor
