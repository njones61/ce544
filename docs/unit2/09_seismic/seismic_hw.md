# Homework - Seismic Slope Stability

Loukidis, Bandini, and Salgado (2003) found the yield coefficient of a homogeneous slope by limit analysis and by the limit equilibrium methods, with the slope dry and with pore pressures. Rocscience reproduces their example as problem 62 of the Slide2 verification manual, and XSLOPE as its verification problem [VP62](https://xslope.org/en/latest/verification/rocscience/#vp62){:target="_blank"}. In this homework you will find the slope's yield coefficient, look up the peak ground accelerations at a site in Salt Lake City, screen the slope there with Hynes-Griffin and Franklin's (1984) method, and compute the Newmark displacement wherever the screen fails. [Tutorial LEM-15](https://xslope.org/en/latest/tutorials/lem15_yield_newmark/){:target="_blank"} shows the yield coefficient and Newmark steps.

![loukidis.png](images/loukidis.png){width="880"}

Record your answers on this answer sheet, which has a section for each part:

[seismic_hw_answers.docx](files/seismic_hw_answers.docx)

**(a) The yield coefficient, dry**

Start with **File → New** in **LEM** mode, and set **Units** to SI in **Global parameters**. Each table of points below is laid out like Studio's editors, x then y, so you can copy its values and paste them in.

The slope is one profile line, from the ground in front of the toe up the 3:1 face and across the crest, over a firm base at El. 0 (**Max depth** = 0):

| x | y |
|:---:|:---:|
| 0 | 25 |
| 35 | 25 |
| 110 | 50 |
| 200 | 50 |

The material:

| Parameter | Value |
|-----------|-------|
| γ | 20 kN/m³ |
| option | `mc` |
| c′ | 25 kPa |
| φ′ | 30° |
| u | `none` |

Add a starting circle with Xo = 72, Yo = 85, and Depth = 20.

Click **Run → Run LEM…**, leave **Method** on Spencer, **Analysis** on **Auto search**, and **Number of slices** at 40, and tick **Find the yield coefficient k_y**. The Log gives k<sub>y</sub> on the static critical circle and on the circle with the lowest yield coefficient. Run it again with **Method** set to Bishop's Simplified.

Loukidis et al. (2003, Table 3) found k<sub>y</sub> = 0.426 by Bishop's method on circles and 0.431 by Spencer's method on irregular surfaces. How do your values compare? Are the two candidate circles far apart? Save a PNG of the Spencer circle with the lowest k<sub>y</sub>, and save the model with **File → Save As**.

Enter your answers in part (a) of the answer sheet.

**(b) The same slope with r<sub>u</sub> = 0.5**

Save the model under a new name. In **Materials**, set **u** to `ru` and **ru** to 0.5, so that the pore pressure at every point is half the vertical stress there. Repeat both runs of part (a). Loukidis et al. found 0.127 by Bishop's method and 0.131 by Spencer's. How do your values compare? Why does the pore pressure lower k<sub>y</sub> so much?

Enter your answers in part (b) of the answer sheet.

**(c) The screen at the site**

The slope stands at the Utah State Capitol, Salt Lake City, at latitude 40.7774 and longitude −111.8882. Look up its peak ground accelerations on rock, as we did for BYU in class:

1. Open the U.S. Geological Survey's [Earthquake Hazard Toolbox](https://earthquake.usgs.gov/nshmp/){:target="_blank"} and its [Dynamic Hazard Curves](https://earthquake.usgs.gov/nshmp/hazard/dynamic){:target="_blank"} application.
2. Set **Model** to `Conterminous U.S. 2023.R2`. The tool opens on the 2018 edition.
3. Enter the **Latitude** and **Longitude**.
4. Leave **Site Class Presets** on `BC (Vs30 760)`, the site class for rock.
5. Click **Plot**. On the **Response Spectrum Data** tab, read the **PGA** column in the rows `475 (10% in 50)` and `2475 (2% in 50)`.

Hynes-Griffin and Franklin's (1984) screening method takes the seismic coefficient as half the peak acceleration on rock, k<sub>h</sub> = 0.5 PGA, reduces the strengths to 80 percent, and asks for F ≥ 1.0. The reduction applies to c′ and tan φ′, which gives c′ = 20 kPa and φ′ = 24.79°.

Run the screen four times: the dry slope and the slope with r<sub>u</sub> = 0.5, each at the 10% and the 2% in 50 years accelerations. For each, enter the reduced strengths in **Materials** and k<sub>h</sub> in **Global parameters**, and click **Run → Run LEM…** with Spencer, **Auto search**, and **Find the yield coefficient k_y** unticked. Which screens pass?

Enter the model edition, the site class, the two PGAs, and the four screens in part (c) of the answer sheet.

**(d) The sliding block**

A slope that fails the screen needs a closer look. For each screen that fails, click **Run → Newmark…**, choose the record [anderson_dam_1989_243.txt](files/anderson_dam_1989_243.txt) with **Browse…** (it is the class's record, the 1989 Loma Prieta earthquake below Anderson Dam), set **Scaling** to **Target peak acceleration (g)** at that screen's PGA, and type the Spencer k<sub>y</sub> from part (a) or (b) in **Yield coefficient k_y**. The sliding block uses the full strengths: the 80 percent belongs to the screen. Click **Run**. The model is in SI units, so D is in centimeters.

What is D, and which direction of the record governs? Hynes-Griffin and Franklin's method tolerates a displacement of 1 m. Is each displacement within it? Save a PNG of the **LEM · Newmark** view for your largest D.

Enter your answers in part (d) of the answer sheet.

**(e) Strengths**

Loukidis et al. analyzed the slope with r<sub>u</sub> = 0.5 using c′ and φ′, its drained strength. Which strengths does the lecture call for in a pseudostatic analysis of a saturated slope, and why? Which way would they move k<sub>y</sub> for a soil that contracts when it is sheared, and for one that dilates?

Enter your answer in part (e) of the answer sheet.

## Submission

Put the following files in a zip archive:

- The dry model from part (a)
- The model with r<sub>u</sub> = 0.5 from part (b)
- The answer sheet, with your pictures, saved as a PDF

Upload the zip archive to Canvas.

!!! note "Do not put your name or NetID in the file"
    Canvas records who submitted each file, so your name is not needed
    inside the file itself. Leaving it out means your work can be graded
    anonymously, which keeps grading fair. This applies to scans and photos
    too — please don't write your name on the page.

## Grading Rubric

**Total: 30 points**

| Criteria | Points |
|----------|:------:|
| Part A: Model as given, k<sub>y</sub> by Spencer and Bishop on both candidate circles, compared with Loukidis et al. | 7 |
| Part B: k<sub>y</sub> with r<sub>u</sub> = 0.5 by both methods, compared with Loukidis et al., and why the pore pressure lowers it | 5 |
| Part C: The site's PGAs, with the model edition and site class; k<sub>h</sub> and F for the four screens, and which pass | 9 |
| Part D: D for each screen that fails, its governing direction, and whether it is within 1 m | 6 |
| Part E: The strengths the lecture calls for, and which way they would move k<sub>y</sub> | 3 |

Sources: Brady, A. G., and Mork, P. N. (1990). *Loma Prieta, California, Earthquake October 18 (GMT), 1989; Processed Strong-Motion Records, Volume 1*. U.S. Geological Survey Open-File Report 90-247 (the Anderson Dam record, National Strong Motion Project station 1652). Duncan, J. M., Wright, S. G., and Brandon, T. L. (2014). *Soil Strength and Slope Stability*, 2nd ed., Wiley, Chapter 10. Hynes-Griffin, M. E., and Franklin, A. G. (1984). *Rationalizing the Seismic Coefficient Method*. Miscellaneous Paper GL-84-13, U.S. Army Corps of Engineers, Waterways Experiment Station, Vicksburg, MS. Loukidis, D., Bandini, P., and Salgado, R. (2003). "Stability of seismically loaded slopes using limit analysis." *Géotechnique*, 53(5), 463–479. Newmark, N. M. (1965). "Effects of earthquakes on dams and embankments." *Géotechnique*, 15(2), 139–160. Rocscience Inc. [*Slide2 Slope Stability Verification Manual*](https://www.rocscience.com/help/slide2/verification-theory/verification-manuals), problem 62. U.S. Geological Survey. [Earthquake Hazard Toolbox](https://earthquake.usgs.gov/nshmp/), Conterminous U.S. 2023.R2 model.
