Project for my electronic systems course. An analog op-amp for a phase locked loop.

150 kHz 45 nm Analog PLL
Group project for ECE 3760. Simulated in LTspice using a multiplier phase detector, an active PI loop filter, and a five-stage current-starved ring VCO. My part was designing and characterizing the two-stage op-amp in the loop filter.
Contents
`ltspice/SinePLL_final_alternate_45nm.asc` is the primary final schematic (`.tran 0 600u 0 20n`). Disable the `.step param VcNom` line if you only want the single nominal run. Older `.meas` lines reference `sq` and `VCO_FB` instead of `n5`.
`ltspice/PLL_final_alt_45nmVco.asc` is the alternate revision with VCO output buffers (`.tran 0 8m 0 15n`, `.options method=gear`).
`docs/Group_5_PLL_Final_Project_Report.pdf` has the block diagram, loop calculations, component tables, simulation plots, and team contributions.
I am not able to upload `PTM_45nm_HP.lib` as that was provided by our instructor.
