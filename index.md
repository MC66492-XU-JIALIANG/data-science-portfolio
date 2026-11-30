# Xu Jialiang | Data Science Portfolio

## About me
I am Xu Jialiang, a CISC7204 student developing skills in Python, data analysis, visualization and reproducible project documentation.

## Technical skills
Python, Jupyter notebooks, data cleaning, exploratory analysis, data visualization, Markdown, Git and GitHub.

## Featured team project: Macao visitor arrivals and hotel performance

**Research question:** How did Macao's visitor arrivals and hotel occupancy change from 2019 to September 2026, and how were overnight visits related to occupancy?

### Project overview

Team 04 examined how Macao's tourism recovered after the disruption of 2020–2022. Using monthly statistics from Macao's Statistics and Census Service (DSEC), the project compares visitor arrivals and hotel occupancy across periods and examines the relationship between overnight visitors and occupancy. The project covers January 2019 to September 2026.

### Key findings reported by the team

- Average monthly visitor arrivals fell from **3.28 million in 2019** to **0.54 million in 2020–2022**, then reached **3.01 million in the recovery period (2023–September 2026)**.
- The project reports a strong association between monthly overnight visitor volume and hotel occupancy (**Pearson r = 0.960**, 93 months). This association does not establish causation.

![Comparison of visitor arrivals and hotel occupancy across periods](images/macao-periods.png)

The figure compares average visitor arrivals and hotel occupancy across periods; the sample sizes and units are shown in the chart.

![Overnight visitors and hotel occupancy scatterplot](images/macao-occupancy.png)

**Limitations:** The analysis is descriptive, uses monthly aggregates, and cannot establish causal relationships. The repository is a frozen project archive: the original DSEC workbooks and required analysis pipeline are missing, so the full analysis cannot currently be reproduced from the repository. The reported findings have not been independently recalculated from the raw data.

**Status:** Completed team project, covering January 2019 to September 2026.

[View the Team 04 project repository](https://github.com/MC66492-XU-JIALIANG/cisc7204-Class_G-Team_04-FinalProjectArchive)

A supplementary analysis reproduces the monthly arrivals and overall occupancy comparisons from a public-data snapshot: [View the code, data and charts](https://github.com/MC66492-XU-JIALIANG/cisc7204-Class_G-Team_04-FinalProjectArchive/tree/main/independent_reproduction). It is newly written and does not reproduce the original overnight-visitor correlation.

## Independent project: World Bank indicators

**Research question:** How did GDP per capita and population change in China, Japan, the United Kingdom and the United States from 2000 to 2024?

![GDP per capita in current US dollars for four countries from 2000 to 2024](images/world-bank-gdp.png)

In the included World Bank snapshot, US GDP per capita increased from approximately $36,330 in 2000 to $86,170 in 2024, while China increased from $969 to $13,293. Japan's value was higher than the US in 2000. These values are in current US dollars, so inflation and exchange-rate changes limit comparisons over time.

**Approach and status:** Completed descriptive analysis using Python and Pillow. The repository includes a data snapshot, two charts, dependencies and instructions tested in a clean environment. [View the reproducible project](https://github.com/MC66492-XU-JIALIANG/data-science-project).

## Coursework
- [Assignment 01](https://github.com/MC66492-XU-JIALIANG/CISC7204-MC664925-2026GitHub)
- [Assignment 02](https://github.com/MC66492-XU-JIALIANG/CISC7204-Assignment-02-MC664925)
