redo of [2026-11-03 Universal PCR](2026-11-03%20Universal%20PCR.md) 

| PCR_Tube | Colony | Tubelabel_species           | Health_Status | Raw_ng_ul |
| -------- | ------ | --------------------------- | ------------- | --------- |
| 1        | 1_23   | 92022_PAN_BDT_T1_2_CNAT     | Healthy       | 16.7      |
| 2        | 2_34   | 92022_PAN_BDT_T2_55_CNAT    | Healthy       | 9.56      |
| 3        | 1_26   | 072024_PAN_BDT_T1_588_CNAT  | Healthy       | 21        |
| 4        | 2_34   | 072024_PAN_BDT_T2_1036_CNAT | CLP           | 45.8      |
| 5        | 1_26   | 072024_PAN_BDT_T1_590_CNAT  | CLP           | 58.8      |
| 6        | 2_39   | 072024_PAN_BDT_T2_612_CNAT  | CLP           | 28.8      |
| 7        | 2_50   | 072024_PAN_BDT_T2_650_CNAT  | Healthy       | 26.6      |
| 8        | 3_68   | 072024_PAN_BDT_T3_741_CNAT  | Healthy       | 19.1      |
| 9        | 3_75   | 072024_PAN_BDT_T3_725_CNAT  | Healthy       | 13.7      |
| 10       | 2_39   | 92022_PAN_BDT_T2_51_CNAT    | Healthy       | 3.84      |
| 11       | 2_50   | 92022_PAN_BDT_T2_42_CNAT    | Healthy       | 26.6      |
| 12       | 3_68   | 92022_PAN_BDT_T3_38_CNAT    | Healthy       | 7.78      |
| 13       | 3_75   | 92022_PAN_BDT_T3_42_CNAT    | Healthy       | 5.44      |
| 14       | 1_23   | 102023_PAN_BDT_T1_94_CNAT   | CLB           | 14.1      |
| 15       | 1_26   | 102023_PAN_BDT_T1_90_CNAT   | CLP           | 29        |
| 16       | 2_34   | 102023_PAN_BDT_T2_198_CNAT  | CLB           | 13.7      |
| 17       | 2_39   | 102023_PAN_BDT_T2_183_CNAT  | CLB           | 40.2      |
| 18       | 2_50   | 102023_PAN_BDT_T2_223_CNAT  | CLB           | 32.6      |
| 19       | 3_68   | 102023_PAN_BDT_T3_338_CNAT  | CLP           | 62.4      |
| 20       | 3_75   | 102023_PAN_BDT_T3_335_CNAT  | CLP           | 71.8      |
| 21       | 1_26   | 92022_PAN_BDT_T1_5_CNAT     | Healthy       | 44        |
| 22       | 2_34   | 072024_PAN_BDT_T2_1051_CNAT | Healthy       | 6.14      |
| 23       | 4_48   | 102023_PAN_BDT_T4_440_PSTR  | Healthy       | 89.6      |
| 24       | 2_59   | 072024_PAN_BDT_T2_611_SSID  | Healthy       | 11.6      |
| 25       | 1_10   | 072024_PAN_BDT_T1_580_SSID  | Healhty       | 1.99      |
| 26       | 1_7    | 072024_PAN_BDT_T1_558_SSID  | Healthy       | 11.7      |
| 27       | 1_18   | 92022_PAN_BDT_T1_41_SSID    | Healthy       | 5.16      |
| 28       | 2_55   | 072024_PAN_BDT_T2_627_SSID  | CLP           | 21.2      |
| 29       | 2_55   | 072024_PAN_BDT_T2_630_SSID  | Healthy       | 29.4      |
| 30       | 3_81   | 072024_PAN_BDT_T3_701_SSID  | Healthy       | 32        |
| 31       | 1_7    | 072024_PAN_BDT_T1_559_SSID  | CLP           | 25.2      |
| 32       | -      | Negative                    | -             | -         |
# 12/3/2026 Gel Image 
![](2026%20Gel%20Images/2026_12_03_Gel.png)
# Protocol
## I. PCR 
### PCR Preparation 
- thaw reagents & samples 
- UV & label PCR tubes (1 tube per sample)
- check that molecular water is aliquoted 
- include negative control (water) in calculations  
### Create master mix for each sample
copy and paste calculation table here: 

| Reagent         | Amount per 1 rxn (uL) | MasterMix Amount (uL) + 10% |
|-----------------|-----------------------|-----------------------------|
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
    3. 70°C for 1 minute
    4. 68°C for 1.5 minute _repeat 2-4 for 35 cycles
    5. 68°C for 5 minutes
    6. 8°C for Forever
