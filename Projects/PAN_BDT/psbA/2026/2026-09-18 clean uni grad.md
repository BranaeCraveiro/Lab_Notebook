cleaning samples from [2026-09-01 CNAT temp gradient](2026-09-01%20CNAT%20temp%20gradient.md) & [2026-09-03 temp gradient](2026-09-03%20temp%20gradient.md) 

| PCR_Num | Colony | Tubelabel_species          | Health_Status | Raw_ng_ul | Band_Num |
| ------- | ------ | -------------------------- | ------------- | --------- | -------- |
| 1       | 1_23   | 072024_PAN_BDT_T1_582_CNAT | Healthy       | 33.6      | 1        |
| 2       | 1_16   | 072024_PAN_BDT_T1_592_CNAT | CLP           | 19.3      | 1        |
| 3       | 1_11   | 92022_PAN_BDT_T1_52_MCAV   | Healthy       | 18.8      | 1        |
| 4       | 1_17   | 92022_PAN_BDT_T1_40_MCAV   | Healthy       | 7.34      | 1        |
| 5       | 1_4    | 072024_PAN_BDT_T1_562_ORBI | Healthy       | 96        | 2        |
| 6       | 2_43   | 072024_PAN_BDT_T2_662_ORBI | Healthy       | 75.4      | 1        |
| 7       | 3_87   | 072024_PAN_BDT_T3_671_PSTR | Healthy       | 75.2      | 2        |
| 8       | 4_48   | 072024_PAN_BDT_T4_775_PSTR | CLB           | 80.8      | 1        |
| 9       | 1_18   | 072024_PAN_BDT_T1_568_SSID | Healthy       | 73.8      | 2        |
| 10      | 1_10   | 92022_PAN_BDT_T1_51_SSID   | Healthy       | 2.62      | 1        |
# 9/18/2026 Gel 
![](2026%20Gel%20Images/2026_09_18_Gel.png)

# Sequencing Prep 9/21/2026

| PCR Num | Tubelabel_species          | Nanodrop | sample_uL   | water_uL    | Forward Barcode | Reverse Barcode |
| ------- | -------------------------- | -------- | ----------- | ----------- | --------------- | --------------- |
| 1       | 072024_PAN_BDT_T1_582_CNAT | 12.3     | 1.62601626  | 10.87398374 | AT03901015      | AT03901025      |
| 2       | 072024_PAN_BDT_T1_592_CNAT | 26.8     | 0.746268657 | 11.75373134 | AT03901016      | AT03901026      |
| 3       | 92022_PAN_BDT_T1_52_MCAV   | 21.2     | 0.943396226 | 11.55660377 | AT03901017      | AT03901027      |
| 4       | 92022_PAN_BDT_T1_40_MCAV   | 23.8     | 0.840336134 | 11.65966387 | AT03901018      | AT03901028      |
| 5       | 072024_PAN_BDT_T1_562_ORBI | 8.9      | 2.247191011 | 10.25280899 | AT03901019      | AT03901029      |
| 6       | 072024_PAN_BDT_T2_662_ORBI | 30.5     | 0.655737705 | 11.8442623  | AT03901020      | AT03901030      |
| 7       | 072024_PAN_BDT_T3_671_PSTR | 17       | 1.176470588 | 11.32352941 | AT03901021      | AT03901031      |
| 8       | 072024_PAN_BDT_T4_775_PSTR | 27.4     | 0.729927007 | 11.77007299 | AT03901022      | AT03901032      |
| 9       | 072024_PAN_BDT_T1_568_SSID | 18.6     | 1.075268817 | 11.42473118 | AT03901023      | AT03901033      |
| 10      | 92022_PAN_BDT_T1_51_SSID   | 33.2     | 0.602409639 | 11.89759036 | AT03901024      | AT03901034      |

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
