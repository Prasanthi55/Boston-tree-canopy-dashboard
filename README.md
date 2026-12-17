# Boston Tree Canopy and Urban Heat Dashboard

## Project Overview

This individual data analytics project explores the relationship between urban tree canopy coverage, impervious surfaces, canopy change, and modeled afternoon heat exposure across Boston, Massachusetts.

The project uses 682 geographic hexagons to compare environmental conditions and identify areas that may benefit from further investigation, tree canopy protection, or urban greening initiatives.

An interactive dashboard allows users to explore canopy coverage, modeled heat measurements, land-cover characteristics, and preliminary screening categories.

## Live Interactive Dashboard

Explore the Boston Tree Canopy and Urban Heat Analysis Dashboard:

**[Click Here to View the Live Dashboard](https://prasanthi55.github.io/Boston-tree-canopy-dashboard/)**

The dashboard provides interactive charts, canopy coverage comparisons, modeled heat analysis, environmental screening categories, and hexagon-level data exploration.

## Project Objectives

- Analyze changes in Boston's tree canopy between 2014–2019 and 2019–2024.
- Explore the relationship between tree canopy, impervious surfaces, and modeled afternoon temperature.
- Identify geographic hexagons with potentially concerning environmental conditions.
- Visualize results through interactive charts, filters, and a searchable data table.
- Support exploratory urban forestry and climate resilience planning.

## Data Sources

**1. Boston Tree Canopy Change Assessment — City of Boston**

Source: https://data.boston.gov/dataset/tree-canopy-change-assessment

Datasets:
- Tree canopy and land-cover data, 2014–2019
- Tree canopy and land-cover data, 2019–2024

These datasets provide canopy coverage, canopy gain and loss, impervious-surface measurements, and geographic hexagon information.

**2. Boston Heat Resilience Study — City of Boston**

Source: https://www.boston.gov/departments/climate-resilience/heat-resilience-solutions-boston

The project's merged analysis dataset includes modeled heat-related fields. The dashboard uses `Mean_p2_T_` as its afternoon temperature field. Temperature units and the exact field definition should be verified against the original dataset documentation.

## Data Preparation

The datasets were processed in Python using Jupyter Notebook.

The workflow included:
1. Loading and inspecting the original datasets.
2. Checking missing values, duplicates, and field types.
3. Standardizing geographic hexagon identifiers.
4. Combining canopy and heat-related attributes using the common hexagon ID.
5. Reviewing canopy, impervious-surface, and modeled temperature fields.
6. Performing exploratory data analysis and developing interactive visualizations.

The combined analysis covers 682 hexagons.

## Dashboard Features

- Interactive data visualizations
- Tree canopy and impervious-surface comparisons
- Modeled afternoon heat exploration
- Hexagon-level data table
- Search, sorting, and filtering
- Preliminary environmental concern categories
- Color-accessible visual design

Screening categories are exploratory indicators developed for this project, not official City of Boston classifications.

## Tools and Technologies

- Python
- Pandas and NumPy
- GeoPandas
- Matplotlib
- Jupyter Notebook
- HTML, CSS, and JavaScript
- GitHub Pages

## Project Files

- `index.html` — Interactive dashboard
- `merged_hex19_verified.csv` — Combined analysis dataset, once uploaded
- `README.md` — Project documentation

## Limitations

The dashboard presents exploratory associations, not proof that tree canopy changes cause particular temperature outcomes. Modeled heat values should be interpreted according to their source documentation. The dashboard does not include a geographic boundary map because the uploaded CSV does not contain usable geometry.

