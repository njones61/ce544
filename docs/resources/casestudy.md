# Term Project

For the term project, your group will take a slope that failed, rebuild it in XSLOPE from the published record, and find the soil strength that puts its factor of safety at 1.0. This is a back-analysis, and engineers use it after a failure to learn what strength the soil really had. You will then use that strength to design a repair. The project is worth 10% of your grade.

You will work in a group of two or three. Sign up for a group in Canvas by February 26: open **People**, choose **Term Project Groups**, and join a group. I will place anyone who doesn't have a group by then. Each group takes a different case.

## Schedule

| Due | Item |
|-----|------|
| Fri, Feb 26 | Group and case selected |
| Fri, Mar 12 | Data check |
| Thu, Apr 8 | Work day in class |
| Mon, Apr 12 | Presentation, executive summary, and XSLOPE files |
| Tue, Apr 13 | Presentations in class |

Each item is due on Canvas at 11:59 pm, one submission per group.

## Selecting a case

Pick a case from the [list below](#cases). One member of the group posts it in the **Term Project Cases** discussion on Canvas, with the names of the group members. Cases are first come, first served.

You can also propose your own. It needs a published source that gives the cross-section, the soil layers, their strengths, and the water conditions at failure. Post the source with your proposal, and wait for my approval before you start.

## Data check

Read your sources and submit a one- to two-page inventory of what they give you:

1. The cross-section, with the figure you will take the coordinates from
2. The soil layers, with the unit weight and strength of each
3. The water conditions at failure
4. The strength you will back-analyze, and why it is the most uncertain one
5. What the sources leave out, and the value you plan to assume for each missing item

## Analysis

1. **Build the model.** Enter the cross-section, soils, and water conditions at the time of failure.
2. **Back-analyze the failure.** Adjust the uncertain strength until the lowest factor of safety is 1.0. XSLOPE has a [back-analysis tool](https://xslope.org/en/latest/parametric/back_analysis/){:target="_blank"} that can do this for you. Compare your critical surface with the observed one, and your strength with the published values.
3. **Test your assumptions.** For each value the sources don't give, state what you assumed and why. Then run the model with a reasonable low and high value, and report how much your answer changes.
4. **Design a repair.** Choose a target factor of safety and give a reason for it. Add the repair to your model using the back-analyzed strength, and size it to meet the target. If the slope was actually repaired, compare your design with what was built.

## What to submit

**Executive summary.** Two pages, as a PDF. Describe the site and the failure, your model, the back-analysis, and the repair. Include a figure of the failure model and one of the repaired slope, each with its critical surface and factor of safety, and at least three references.

**Presentation.** A PowerPoint file for a talk of 8 to 10 minutes, followed by a few minutes of questions. Every member of the group presents part of it. Use photos, drawings, and your XSLOPE results more than bulleted lists.

**XSLOPE files.** The model at failure and the model with the repair.

Start each file name with your group number, such as `Group1_Summary.pdf`, `Group1_Presentation.pptx`, `Group1_Failure.xlsx`, and `Group1_Repair.xlsx`.

## Scoring

| Item | Points |
|------|:------:|
| Data check | 1 |
| XSLOPE models: failure, assumptions, and repair | 3 |
| Executive summary | 2 |
| Presentation | 4 |
| **Total** | **10** |

## Cases

The numbers in brackets refer to the [sources](#sources). "Textbook" is Duncan, Wright, and Brandon, which is [free through the BYU library](textbook.md). The journal papers are available through the library too, and the sources marked *open access* are free to anyone.

| Case | What happened | Strength to back-analyze | Repairs to consider | Sources |
|------|---------------|--------------------------|---------------------|---------|
| **San Luis Dam**, California, 1981 | Upstream slide after a large, fast reservoir drawdown | Friction angle of the clay slopewash under the upstream shell | Buttress at the upstream toe | [1], [2], textbook Ch. 2 |
| **Saint-Alban test embankment**, Quebec | Test fill raised on soft, sensitive clay until it failed | Undrained strength of the clay | Geogrid under the fill | [3], [4], [5] |
| **Mohicanville Dike No. 2**, Ohio | Dike failed during construction on peat and soft clay | Undrained strengths of the peat and the clay | Reinforcing mat under the fill | [6], textbook Ch. 8 |
| **Victor Braunig Dam**, Texas, 1969 | Downstream slide along a clay layer in the foundation | Friction angle of the foundation clay | Toe berm, relief wells | Textbook Sec. 12.3.3 |
| **Carsington Dam**, England, 1984 | Upstream slide through the core and a thin clay layer, just before the dam was finished | Strength of the yellow clay in the foundation | Flatter slope, toe berm | [7], [8] |
| **Aznalcóllar tailings dam**, Spain, 1998 | Dam slid forward on its clay foundation and released the tailings | Friction angle of the blue clay | Flatter slope, toe berm | [9], [10] |
| **Paris and Houston highway embankments**, Texas | Shallow slides many years after construction in compacted, high-plasticity clay | Long-term strength of the clay | Flatter slope, drained face | [11], textbook Sec. 12.3.4 |
| **Lodalen railway cut**, Norway, 1954 | Circular slide in a marine clay cut | Effective cohesion and friction angle of the marine clay | Flatter slope, drains, toe berm | [12], [13] |
| **Selset landslide**, England | Slip in a natural river valley slope in glacial till | Effective cohesion of the till | Toe protection, drains, regrading | [14], [15] |
| **Kettleman Hills landfill**, California, 1988 | Waste fill slid on the landfill's liner | Friction angle of the weakest liner interface | Flatter waste slope, toe buttress | [16], [17], [18], textbook Ch. 2 and 12 |
| **TVA Kingston ash pond**, Tennessee, 2008 | Dikes raised over loose, wet fly ash failed and the ash flowed out | Undrained strength of the ash and the slimes under it | Toe buttress, flatter dikes | [19] |
| **17th Street Canal**, New Orleans, 2005 | Levee and floodwall slid on soft clay as Hurricane Katrina raised the canal | Undrained strength of the clay | Landside berm | [20], [21], [22], textbook Ch. 2 |
| **Mount Polley tailings dam**, British Columbia, 2014 | Dam failed through a clay layer the site investigation had missed | Undrained strength of the clay layer | Flatter slope, buttress | [23] |
| **Lower San Fernando Dam**, California, 1971 | Upstream slide after an earthquake liquefied the hydraulic fill | Strength of the liquefied fill | Buttress, densified fill | [24], [25], textbook Ch. 10 |
| **Reinforced segmental wall**, Korea, 2003 | Geogrid-reinforced wall failed after heavy rain | Strength of the backfill | Longer reinforcement, drains, flatter upper slope | [26] |

## Sources

1. Chugh and Griffiths (2015). "Stability analyses of the 1981 San Luis Dam slide." *International Journal of Geoengineering Case Histories*, 3(2), 85-112. [doi](https://doi.org/10.4417/IJGCH-03-02-03), *open access*
2. Stark and Duncan (1991). "Mechanisms of strength loss in stiff clays." *Journal of Geotechnical Engineering*, 117(1), 139-154. [doi](https://doi.org/10.1061/%28ASCE%290733-9410%281991%29117:1%28139%29)
3. La Rochelle, Trak, Tavenas, and Roy (1974). "Failure of a test embankment on a sensitive Champlain clay deposit." *Canadian Geotechnical Journal*, 11(1), 142-164. [doi](https://doi.org/10.1139/t74-009)
4. Lehtonen and Länsivaara (2016). "Back-calculation of the Saint-Alban A test embankment with a new modelling approach in LEM." *17th Nordic Geotechnical Meeting*, Reykjavik. *Open access*
5. Taechakumthorn and Rowe (2012). "Performance of a reinforced embankment on a sensitive Champlain clay deposit." *Canadian Geotechnical Journal*, 49(8), 917-927. [doi](https://doi.org/10.1139/t2012-053)
6. Duncan, Schaefer, Franks, and Collins (1987). "Design and performance of a reinforced embankment for Mohicanville Dike No. 2 in Ohio." *Transportation Research Record* 1153, 15-25.
7. Skempton and Vaughan (1993). "The failure of Carsington Dam." *Géotechnique*, 43(1), 151-173. [doi](https://doi.org/10.1680/geot.1993.43.1.151)
8. Potts, Dounias, and Vaughan (1990). "Finite element analysis of progressive failure of Carsington embankment." *Géotechnique*, 40(1), 79-101. [doi](https://doi.org/10.1680/geot.1990.40.1.79)
9. Alonso and Gens (2006). "Aznalcóllar dam failure. Part 1: Field observations and material properties." *Géotechnique*, 56(3), 165-183. [doi](https://doi.org/10.1680/geot.2006.56.3.165)
10. Gens and Alonso (2006). "Aznalcóllar dam failure. Part 2: Stability conditions and failure mechanism." *Géotechnique*, 56(3), 185-201. [doi](https://doi.org/10.1680/geot.2006.56.3.185)
11. Kayyal and Wright (1991). *Investigation of Long-Term Strength Properties of Paris and Beaumont Clays in Earth Embankments.* Research Report 1195-2F, Center for Transportation Research, University of Texas at Austin. *Open access*
12. Sevaldson (1956). "The slide in Lodalen, October 6th, 1954." *Géotechnique*, 6(4), 167-182. [doi](https://doi.org/10.1680/geot.1956.6.4.167)
13. El-Ramly, Morgenstern, and Cruden (2006). "Lodalen slide: a probabilistic assessment." *Canadian Geotechnical Journal*, 43(9), 956-968. [doi](https://doi.org/10.1139/t06-050)
14. Skempton and Brown (1961). "A landslide in boulder clay at Selset, Yorkshire." *Géotechnique*, 11(4), 280-293. [doi](https://doi.org/10.1680/geot.1961.11.4.280)
15. Huang, Bulolo, Zhang, and Zhang (2024). "Revisit a landslide in boulder clay at Selset, Yorkshire: insights from probabilistic analysis." *ECSMGE 2024*, 1659-1664. [doi](https://doi.org/10.1201/9781003431749-308), *open access* through issmge.org
16. Mitchell, Seed, and Seed (1990). "Kettleman Hills waste landfill slope failure. I: Liner-system properties." *Journal of Geotechnical Engineering*, 116(4), 647-668. [doi](https://doi.org/10.1061/%28ASCE%290733-9410%281990%29116:4%28647%29)
17. Seed, Mitchell, and Seed (1990). "Kettleman Hills waste landfill slope failure. II: Stability analyses." *Journal of Geotechnical Engineering*, 116(4), 669-690. [doi](https://doi.org/10.1061/%28ASCE%290733-9410%281990%29116:4%28669%29)
18. Gilbert, Wright, and Liedtke (1998). "Uncertainty in back analysis of slopes: Kettleman Hills case history." *Journal of Geotechnical and Geoenvironmental Engineering*, 124(12), 1167-1176. [doi](https://doi.org/10.1061/%28ASCE%291090-0241%281998%29124:12%281167%29)
19. AECOM (2009). *Root Cause Analysis of TVA Kingston Dredge Pond Failure on December 22, 2008.* *Open access* at damfailures.org
20. IPET (2007). *Performance Evaluation of the New Orleans and Southeast Louisiana Hurricane Protection System*, Volume V, *The Performance: Levees and Floodwalls.* U.S. Army Corps of Engineers. *Open access*
21. Duncan, Brandon, Wright, and Vroman (2008). "Stability of I-walls in New Orleans during Hurricane Katrina." *Journal of Geotechnical and Geoenvironmental Engineering*, 134(5), 681-691. [doi](https://doi.org/10.1061/%28ASCE%291090-0241%282008%29134:5%28681%29)
22. Brandon, Wright, and Duncan (2008). "Analysis of the stability of I-walls with gaps between the I-wall and the levee fill." *Journal of Geotechnical and Geoenvironmental Engineering*, 134(5), 692-700. [doi](https://doi.org/10.1061/%28ASCE%291090-0241%282008%29134:5%28692%29)
23. Independent Expert Engineering Investigation and Review Panel (2015). *[Report on Mount Polley Tailings Storage Facility Breach](https://www.mountpolleyreviewpanel.ca/).* Province of British Columbia. *Open access*
24. Seed (1979). "Considerations in the earthquake-resistant design of earth and rockfill dams." *Géotechnique*, 29(3), 215-263. [doi](https://doi.org/10.1680/geot.1979.29.3.215)
25. Castro, Seed, Keller, and Seed (1992). "Steady-state strength analysis of Lower San Fernando Dam slide." *Journal of Geotechnical Engineering*, 118(3), 406-427. [doi](https://doi.org/10.1061/%28ASCE%290733-9410%281992%29118:3%28406%29)
26. Yoo and Jung (2006). "Case history of geosynthetic reinforced segmental retaining wall failure." *Journal of Geotechnical and Geoenvironmental Engineering*, 132(12), 1538-1548. [doi](https://doi.org/10.1061/%28ASCE%291090-0241%282006%29132:12%281538%29)
