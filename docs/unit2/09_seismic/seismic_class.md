# Exercise - Seismic Slope Stability

In this exercise you will run a pseudostatic analysis in one stage and in two, find the slope's yield coefficient and its Newmark displacement in an earthquake at BYU, and check the earth dam from the rapid drawdown exercise after its foundation sand liquefies. Tutorials [LEM-14](https://xslope.org/en/latest/tutorials/lem14_pseudostatic/){:target="_blank"} and [LEM-15](https://xslope.org/en/latest/tutorials/lem15_yield_newmark/){:target="_blank"} show each dialog step by step.

## Problem 1 - One Slope, Two Procedures

This is the slope of Duncan, Wright, and Brandon's (2014) Fig. 10.7 and Table 10.4, 2.5:1 and 30 ft high, dry, at k<sub>h</sub> = 0.15, with their soil 3 (Table 10.3):

![dwb_slope.png](images/dwb_slope.png){width="880"}

Open this file in XSLOPE Studio. It has the section and a starting circle, and no strengths yet:

[xslope_dwb_slope.xlsx](files/xslope_dwb_slope.xlsx)

1. In **Global parameters**, set **Horizontal seismic coefficient k_h** to 0.15.

2. One stage: in **Materials**, enter the R envelope as **c** = 300 and **φ** = 15.5, with **d** and **psi** at 0. Click **Run → Run LEM…** (Spencer, **Auto search**, 40 slices, the boxes under **Seismic** clear). What is F? Table 10.4 gives 1.07. Save the model.

3. Two stages: save the model under a new name, and enter c = 0, φ = 34, d = 327, and psi = 16.8. Run LEM with **Two-stage seismic** ticked and **Stage 2 strength** set to `Kc = 1 envelope`. What is F? Table 10.4 gives 1.19. What fraction of the two-stage F is the one-stage F?

4. The screen: k<sub>h</sub> = 0.15 is Hynes-Griffin and Franklin's (1984) coefficient for a peak acceleration on rock of 0.30 g. Their method also reduces the strength to 80 percent and asks for F ≥ 1.0. Set **Strength factor** to 0.8 and run. Does the slope pass?

5. Run the screen again with **Stage 2 strength** set to `Interpolated (as in rapid drawdown)`. Does it pass now? Why does the interpolation give this soil more strength? Which verdict would you report?

6. Open your one-stage model again. Set **Vertical seismic coefficient k_v (+ down)** to 0.075, half of k<sub>h</sub>, and run; then −0.075, and run. Which direction governs, and why? Set k<sub>v</sub> back to 0 and save.

Solutions: [xslope_dwb_slope_ONE_STAGE_solution.xlsx](files/xslope_dwb_slope_ONE_STAGE_solution.xlsx) and [xslope_dwb_slope_TWO_STAGE_solution.xlsx](files/xslope_dwb_slope_TWO_STAGE_solution.xlsx)

**2.** F = 1.068, against Table 10.4's 1.07, on a circle from the toe to x = 92 that dips 3 ft below the toe.

**3.** Stage 1 (static) gives 2.287 and stage 2 F = 1.192, against Table 10.4's 1.19. The one-stage F is 0.896 of the two-stage F, inside the 81 to 90 percent of the lecture's table. The R envelope lies below the K<sub>c</sub> = 1 envelope, so the one-stage procedure is the conservative one.

**4.** F = 0.953, on the same circle: below 1.0, so the slope fails the screen. Every slice takes its undrained strength in stage 2, so the factor multiplies all of it, and F is 0.8 times 1.192.

**5.** F = 1.052 (1.314 with a strength factor of 1), so the slope passes. The interpolation moves each slice's strength from the K<sub>c</sub> = 1 envelope toward the drained envelope (φ′ = 34°), by its stress ratio at consolidation, and at the stresses on most of this circle the drained envelope lies well above the K<sub>c</sub> = 1 envelope. The verdict turns on the stage 2 strength: the K<sub>c</sub> = 1 envelope is the one Table 10.4 uses and the conservative one, and the interpolation is the procedure the text describes. With F this close to 1.0 either way, the next step is a sliding block analysis.

**6.** Down (+0.075): F = 1.061. Up (−0.075): F = 1.075. Down governs: it adds 7.5 percent to every slice's weight, and with it to the force driving the slope, while the R envelope's intercept, c<sub>R</sub> = 300 psf, which carries about 40 percent of the strength on this circle, doesn't grow with the weight. Either way F moves by less than 1 percent, which is why k<sub>v</sub> is usually neglected.

## Problem 2 - The Yield Coefficient and the Sliding Block

Continue with your one-stage model from Problem 1, with k<sub>v</sub> back at 0. The site is Brigham Young University, Provo, at latitude 40.2518 and longitude −111.6493. We'll look up its peak ground accelerations on rock together:

1. Open the U.S. Geological Survey's [Earthquake Hazard Toolbox](https://earthquake.usgs.gov/nshmp/){:target="_blank"} and its [Dynamic Hazard Curves](https://earthquake.usgs.gov/nshmp/hazard/dynamic){:target="_blank"} application.
2. Set **Model** to `Conterminous U.S. 2023.R2`. The tool opens on the 2018 edition.
3. Enter the **Latitude** and **Longitude**.
4. Leave **Site Class Presets** on `BC (Vs30 760)`, the site class for rock.
5. Click **Plot**. On the **Response Spectrum Data** tab, read the **PGA** column in the rows `475 (10% in 50)` and `2475 (2% in 50)`.

Then, in XSLOPE:

1. Click **Run → Run LEM…** with **Find the yield coefficient k_y** ticked (Spencer, **Auto search**). The Log gives k<sub>y</sub> on two circles. How far apart are they? Is k<sub>y</sub> above or below 0.15, and how does that fit Problem 1's F = 1.068?

2. Click **Run → Newmark…**. Choose [anderson_dam_1989_243.txt](files/anderson_dam_1989_243.txt) with **Browse…**, the 1989 Loma Prieta earthquake recorded below Anderson Dam. Set **Scaling** to **Target peak acceleration (g)** at BYU's 2% in 50 years PGA. **Yield coefficient k_y** is filled from step 1. Click **Run**. What is D, and which direction of the record governs? Is it within Hynes-Griffin and Franklin's tolerable 1 m?

3. Now the 10% in 50 years PGA. Before you run it, what D do you expect? Run it to check.

Solution: the one-stage solution from Problem 1, [xslope_dwb_slope_ONE_STAGE_solution.xlsx](files/xslope_dwb_slope_ONE_STAGE_solution.xlsx)

**The site.** PGA = 0.174 g at 10% in 50 years and 0.525 g at 2% in 50 years. With **Model** left on the 2018 edition, the 2% value reads 0.623 g.

**1.** k<sub>y</sub> = 0.1864 on the static critical circle (F = 1.534 with no seismic force), and 0.1818 on the circle with the lowest yield coefficient, which comes out a little farther back, at x = 93 against 86. They differ by 2.5 percent. k<sub>y</sub> is above 0.15, as it must be: at k<sub>h</sub> = 0.15 the slope still had F above 1, so it takes a larger coefficient to bring F down to 1.

**2.** D = 4.64 in at 0.525 g, with the record's positive accelerations pushing the block downslope (11 slip episodes); the other way it is 1.99 in. That is about 12 cm, well within 1 m.

**3.** D = 0. Scaled to 0.174 g, the record's peak never reaches k<sub>y</sub>g = 0.182 g, so the block never slides.

## Problem 3 - After the Earthquake

This is the earth dam from the [rapid drawdown exercise](../08_rapid/rapid_class.md), with the reservoir at full pool, El. 302:

![earth_dam.png](../04_xslope/images/earth_dam.png){width="950"}

Suppose the foundation sand is loose, with (N<sub>1</sub>)<sub>60</sub> = 8, and liquefies in the earthquake. After the shaking, its strength is the liquefied strength ratio times the vertical effective stress before the earthquake. Olson and Stark (2002) correlate the ratio with the blow count: s<sub>u</sub>(liq)/σ′<sub>vo</sub> = 0.03 + 0.0075 (N<sub>1</sub>)<sub>60</sub> = 0.09.

Open this file, the starting model of the rapid drawdown exercise, with the full pool as **Seep BC** Set 1:

[xslope_earth_dam_quake.xlsx](files/xslope_earth_dam_quake.xlsx)

1. In **Seepage** mode, build the mesh with the default settings, and click **Run → Run Seep…**.

2. In **LEM** mode, click **Run → Run LEM…** (Spencer, **Auto search**, 40 slices, **Rapid drawdown** and the boxes under **Seismic** clear). This is the dam before the earthquake. What is F?

3. In **Materials**, set the sand's **option** to `ratio`, **c/p** to 0.09, and **c** to 0. Leave **u** on `seep`, and k<sub>h</sub> at 0: the shaking is over.

4. Run LEM again. What is F, and where does the critical circle go?

5. Why must **u** stay on `seep`? Why would a pseudostatic analysis or a sliding block, with the sand's strength before the earthquake, have missed this?

Solution: [xslope_earth_dam_quake_solution.xlsx](files/xslope_earth_dam_quake_solution.xlsx)

**2.** F = 1.904, the full pool's value from the rapid drawdown exercise, on a circle through the upstream shell from x = −11, in front of the toe, to x = 284 on the crest.

**4.** F = 1.267, on a deep circle from x = −39 to x = 296 on the crest, down to the bottom of the sand at El. 182. Sixteen of its 41 slices have their bases in the sand, where the strength is now 277 to 608 psf.

**5.** The ratio multiplies the vertical effective stress before the earthquake, the stress Olson and Stark correlated it with, so the pore pressures from the seepage solution have to stay in. With **u** set to `none`, the sand would get 810 to 1,135 psf, two to three times as much. A pseudostatic analysis or a sliding block holds every strength at its value before the earthquake, so it credits the sand with its full strength (φ′ = 32°) through the shaking and never sees the loss that takes F from 1.904 to 1.267. The Upper San Fernando Dam showed the same thing in 1971.

Sources: Brady, A. G., and Mork, P. N. (1990). *Loma Prieta, California, Earthquake October 18 (GMT), 1989; Processed Strong-Motion Records, Volume 1*. U.S. Geological Survey Open-File Report 90-247 (the Anderson Dam record, National Strong Motion Project station 1652). Duncan, J. M., Wright, S. G., and Brandon, T. L. (2014). *Soil Strength and Slope Stability*, 2nd ed., Wiley, Chapter 10. Hynes-Griffin, M. E., and Franklin, A. G. (1984). *Rationalizing the Seismic Coefficient Method*. Miscellaneous Paper GL-84-13, U.S. Army Corps of Engineers, Waterways Experiment Station, Vicksburg, MS. Olson, S. M., and Stark, T. D. (2002). "Liquefied strength ratio from liquefaction flow failure case histories." *Canadian Geotechnical Journal*, 39(3), 629–647. U.S. Geological Survey. [Earthquake Hazard Toolbox](https://earthquake.usgs.gov/nshmp/), Conterminous U.S. 2023.R2 model.
