# Workshop: Accessibility to Primary Health Care in Pichincha, Ecuador

## About the Workshop

This repository contains the code and data used to calculate the spatial accessibility to primary health care facilities across the province of Pichincha, Ecuador, under different traffic scenarios.

The analysis estimates accessibility indices for each census sector (the geographical unit of analysis) using the Enhanced Two-Step Floating Catchment Area (E2SFCA) method proposed by Luo and Qi (2009). In this approach, accessibility is calculated by summing the weighted physician-to-population ratios of all healthcare facilities reachable from a given census sector.

## Objetives

The main goal of this workshop is to introduce students to the implementation of spatial accessibility analysis using GIS tools in R. 

By the end of the workshop, students will learn how to:

- Configure the HERE Routing API to generate 10, 20, and 30-minute travel-time isochrones (areas reachable within a given travel time) around each primary health care facility.
- Quantify healthcare supply and establish origin–destination relationships by assigning the available medical doctors (general medicine, family medicine, pediatrics, obstetrics and gynecology, dentistry, and internal medicine) to an origin–destination matrix representing travel relationships between census sectors and primary health care facilities.
- Define a travel impedance function to represent how travel time affects the likelihood of accessing a nearby primary health care facility.
- Calculate spatial accessibility indices for each census sector by integrating healthcare supply, population demand, and travel impedance.

## Applicant's role 

The applicant developed the entire Quarto document and implemented the spatial accessibility analysis. This included generating travel-time isochrones, processing the supply and demand spatial data, and calculating the accessibility index for each census sector.

The resulting document served as the basis for the final workshop material, which was adapted and presented in the file [`taller_accesibilidad_estudiantes_def (1).qmd`](./taller_accesibilidad_estudiantes_def%20(1).qmd)

## How to run the code (things to consider) 


## References 

Luo, W., & Qi, Y. (2009). An enhanced two-step floating catchment area (E2SFCA) method for measuring spatial accessibility to primary care physicians. Health & place, 15(4), 1100-1107. https://doi.org/10.1016/j.healthplace.2009.06.002
