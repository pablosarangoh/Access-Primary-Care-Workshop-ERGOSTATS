![Logo](img/ergos--02.png)

# Workshop: Measuring Spatial Accessibility to Health Services for Public Policy Design
## About ERGOSTATS

The [Centro de Investigación Estadística ERGOSTATS](https://www.linkedin.com/in/centro-de-investigaci%C3%B3n-estad%C3%ADstica-ergostats-b4401b282/) is an Ecuadorian organization for promoting and implementing modern teaching practices and statistical data management.

## About the Workshop

This workshop was presented as part of the [15th World Conference of the Regional Science Association International (RSAI 2026)](https://www.regionalscience.org/2026RSAIcongress/index.html), which addressed territorial dynamics and urban challenges.

This repository contains the code and data used as the basis for the final workshop material, which was adapted and presented in the workshop in the file [`taller_accesibilidad_estudiantes_def.qmd`](./quarto/taller_accesibilidad_estudiantes_def.qmd). The workshop focuses on assesing the spatial accessibility to primary health care facilities across the province of Pichincha, Ecuador, under different traffic scenarios. 

The analysis estimates accessibility indices for each census sector (geographical unit of analysis) using the Enhanced Two-Step Floating Catchment Area (E2SFCA) method proposed by Luo and Qi (2009). In this method, accessibility is calculated by summing the weighted physician-to-population ratios of all healthcare facilities reachable from a given census sector.

## Objetives

The main goal of this workshop is to introduce students to the implementation of spatial accessibility analysis using R. 

By the end of the workshop, students will learn how to:

- Configure the HERE Routing API to generate 10, 20, and 30 minute travel-time isochrones (areas reachable within a given travel time) around each primary health care facility.
- Quantify healthcare supply and establish origin–destination relationships by assigning the available medical doctors (general medicine, family medicine, pediatrics, obstetrics and gynecology, dentistry, and internal medicine) to an origin–destination matrix representing travel relationships between census sectors and primary health care facilities.
- Define a travel impedance function to represent how travel time affects the likelihood of accessing a nearby primary health care facility.
- Calculate spatial accessibility indices for each census sector by integrating healthcare supply, population demand, and travel impedance.

## Applicant's role 

The applicant developed the entire Quarto document and implemented the spatial accessibility analysis. This included generating travel-time isochrones, processing the supply and demand spatial data, and calculating the accessibility index for each census sector.

## How to run the code (things to consider) 

Open the Quarto document [`Draft_workshop.qmd`](./quarto/Draft_workshop.qmd). 

The data used in this document includes: 

- Primary health care facilities in Pichincha: [`cs_pichincha_isocronas_input.csv`](./data/csv)
- Census sector [`poblacion_poligonos_pichincha.rds`](./data/rds)
- 10, 20, 30 minute travel-time isochrones: [`isocronas_unidad_salud.gpkg`](./data/gpkg)
- Healthcare supply: [`capacidad_pichincha_parroquias.csv`](./data/csv) 

## References 

Luo, W., & Qi, Y. (2009). An enhanced two-step floating catchment area (E2SFCA) method for measuring spatial accessibility to primary care physicians. Health & place, 15(4), 1100-1107. https://doi.org/10.1016/j.healthplace.2009.06.002
