# Deer Creek Watershed Storm-Pulse Analysis

This project analyzes the largest complete precipitation event in the 209-square-mile Deer Creek Watershed near Lassen, California.

The project combines ArcGIS Pro and RStudio to analyze:

- Observed precipitation
- Observed discharge
- Effective precipitation
- Synthetic stream-network structure
- Strahler stream order
- Length-based storm-pulse routing
- Synchronized storm animation

## Main Results

- Storm period: January 3–17, 1995
- Total precipitation: 294.64 mm
- Maximum hourly precipitation: 12.7 mm/hr
- Peak observed discharge: 377.322 m³/s
- Rainfall-to-discharge lag: 13 hours
- Network reaches: 106,647
- Strahler orders: 1–8
- Maximum cumulative travel time: 11 hours

## Reproduction

The report was created using RStudio and Quarto. Render `index.qmd` to create `index.html`.

The network was prepared in ArcGIS Pro. The storm event, effective precipitation, routing table, figures, and animation were created in R.

## Limitations

The model visualizes a one-dimensional routed storm pulse. It does not represent measured velocity, reach-scale discharge, flood depth, or two-dimensional inundation.
