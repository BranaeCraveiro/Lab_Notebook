Bead Cleanup of samples 5 & & from [2026-10-01 Clade C MCAV](2026-10-01%20Clade%20C%20MCAV.md) and 2-12 from [2026-10-09 Clade C SSID](2026-10-09%20Clade%20C%20SSID.md)

Teaching TP how to make gel

Notes: Eluting to 20 uL 

| PCR Tube_num | Tubelabel_species          | Health_Status | Raw_ng_ul |
| ------------ | -------------------------- | ------------- | --------- |
| 2S           | 072024_PAN_BDT_T2_611_SSID | Healthy       | 11.6      |
| 3S           | 92022_PAN_BDT_T1_51_SSID   | Healthy       | 2.62      |
| 4S           | 92022_PAN_BDT_T1_41_SSID   | Healthy       | 5.16      |
| 5S           | 92022_PAN_BDT_T1_48_SSID   | Healthy       | 7.16      |
| 6S           | 92022_PAN_BDT_T3_27_SSID   | Healthy       | 36.2      |
| 7S           | 102023_PAN_BDT_T1_148_SSID | CLP           | 32.6      |
| 8S           | 102023_PAN_BDT_T1_109_SSID | CLP           | 12.6      |
| 9S           | 102023_PAN_BDT_T1_132_SSID | CLP           | 63.4      |
| 10S          | 102023_PAN_BDT_T2_219_SSID | CLB           | 61.6      |
| 11S          | 102023_PAN_BDT_T2_188_SSID | CLB           | 30.6      |
| 12S          | 102023_PAN_BDT_T3_288_SSID | CLB           | 82        |
| 5M           | 92022_PAN_BDT_T3_15_MCAV   | Healthy       | 7.7       |
| 7M           | 102023_PAN_BDT_T1_151_MCAV | CLP           | 61.8      |

S = [2026-10-06 Universal SSID](2026-10-06%20Universal%20SSID.md)
M = [2026-10-01 Clade C MCAV](2026-10-01%20Clade%20C%20MCAV.md)

# 10/30/2026 Gel image 
![](2026%20Gel%20Images/2026_10_30_Gel.png)

Note: accidentally started loading wrong samples
TP loaded cleaned samples & bottom ladders 

# Sequencing Prep 

| Tube_Label_Species         | Nanodrop_Conc | Sample_DNA_uL | Sample_water_uL | Forward_Barcode | Reverse_Barcode |
| -------------------------- | ------------- | ------------- | --------------- | --------------- | --------------- |
| 072024_PAN_BDT_T2_611_SSID | 29.7          | 0.673400673   | 11.82659933     | AT03901035      | AT03901048      |
| 92022_PAN_BDT_T1_51_SSID   | 27.8          | 0.71942446    | 11.78057554     | AT03901036      | AT03901049      |
| 92022_PAN_BDT_T1_41_SSID   | 27.6          | 0.724637681   | 11.77536232     | AT03901037      | AT03901050      |
| 92022_PAN_BDT_T1_48_SSID   | 38.8          | 0.515463918   | 11.98453608     | AT03901038      | AT03900399      |
| 92022_PAN_BDT_T3_27_SSID   | 24.2          | 0.826446281   | 11.67355372     | AT03901039      | AT03900400      |
| 102023_PAN_BDT_T1_148_SSID | 23.3          | 0.858369099   | 11.6416309      | AT03901040      | AT03900401      |
| 102023_PAN_BDT_T1_109_SSID | 24.5          | 0.816326531   | 11.68367347     | AT03901041      | AT03900402      |
| 102023_PAN_BDT_T1_132_SSID | 11.6          | 1.724137931   | 10.77586207     | AT03901042      | AT03900403      |
| 102023_PAN_BDT_T2_219_SSID | 12.6          | 1.587301587   | 10.91269841     | AT03901043      | AT03900404      |
| 102023_PAN_BDT_T2_188_SSID | 35.6          | 0.561797753   | 11.93820225     | AT03901044      | AT03900405      |
| 102023_PAN_BDT_T3_288_SSID | 29.1          | 0.687285223   | 11.81271478     | AT03901045      | AT03900406      |
| 92022_PAN_BDT_T3_15_MCAV   | 5.5           | 3.636363636   | 8.863636364     | AT03901046      | AT03900407      |
| 102023_PAN_BDT_T1_151_MCAV | 4.3           | 4.651162791   | 7.848837209     | AT03901047      | AT03900408      |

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

| Ethanol           |                               |                            |                       |                 |
|-------------------|-------------------------------|----------------------------|-----------------------|-----------------|
| Number of Samples | 80% EtOH for each sample (uL) | Total 80% EtoH needed (mL) | Volume 100% EtOH (mL) | Volume H2O (mL) |
| 10                | 540                           | 5.40                       | 4.32                  | 1.08            |

2. Determine whether or not a plate transfer is necessary. If the PCR reaction volume multiplied by 2.8 exceeds the volume of the PCR plate, a transfer to larger tubes is required.
3. Gently shake the Clean NGS Mag PCR Clean-up aliquot to resuspend any Magnetic particles that may have settled.
    1. Add CleanNGS Mag PCR Clean-up volume table below:

| Bead Concentration | PCR volume (uL) | Added beads volume (uL) | Total # Samples | Total Bead Volume (uL) |
|--------------------|-----------------|-------------------------|-----------------|------------------------|
| 0.6                | 23              | 13.8                    | 10              | 138                    |
samples 3,6,& 9 had 20 uL starting: 

| Bead Concentration | PCR volume (uL) | Added beads volume (uL) | Total # Samples | Total Bead Volume (uL) |
|--------------------|-----------------|-------------------------|-----------------|------------------------|
| 0.6                | 20              | 12                      | 10              | 120                    |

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
