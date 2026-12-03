# Exercise - Darcy's Law

## Part 1 - Clay Liner

A 3-ft thick compacted clay liner is to be constructed at the bottom of a municipal waste landfill as shown below. The objective of the liner is to prevent leachate from escaping the landfill and contaminating the nearby groundwater. Even though the landfill has a leachate collection and drainage system, we will assume that leachate may pond to a max height of 1 ft.

![clay_liner.png](images/clay_liner.png){width="520"}

You have been asked to perform an analysis of the potential seepage of the leachate. The landfill covers an area that is roughly 10 acres in size. Assuming that the vertical hydraulic conductivity of the liner is 1e-7 cm/s, answer the following:

a) How much leachate would potentially escape the landfill each day?<br>
b) Assuming n<sub>e</sub> = 0.2, what is the travel time [yrs] for the leachate to move through the liner?

Excel starter file: [clayliner.xlsx](files/clayliner.xlsx)<br>
Excel solution: [clayliner_key.xlsx](files/clayliner_key.xlsx) 

## Part 2 - Two Soils in a Tube

A horizontal tube between two reservoirs holds 2 ft of soil A and 2 ft of soil B in series. The reservoirs hold the water 4.0 ft and 6.5 ft above the datum. Points A, B, C, and D are on the tube's axis, 1.5 ft above the datum: A and D at the ends, B at the contact between the soils, and C halfway through soil B.

![two_soils.png](images/two_soils.png){width="685"}

a) What are the equivalent hydraulic conductivity of the tube and the discharge velocity through it [ft/day]?

b) How much head is lost in each soil? Why does one soil lose more than the other?

c) Find the total head, elevation head, pressure head, and pore pressure at A, B, C, and D. Use γ<sub>w</sub> = 62.4 pcf.

Excel starter file: [two_soils.xlsx](files/two_soils.xlsx)<br>
Excel solution: [two_soils_KEY.xlsx](files/two_soils_KEY.xlsx)

## Part 3 - Cutoff Wall

A confined sand, 25 ft thick, lies between a clay layer and the bedrock. A river on the left and a drain on the right both cut through the clay into the sand, 600 ft apart, and they hold the head in the sand at 32 ft and 26 ft above the bedrock. To cut the seepage, a soil-bentonite cutoff wall 3 ft wide is built through the sand halfway between them and keyed into the bedrock. A wall like this is built by digging a trench under bentonite slurry, which holds the trench open, and backfilling it with a mix of soil and bentonite; the finished wall has a very low hydraulic conductivity.

![cutoff_wall.png](images/cutoff_wall.png){width="890"}

| Material | k (cm/s) | n<sub>e</sub> |
|----------|---------:|------:|
| Sand | 1e-2 | |
| Cutoff wall | 1e-7 | 0.30 |

Treat the flow in the sand as horizontal and one-dimensional, and assume the river and drain heads don't change when the wall is built.

a) Before the wall is built, what is the flow through a 1 ft wide slice of the sand [ft³/day]?

b) With the wall, the sand and the wall are in series along the flow path, like layers with the flow perpendicular to them. Find the equivalent hydraulic conductivity of the 600 ft path and the flow through a 1 ft wide slice. By what percent does the wall cut the flow?

c) What are the heads just upstream and just downstream of the wall? Where is the head lost?

d) How long does it take water to cross the wall [years]?

Excel starter file: [cutoff_wall.xlsx](files/cutoff_wall.xlsx)<br>
Excel solution: [cutoff_wall_KEY.xlsx](files/cutoff_wall_KEY.xlsx)
