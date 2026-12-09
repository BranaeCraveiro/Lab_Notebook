Note: cleaned gel results are not lining up and cannot 100% figure out what went wrong so will be redoing 

| x   | Colony | Tubelabel_species           | Health_Status | Raw_ng_ul |
| --- | ------ | --------------------------- | ------------- | --------- |
| 1   | 1_26   | 072024_PAN_BDT_T1_588_CNAT  | Healthy       | 21        |
| 2   | 2_34   | 072024_PAN_BDT_T2_1036_CNAT | CLP           | 45.8      |
| 3   | 2_39   | 072024_PAN_BDT_T2_612_CNAT  | CLP           | 28.8      |
| 4   | 2_50   | 072024_PAN_BDT_T2_650_CNAT  | Healthy       | 26.6      |
| 5   | 3_68   | 072024_PAN_BDT_T3_741_CNAT  | Healthy       | 19.1      |
| 6   | 3_75   | 072024_PAN_BDT_T3_725_CNAT  | Healthy       | 13.7      |
| 7   | 2_39   | 92022_PAN_BDT_T2_51_CNAT    | Healthy       | 3.84      |
| 8   | 2_50   | 92022_PAN_BDT_T2_42_CNAT    | Healthy       | 26.6      |
| 9   | 3_68   | 92022_PAN_BDT_T3_38_CNAT    | Healthy       | 7.78      |
| 10  | 3_75   | 92022_PAN_BDT_T3_42_CNAT    | Healthy       | 5.44      |
| 11  | 1_23   | 102023_PAN_BDT_T1_94_CNAT   | CLB           | 14.1      |
| 12  | 1_26   | 102023_PAN_BDT_T1_90_CNAT   | CLP           | 29        |
| 13  | 2_34   | 102023_PAN_BDT_T2_198_CNAT  | CLB           | 13.7      |
| 14  | 2_39   | 102023_PAN_BDT_T2_183_CNAT  | CLB           | 40.2      |
| 15  | 2_50   | 102023_PAN_BDT_T2_223_CNAT  | CLB           | 32.6      |
| 16  | 3_68   | 102023_PAN_BDT_T3_338_CNAT  | CLP           | 62.4      |
| 17  | 3_75   | 102023_PAN_BDT_T3_335_CNAT  | CLP           | 71.8      |
| 18  | 2_33   | 072024_PAN_BDT_T2_1053_CNAT | Healthy       | 40.6      |
| 19  | 2_44   | 072024_PAN_BDT_T2_656_CNAT  | CLP           | 58        |
| 20  | 2_44   | 072024_PAN_BDT_T2_658_CNAT  | Healthy       | 29.8      |
| 21  | 2_57   | 072024_PAN_BDT_T2_1059_CNAT | CLP           | 19.1      |
| 22  | 2_57   | 072024_PAN_BDT_T2_1064_CNAT | Healthy       | 15.9      |
| 23  | 3_60   | 072024_PAN_BDT_T3_693_CNAT  | Healthy       | 46.4      |
| 24  | 3_60   | 072024_PAN_BDT_T3_696_CNAT  | CLP           | 15.3      |
| 25  | 3_61   | 072024_PAN_BDT_T3_692_CNAT  | Healthy       | 51.6      |
| 26  | 3_74   | 072024_PAN_BDT_T3_723_CNAT  | Healthy       | 4.64      |
| 27  | 3_74   | 072024_PAN_BDT_T3_724_CNAT  | CLP           | 1.81      |
| 28  | 3_76   | 072024_PAN_BDT_T3_726_CNAT  | Healthy       | 2.26      |
| 29  | 3_80   | 072024_PAN_BDT_T3_733_CNAT  | Healthy       | 26.2      |
| 30  | 4_19   | 072024_PAN_BDT_T4_768_CNAT  | Healthy       | 77.4      |
| 31  | 2_43   | 072024_PAN_BDT_T2_662_ORBI  | Healthy       | 75.4      |
| 32  | -      | Negative                    |               |           |

# 11/10/2026 gel image 

![](2026%20Gel%20Images/2026_11_10_Gel_C.png)
# Protocol

## PCR Preparation 
- thaw reagents & samples 
- UV & label PCR tubes (1 tube per sample)
- check that molecular water is aliquoted 
- include negative control (water) in calculations  
## Create master mix for each sample
copy and paste calculation table here: 

| Reagent         | Amount per 1 rxn (uL) | MasterMix Amount (uL) + 10% |
| --------------- | --------------------- | --------------------------- |
| Buffer          | 2.5                   | 88                          |
| dNTP (10mM)     | 0.5                   | 17.6                        |
| F Primer (10uM) | 1                     | 35.2                        |
| R Primer (10uM) | 1                     | 35.2                        |
| DNA             | 1                     | 35.2                        |
| Polymerase      | 0.125                 | 4.4                         |
| Water           | 18.75                 | 660                         |
| Albumin         | 0.125                 | 4.4                         |
| Total           | 25                    | 880                         |

1. Add Buffer, dNTP, and Primers vortex to Eppendorf tube. Vortex Briefly  
	*(DO NOT vortex polymerase or albumin)*
2. Add water, pipette up and down to mix.
3. Add polymerase and albumin, pipette mixture up and down to mix
	*polymerase and albumin are viscous and bubbly easily so pipet slowly*
4. Pipette 24µL of master mix into each replicate tube
	*always mix master mix by pipetting up and down before filling each tube as polymerase sinks quickly*
5. Pipette 1µL of DNA into each tube, dial p20 up to 15 µL and pipette up and down to mix
6. briefly centrifuge pcr tubes before thermal cycler 
7. run thermocycler program: *35 cycles takes ~ 2 hours 20 minutes* 
    1. 95°C for 30 seconds
    2. 95°C for 30 seconds
    3. 45-68°C for 1 minute
    4. 63°C for 1.5 minute _repeat 2-4 for 35 cycles
    5. 68°C for 5 minutes
    6. 8°C for Forever






