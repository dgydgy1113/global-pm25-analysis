# global-pm25-analysis
Global PM2.5 Exposure Analysis
An exploratory data analysis project investigating how fine particulate air pollution varies across countries, how exposure changed over time, and how it differs across national income groups.

Completed as a five-person group project for FRST 232 at the University of British Columbia (UBC) in November 2026.
Project Overview
PM2.5 refers to airborne particles with a diameter of 2.5 micrometres or less. The project examines annual, population-weighted PM2.5 exposure (µg/m³) using country-level data covering 1998–2024.

Our analysis focused on three questions:
- Which countries experienced the largest increases in PM2.5 exposure between 1999 and 2024?
- How have exposure levels changed across countries over time?
- How does PM2.5 exposure differ between countries of different income groups?
My Contributions — Dogyun Yoon
- Coordinated the team's workflow, divided responsibilities among group members, and helped organize the final presentation.
- Developed the methodology slides and explained the data loading, filtering, and country-level comparison process.
- Produced the first two analytical figures, visualizing absolute and percentage changes in PM2.5 exposure among the ten countries with the largest absolute increases.
- Presented the methodology and interpreted the results of these figures.
The remaining analyses, visualizations, and presentation sections were collaborative group work.
Technologies
- R — data processing and statistical analysis
- tidyverse / dplyr — filtering, transformation, aggregation, and dataset joins
- ggplot2 — static data visualizations
- Plotly — interactive time-series visualization and geographic mapping
- Quarto / RevealJS — interactive HTML presentation
- RStudio / Posit — development environment
Dataset and Methodology
The main dataset contains 6,912 observations and four variables, covering 1998–2024. It was obtained from Our World in Data and is based on SatPM estimates from the Atmospheric Composition Analysis Group.

The project workflow included:
1. Importing the PM2.5 dataset into R and filtering out regional and global aggregates for country-level comparisons.
2. Selecting countries with available observations for both 1999 and 2024.
3. Calculating absolute and percentage changes in exposure, then ranking countries by absolute increase.
4. Visualizing the ten largest absolute increases using bar charts, including a comparison of their relative increases.
5. Exploring long-term country trends using an interactive line chart and world map.
6. Joining PM2.5 observations with World Bank income classifications and comparing exposure distributions and trends across income groups.
Key Findings
- Bangladesh experienced the largest absolute increase in PM2.5 exposure in the 1999–2024 comparison (approximately 20 µg/m³).
- Among the ten countries selected by absolute increase, Uganda and Gabon had the largest relative increases, at approximately 96% and 95%, respectively.
- Most countries in this top-ten group were located in sub-Saharan Africa or South Asia.
- The income-group analysis showed generally higher exposure among low- and lower-middle-income countries than among high-income countries.
These findings describe observed patterns, not causal relationships. National averages can obscure local differences, satellite-based estimates have measurement limitations, and the dataset does not distinguish individual pollution sources.
View the Project
[Download the interactive group presentation](./frst232_groupproject_group9.html) and open the HTML file in a web browser to explore the slides, charts, and interactive visualizations.

The HTML presentation is the rendered project deliverable. It includes code excerpts for selected analyses; reproducing the full analysis requires the original R/Quarto source files and input datasets.
Data Sources
- Our World in Data — Exposure to Outdoor Air Pollution
- SatPM — Atmospheric Composition Analysis Group
- World Bank — Country and Lending Groups
Data accessed November 16, 2026. The original presentation notes that third-party data licensing terms apply; consult the original providers before redistributing raw data.
Team and Acknowledgements
Alex Nguyen, Dogyun Yoon, Richard Tang, Leo Yuan, and Alex Harris.

This project was completed for FRST 232 at UBC, taught by Dr. Harrison Seely. AI tools were used to refine wording and format code, as disclosed in the original presentation; figures were checked for introduced errors.
