# Exercise - Well Equations

## Part 1 - Confined Aquifer

In this exercise, you will calculate the head at the well and as a function of distance from the well for a confined aquifer.

![confined.png](images/confined.png)

The following equation can be used to calculate the head (h) as a function of distance (r) from the well:

>>$h = H + \dfrac{q}{2\pi k D} \ln\left(\dfrac{r}{R}\right)$

Where:

>>h = head [L]<br>
H = initial head prior to pumping [L]<br>
q = flow rate [L³/T]<br>
k = hydraulic conductivity [L/T]<br>
D = thickness of the confined aquifer [L]<br>
r = distance from the well [L]<br>
R = radius of influence of the well [L]

Assume the following values for the confined aquifer:

| Parameter | Value | Units |
|-----------|-------|-------|
| H         | 50    | m     |
| q         | 0.2   | m³/s  |
| k         | 1e-3  | m/s   |
| D         | 15    | m     |
| R         | 500   | m     |
| \(r_w\)   | 0.1   | m     |

a) Calculate the head at the well (r = \(r_w\)).

b) Let r vary from \(r_w\) to R. Calculate and plot the head as a function of distance (r) from the well.

Excel starter file: [confined.xlsx](files/confined.xlsx)

Excel solution file: [confined_KEY.xlsx](files/confined_KEY.xlsx)

Python starter file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/06_wells/files/confined.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

Python solution file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/06_wells/files/confined_KEY.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

## Part 2 - Unconfined Aquifer

In this exercise, you will calculate the head at the well and as a function of distance from the well for an unconfined aquifer.

![unconfined.png](images/unconfined.png)

The following equation can be used to calculate the head (h) as a function of distance (r) from the well:

>>$h = \sqrt{H^2 - \dfrac{q \ln\left(\dfrac{R}{r}\right)}{\pi k} }$

Where:

>>h = head [L]<br>
H = initial head prior to pumping [L]<br>
q = flow rate [L³/T]<br>
R = radius of influence of the well [L]<br>
r = distance from the well [L]<br>
k = hydraulic conductivity [L/T]

Assume the following values for the unconfined aquifer:

| Parameter | Value | Units |
|-----------|-------|-------|
| q         | 0.2   | m³/s  |
| k         | 1     | cm/s  |
| H         | 50    | m     |
| R         | 500   | m     |
| \(r_w\)   | 0.1   | m     |

a) Calculate the head at the well (r = \(r_w\)).

b) Let r vary from \(r_w\) to R. Calculate and plot the head as a function of distance (r) from the well.

Excel starter file: [unconfined.xlsx](files/unconfined.xlsx)

Excel solution file: [unconfined_KEY.xlsx](files/unconfined_KEY.xlsx)

Python starter file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/06_wells/files/unconfined.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

Python solution file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/06_wells/files/unconfined_KEY.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

## Part 3 - Transient Drawdown, Unconfined Aquifer

Parts 1 and 2 are steady: the well has pumped long enough for the cone of depression to stop growing at $R$. When the pump starts, the water comes out of storage instead, and the cone spreads with time. For an unconfined aquifer, the Theis equation works in the same $H^2 - h^2$ form as the steady equation, with the specific yield, $S_y$:

>>$h = \sqrt{H^2 - \dfrac{q}{2\pi k}W(u)}, \qquad u = \dfrac{r^2 S_y}{4kHt}$

Where:

>>$S_y$ = specific yield [-]<br>
$t$ = time since pumping began [T]<br>
$W(u)$ = the Theis well function

$W(u)$ is the exponential integral. In Python it is `scipy.special.exp1(u)`. In Excel, use this formula, with your own cell for `X1`:

`=IF(X1>10,0,IF(X1<0.01,-0.5772-LN(X1)+X1-X1^2/4,-0.5772-LN(X1)-SUMPRODUCT((-X1)^ROW($1:$40)/(ROW($1:$40)*FACT(ROW($1:$40))))))`

At late time, it becomes the steady unconfined equation with $R = 1.5\sqrt{kHt/S_y}$.

Use the unconfined aquifer of Part 2, but with a lower hydraulic conductivity, $k$ = 0.05 cm/s, and a specific yield of $S_y$ = 0.2.

a) Calculate the head at the well and $R$ after 1 hour, 1 day, 10 days, and 100 days, and plot the head against $r$ for each time with the steady curve for $R$ = 500 m.

b) How long does it take for $R$ to reach 500 m? A confined aquifer's storativity is about $10^{-5}$ to $10^{-3}$, far smaller than a specific yield. With the same $kH$, would the cone reach 500 m sooner or later in a confined aquifer, and why?

Excel starter file: [transient.xlsx](files/transient.xlsx)

Excel solution file: [transient_KEY.xlsx](files/transient_KEY.xlsx)

Python starter file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/06_wells/files/transient.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

Python solution file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/06_wells/files/transient_KEY.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>
