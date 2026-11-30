# Homework - Well Equations

These problems use the steady well equations and the Theis equation for transient flow. $W(u)$, the Theis well function, is the exponential integral: `scipy.special.exp1(u)` in Python. In Excel, use this formula, with your own cell for `X1` (the starter files also give it):

`=IF(X1>10,0,IF(X1<0.01,-0.5772-LN(X1)+X1-X1^2/4,-0.5772-LN(X1)-SUMPRODUCT((-X1)^ROW($1:$40)/(ROW($1:$40)*FACT(ROW($1:$40))))))`

**1. Pumping test.** A well fully penetrating an unconfined aquifer is pumped at a constant **15** L/s for three days. Before pumping, the saturated thickness is $H$ = **15** m. The drawdown is recorded at two observation wells, **5** m and **15** m from the pumping well:

| Time since pumping began (min) | s at 5 m (m) | s at 15 m (m) |
|------:|------:|------:|
| 2 | 0.03 | 0.00 |
| 5 | 0.15 | 0.00 |
| 10 | 0.32 | 0.00 |
| 15 | 0.45 | 0.02 |
| 20 | 0.54 | 0.04 |
| 30 | 0.69 | 0.08 |
| 45 | 0.84 | 0.15 |
| 60 | 0.96 | 0.21 |
| 90 | 1.12 | 0.32 |
| 120 | 1.24 | 0.41 |
| 180 | 1.42 | 0.54 |
| 240 | 1.54 | 0.65 |
| 360 | 1.72 | 0.80 |
| 480 | 1.85 | 0.91 |
| 720 | 2.03 | 1.07 |
| 1,000 | 2.18 | 1.21 |
| 1,440 | 2.35 | 1.37 |
| 2,160 | 2.55 | 1.54 |
| 2,880 | 2.69 | 1.67 |
| 4,320 | 2.88 | 1.85 |

a. At each observation well, find the head, $h = H - s$, and then $H^2 - h^2$. Plot $H^2 - h^2$ at both wells against time, with a log scale for time. Which points don't fall on a straight line, and why?

b. Use the Cooper–Jacob method on each observation well. Fit a straight line through the later points, find $\Delta(H^2 - h^2)$ (the change over one log cycle) and $t_0$ (where the line crosses $H^2 - h^2$ = 0), and calculate the hydraulic conductivity and specific yield:

>>$k = \dfrac{2.3\,q}{2\pi\,\Delta(H^2 - h^2)}, \qquad S_y = \dfrac{2.25\,kHt_0}{r^2}$

Check that $u = r^2S_y/(4kHt)$ is less than 0.05 for the earliest point you used. Do the two wells agree?

c. Now treat the end of the test (4,320 min) as steady and use the steady unconfined equation with the two observation wells:

>>$k = \dfrac{q\ln\left(r_2/r_1\right)}{\pi\left(h_2^2 - h_1^2\right)}$

Calculate $k$ [cm/s]. Then find the radius of influence, $R$, where $h$ reaches $H$, and compare it with $R = 1.5\sqrt{kHt/S_y}$ at the end of the test. What does this tell you about the $R$ you get from a pumping test?

Excel starter file: [pumping_test.xlsx](files/pumping_test.xlsx)

Python starter file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/06_wells/files/pumping_test.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

**2. Two wells.** Two wells are installed **60** ft apart in an unconfined aquifer **40** ft thick. The water table is **5** ft below the top of the aquifer, so the saturated thickness is $H$ = 35 ft. The hydraulic conductivity is **0.02** ft/min, and each well (**6** inches in diameter) pumps **35** gallons per minute.

a. Use a radius of influence of **3,000** ft and compute the steady water table along a cross section through both wells. Let x range from −250 to +250 ft in steps of 10 ft, with x = 0 halfway between the wells. At each x, calculate the distance to each well ($r_1$ and $r_2$; use $r = r_w$ at a well), the head from each well alone ($h_1$ and $h_2$), and the head with both pumping ($h_{comb}$):

>>$h = \sqrt{H^2 - \dfrac{q \ln\left(R/r\right)}{\pi k}}, \qquad h_{comb} = \sqrt{H^2 - \dfrac{1}{\pi k}\sum_{i=1}^n{q_i \ln\left(R/r_i\right)}}$

Plot $H$, $h_1$, $h_2$, and $h_{comb}$ together. If you have done it correctly, it should look something like this:

![plot.png](images/plot.png)

b. The wells start pumping at the same time. With a specific yield of $S_y$ = **0.15**, compute $h_{comb}$ after **1** day and after **30** days of pumping, using the Theis equation in the same form (the wells still add in $H^2 - h^2$):

>>$h_{comb} = \sqrt{H^2 - \dfrac{1}{2\pi k}\sum_{i=1}^n{q_i W(u_i)}}, \qquad u_i = \dfrac{r_i^2 S_y}{4kHt}$

Plot both with the steady $h_{comb}$ from part a.

c. How long would the wells have to pump for the steady solution with $R$ = 3,000 ft to apply? Use $R = 1.5\sqrt{kHt/S_y}$. Is the steady solution a good model for a project that pumps for a month?

Excel starter file: [two_wells.xlsx](files/two_wells.xlsx)

Python starter file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/06_wells/files/two_wells.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

**3. Pump failure.** A single well, **0.3** m in diameter, dewaters a small pit **10** m away in an unconfined aquifer with $H$ = **20** m, $k$ = **2e-4** m/s, and $S_y$ = **0.15**. It pumps **30** L/s. The pit needs the water table at least **3** m below its static level: $h \le$ 17 m at the pit.

a. How long after the pump starts is the pit dewatered? Use the Theis equation in the $H^2 - h^2$ form from Problem 2.

b. What are the heads at the pit and at the well after **3** days of pumping? Compare each drawdown with $H$: is the $H^2 - h^2$ form reliable at the pit, and at the well?

c. After 3 days, the power fails and the pump stops. Superposition works in time as well as in space: after the pump stops at $t_p$, the head is the same as if the well kept pumping $q$ and a second well at the same spot started pumping $-q$ at $t_p$:

>>$H^2 - h^2 = \dfrac{q}{2\pi k}\left[W(u) - W(u')\right], \qquad u' = \dfrac{r^2 S_y}{4kH\left(t - t_p\right)}$

Plot the head at the pit from 0 to 6 days. How long after the failure does the water rise back above the required level? What does this mean for the design of a dewatering system?

Excel starter file: [recovery.xlsx](files/recovery.xlsx)

Python starter file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/06_wells/files/recovery.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

## Submission

If you completed any of the problems using Google Colab, use the "File|Download|Download .ipynb" command to download your notebook as an .ipynb file.

Combine your PDFs, spreadsheets, and *.ipynb notebook files into a single zip archive and upload it to Canvas.

!!! note "Do not put your name or NetID in the file"
    Canvas records who submitted each file, so your name is not needed
    inside the file itself. Leaving it out means your work can be graded
    anonymously, which keeps grading fair. This applies to scans and photos
    too — please don't write your name on the page.

## Grading Rubric

**Total: 30 points**

| Criteria | Points |
|----------|:------:|
| Problem 1a: H² − h² vs. log time plot | 2 |
| Problem 1b: k and S<sub>y</sub> by Cooper–Jacob from both wells, with the u check | 5 |
| Problem 1c: k by the steady equation; R compared with 1.5√(kHt/S<sub>y</sub>) | 4 |
| Problem 2a: Steady two-well cross section | 4 |
| Problem 2b: Transient cross sections at 1 and 30 days | 3 |
| Problem 2c: Pumping time for R = 3,000 ft | 2 |
| Problem 3a: Time to dewater the pit | 2 |
| Problem 3b: Heads at 3 days, and whether the $H^2 - h^2$ form holds at each | 1 |
| Problem 3c: Recovery plot, time to rise above the required level, and its meaning | 5 |
| Documentation and work shown clearly | 2 |
