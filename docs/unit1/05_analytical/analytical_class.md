# Exercise - Analytical Solutions

## Part 1 - Dupuit Problem

Consider the following profile representing the classic Dupuit problem with a rectangular cross-section:

![rect_section.png](images/rect_section.png){width=700px}

The flow through the section is given by:

>>$q = k \dfrac{\left(H_o^2 - H_D^2\right)}{2D}$

And the head (h) as a function of x is given by:

>$h = \sqrt{\dfrac{\left(H_D^2 - H_o^2\right)}{D} x + H_o^2}$


Assume the following parameters:

<div style="width: 30%;" markdown="1">

| Parameter | Value | Units |
|-----------|-------|-------|
| k         | 0.001 | cm/s  |
| D         | 100   | m     |
| \(H_o\)   | 5     | m     |
| \(H_D\)   | 1     | m     |

</div>



Calculate the flow rate per meter of width (q) and generate a plot of the head (h) as a function of x for the parameter values given above.

### Excel Solution

Excel starter file: [dupuit.xlsx](files/dupuit.xlsx)

Excel solution: [dupuit_KEY.xlsx](files/dupuit_KEY.xlsx)

### Python Solution

Python starter file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/05_analytical/files/dupuit.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

Python solution: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/05_analytical/files/dupuit_KEY.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>
 
## Part 2 - Flow Through an Earth Dam

Consider the following profile representing the flow through an earth dam:

![earthdam.png](images/earthdam.png){width=700px}

The flow through the section is given by:

>>$q = k L \tan(\alpha) \sin(\alpha)$

where:

>>$L = \dfrac{d}{cos(\alpha)}-\sqrt{\dfrac{d^2}{cos^2(\alpha)}-\dfrac{H^2}{sin^2(\alpha)}}$

Solve for the flow rate (q) using the set of parameters contained in the following Excel file. The worked solution, [analytical_example.pptx](files/analytical_example.pptx), steps through this dam with the pool at H = 8 m, so check your L and q against it.

Then raise the pool:

a) Below your solution, make a table with H from 2 to 9 m in 1 m steps, and compute L and q for each H. Δ, and so d, change with H too.

b) Plot q against H and L against H.

c) What do the plots show about how the seepage and the exit point c change as the pool rises?

Excel starter file: [earthdam.xlsx](files/earthdam.xlsx)

Excel solution: [earthdam_KEY.xlsx](files/earthdam_KEY.xlsx)

Worked solution: [analytical_example.pptx](files/analytical_example.pptx)
