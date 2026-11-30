# Exercise - Darcy's Law in 2D

Assume you have a 2D domain with bedding planes declining at a sharp angle as shown below. 

![darcy_2d.png](images/darcy_2d.png){width="450"}

Recall the following equations:

$$
k_{xx} = k_r \cos^2\alpha + k_s \sin^2\alpha
$$

$$
k_{yy} = k_r \sin^2\alpha + k_s \cos^2\alpha
$$

$$
k_{xy} = k_{yx} = \frac{1}{2}\left(k_r - k_s\right) \sin(2\alpha)
$$

Here $r$ runs along the bedding (the larger conductivity, $k_r$) and $s$ across it, and $\alpha$ is measured counterclockwise from $x$ to $r$, so bedding that dips down to the right has a negative $\alpha$.

Assume the following:

| variable | value | units |
|----------|-------|-------|
| \(k_s\)  | 0.001 | cm/sec|
| \(k_r\)  | 0.005 | cm/sec|
| \(\alpha\) | -60 | degrees|

(a) Calculate the hydraulic conductivity tensor for the given domain assuming \(\alpha\) = -60 degrees.

(b) Let alpha range from 0 to -90 degrees. Calculate and plot $k_{xx}$ and $k_{yy}$ as a function of $\alpha$.

Excel starter file: [darcy2d.xlsx](files/darcy2d.xlsx)

Excel solution: [darcy2d_KEY.xlsx](files/darcy2d_KEY.xlsx)

Python starter file: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/03_goveqs/files/darcy_2d.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

Python solution: <a href="https://colab.research.google.com/github/njones61/ce544/blob/main/docs/unit1/03_goveqs/files/darcy_2d_KEY.ipynb" target="_blank"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>