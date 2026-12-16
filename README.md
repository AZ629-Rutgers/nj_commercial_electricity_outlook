New Jersey Commercial & Industrial Electricity PSEG Outlook
An Interactive Municipal-Level Geospatial Analysis | 2023
Project Overview
This project presents an interactive geospatial analysis of commercial and industrial (C&I) electricity consumption across New Jersey municipalities listing Public Service Electric and Gas (PSE&G) as their electricity provider.

Using municipal-level electricity consumption data from the New Jersey Department of Environmental Protection (NJDEP), the project explores the spatial distribution of commercial and industrial electricity consumption relative to total municipal electricity use.

The interactive webmap was developed using Python, GeoPandas, and Folium and is hosted through GitHub Pages.

Project Objectives
Examine spatial patterns of commercial and industrial electricity consumption across New Jersey municipalities.

Identify municipalities with a relatively high commercial and industrial electricity share.

Demonstrate the application of spatial data processing, normalization, and interactive geospatial visualization.

Develop an accessible web-based mapping tool for exploring municipal electricity consumption patterns.

Data Source
Source: New Jersey Department of Environmental Protection (NJDEP)

Dataset: Municipal Energy Use in New Jersey

Data Year: 2023

Geographic Coverage: 187 municipalities listing PSE&G as their electricity provider, following data cleaning.

Methodology
Import municipal electricity consumption and spatial boundary data using GeoPandas.

Filter the dataset to municipalities listing PSE&G as their electricity provider.

Remove records containing invalid electricity consumption values.

Calculate commercial and industrial electricity consumption as a percentage of total municipal electricity consumption.

Generate an interactive choropleth map using Folium.

Incorporate municipal tooltips, state boundaries, zoom-dependent labels, and interactive layer controls.

Export the map as an HTML file and publish it through GitHub Pages.

The normalized indicator is calculated as:

C&I Electricity Share (%) = (Commercial and Industrial Electricity Consumption / Total Electricity Consumption) × 100

Interactive Map Features
Interactive municipal-level choropleth visualization

Five standardized percentage classes ranging from 0% to 100%

New Jersey state boundary

Esri Light Gray basemap

Zoom-dependent municipality labels

Interactive municipality highlighting

Hover information displaying municipal electricity consumption statistics

Interactive layer controls

Zooming and panning capabilities

Key Findings
The analysis reveals spatial variation in commercial and industrial electricity consumption shares across the selected municipalities.

Municipalities such as Teterboro, Carlstadt, Secaucus, and East Rutherford exhibit particularly high commercial and industrial electricity shares, reflecting the importance of commercial and industrial electricity demand within their local consumption profiles.

Several municipalities with high commercial and industrial electricity shares are concentrated in northern New Jersey.

Applications
This interactive visualization can support exploratory analysis related to:

Commercial energy efficiency programs

Utility demand-side management

Municipal energy planning

Commercial and industrial customer outreach

Spatial energy consumption analysis

Tools and Technologies
Python

Pandas

GeoPandas

Folium

GeoJSON

Jupyter Notebook

HTML

GitHub Pages

Esri Basemaps

Limitations
The analysis represents municipalities listing PSE&G as their electricity provider in the source dataset and does not necessarily represent the utility's complete or exclusive service territory.

The calculated percentage represents the relative share of commercial and industrial electricity consumption, rather than absolute electricity demand, energy intensity, or energy efficiency performance.

Interactive Webmap
Explore the Interactive Electricity Atlas

Author
Adnan Zia

Master of Science in Public Informatics

Edward J. Bloustein School of Planning and Public Policy

Rutgers University

Course: Command-Line GIS

Project: Project 8 – Create and Host a Simple Webmap
