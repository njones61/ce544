# Homework - Soldier Pile and Tieback Wall

This wall is based on the example in the manual for SNAILZ, Caltrans's program for soil nail and tieback walls, which Rocscience reproduces as problem 49 of the Slide2 verification manual and [Tutorial LEM-9](https://xslope.org/en/latest/tutorials/lem09_tieback_wall/){:target="_blank"} works through. A 30 ft cut at the toe of a two-layer slope is held by a soldier pile wall with two rows of grouted tiebacks. The cut, the soils, the soldier piles, and the slip surface are the manual's, but the tiebacks are a different design. In this homework you will model both kinds of support in XSLOPE Studio, the tiebacks as reinforcement lines and the soldier piles as a pile line, and compare your design with the manual's. The data are in feet and pounds.

![soldier_wall.png](images/soldier_wall.png){width="800"}

There is no water table. The model has been prepared for you, with everything but the tiebacks and the soldier piles:

[xslope_soldier_wall.xlsx](files/xslope_soldier_wall.xlsx)

Record your answers on this answer sheet, which has a section for each part:

[soldier_wall_answers.docx](files/soldier_wall_answers.docx)

Open the Excel file in XSLOPE Studio with **File → Open**. The non-circular surface table holds the manual's slip surface, a wedge from the toe of the wall at (0, 0) through (37, 33.6) to the ground near (60, 66). To find the factor of safety on that surface, choose **Run LEM…** with **Analysis** set to **Single surface** and **Surface** to **Non-circular**, and keep the model's 60 slices. The dialog runs one **Method** at a time, so each part that asks for Janbu (Corrected) and Spencer takes two runs. SNAILZ analyzes wedges by force equilibrium, as Janbu's method does, so the references for this wall report Janbu (Corrected).

**(a) The cut without support**

What is the factor of safety on the manual's surface by Janbu (Corrected), and by Spencer's method? Enter your answers in part (a) of the answer sheet.

**(b) The tiebacks**

Each tieback starts at its head on the wall at x = 0 and runs 20° below horizontal. The tiebacks in each row are 10 ft apart along the wall.

| Row | Head elevation (ft) | Length (ft) | Tensile capacity (lb) |
|:---:|:-------------------:|:-----------:|:---------------------:|
| Upper | 20 | 40 | 170,000 |
| Lower | 8 | 36 | 220,000 |

The grout bond develops 12,000 lb per foot of tieback. How long a bond does each tieback need to develop its full tensile capacity? What force per foot of wall can each row give?

Add the two rows in the **Reinforcement lines** editor:

| Parameter | Value |
|-----------|-------|
| End 1 (the head) | (0, 20) and (0, 8) |
| End 2 | x = L cos 20°, y = head − L sin 20°, where L is the length |
| Type | Tieback |
| Tmax | the tensile capacity, in lb |
| Spacing | 10 |
| Lp1 | 0, since the wall holds the head of each tieback: its bearing plate is as strong as the steel, so the full force is available right at the face |
| Lp2 | the bond length you computed |

Find the factor of safety on the manual's surface again, by Janbu (Corrected) and by Spencer's method. Read the table of reinforcement forces at the crossings, under the plot: what limits the force each row gives the surface? Enter your answers in part (b) of the answer sheet.

**(c) The soldier piles**

Slide2 models the soldier piles as a pile line on the face of the wall that resists 5,900 lb of shear per foot of wall wherever a slip surface crosses it. Add them in the **Piles** editor as one line from (0, 30) to (0, −7), with **H** = 5900, **S** = 1, and **Appl** Active.

Find the factor of safety on the manual's surface by Janbu (Corrected) and by Spencer's method. Tutorial LEM-9 runs the manual's own design on this surface, with tiebacks 35 and 33 ft long, 25° below horizontal, and 8 ft apart, which give 15,043 and 20,527 lb per foot of wall. It reports F = 1.469 by Janbu (Corrected) and 1.439 by Spencer's method. How do your results compare, and what in the two designs accounts for the difference? Enter your answers in part (c) of the answer sheet.

**(d) Which support does more?**

Delete the tieback rows, keep the soldier piles, and find the factor of safety on the manual's surface by Janbu (Corrected). With your earlier results, that gives F by Janbu (Corrected) for four cases: no support, tiebacks only, soldier piles only, and both. Which support does more for this surface, and why? Try Spencer's method on the soldier piles alone too: what does XSLOPE report? Enter your answers in part (d) of the answer sheet.

**(e) Searches**

Put both supports back, and in **Run LEM…** set **Method** to **Spencer** and **Analysis** to **Auto search**. Run a non-circular search first, which starts from the manual's surface. Then set **Surface** to **Circular** and turn on **Grid search** for a circular search; the circles table holds a starting circle for it. Does either search find a surface more critical than the manual's? Right-click the plot and choose **Save image…** to save a PNG of the critical solution from the non-circular search, and paste it into part (e) of the answer sheet with your answers.

## Submission

Save your model with both supports with **File → Save As**, and save the filled-in answer sheet as a PDF. Put the model and the PDF in a single zip archive, and upload it to Canvas.

!!! note "Do not put your name or NetID in the file"
    Canvas records who submitted each file, so your name is not needed
    inside the file itself. Leaving it out means your work can be graded
    anonymously, which keeps grading fair. This applies to scans and photos
    too — please don't write your name on the page.

## Grading Rubric

**Total: 30 points**

| Criteria | Points |
|----------|:------:|
| Part A: Factor of safety without support, by Janbu (Corrected) and Spencer | 3 |
| Part B: Bond lengths, force per foot of wall, F with the tiebacks, and what limits each row | 8 |
| Part C: F with both supports, compared with the manual's design | 6 |
| Part D: The table of four cases, which support does more, and Spencer on the piles alone | 7 |
| Part E: Both searches, and whether either finds a more critical surface | 6 |

Sources: California Department of Transportation (Caltrans). *SNAIL / SNAILZ Program for Soil-Nailed Wall Analysis, Reference Manual*. Caltrans, Sacramento. Rocscience Inc. [*Slide2 Slope Stability Verification Manual*](https://www.rocscience.com/help/slide2/verification-theory/verification-manuals), problem 49.
