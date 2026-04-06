# WUI Parcel-Level Wildfire Risk & Loss Analysis — Boulder County, CO

**Tools:** ArcGIS Pro, ArcGIS ModelBuilder, Python, Google Earth Engine  
**Study Area:** Boulder County, Colorado  
**Year:** 2025

---

## Overview

An extension of the Colorado Front Range wildfire vulnerability model into a parcel-level risk and economic loss pipeline. This project joins ML-derived burn probability scores to individual building footprints and parcel boundaries in Boulder County — producing per-parcel wildfire risk classifications at a scale that does not exist in standard wildfire risk products.

---

## Methods

**Data Sources**
- ML-derived wildfire vulnerability raster (from [wildfire-vulnerability-model](https://github.com/KaiSkowlund/wildfire-vulnerability-model))
- Boulder County building footprints and parcel boundaries
- MTBS burn history
- NLCD (National Land Cover Database) land cover
- WUI (Wildland-Urban Interface) boundary
- Boulder County road network
- Boulder County assessed appraisal values

**Workflow (ArcGIS Pro / ModelBuilder)**
1. Zonal statistics to summarize ML vulnerability scores per parcel
2. Integrate MTBS burn history, NLCD land cover, and WUI boundary to enrich parcel attributes
3. Classify parcels into risk tiers based on combined vulnerability and contextual factors
4. Join assessed appraisal values to calculate potential economic loss per parcel

**Output**  
A parcel-level dataset with:
- ML-derived vulnerability score per parcel
- Risk tier classification (low / moderate / high / very high)
- Estimated economic loss exposure based on assessed value

---

## Key Findings

- The parcel-level pipeline translates continuous ML burn probability into actionable risk tiers for individual properties — a resolution not available in standard products like FSim or the USFS Wildfire Hazard Potential layer
- Joining appraisal values to risk tiers enables prioritization by economic exposure, supporting land managers and emergency planners in resource allocation decisions
- WUI parcels in the western Boulder County foothills carry disproportionately high combined risk scores and economic exposure

---

## Notes

This project was completed as part of GIS: Project Management at CU Boulder. The ArcGIS ModelBuilder workflow and final map products are available upon request.
