---
title: "The Belize Ecodynamics Explorer"
layout: "single"
url: "/belize-ecodynamics-explorer"
summary: "An annually updatable open ecosystem mapping framework for Belize"
---

## An Annually Updatable Open Ecosystem Mapping Framework

Belize holds some of the most biodiverse and ecologically critical 
landscapes in the Western Hemisphere — spanning submontane pine forests, 
lowland wetlands, mangrove coastlines, seagrass meadows, and coral reefs. 
The Belize Ecosystem Atlas is a reproducible, annually updatable scientific 
framework for mapping and monitoring all of them, from ridge to reef, 
across more than a decade of environmental change.

<div style="display:flex; gap:20px; margin:30px 0; flex-wrap:wrap;">

  <div style="background:#f0f7f0; border-radius:8px; padding:20px 30px; 
  text-align:center; flex:1; min-width:120px;">
    <div style="font-size:2em; font-weight:bold; color:#2d6a4f;">11</div>
    <div style="font-size:0.9em;">Years Mapped</div>
  </div>

  <div style="background:#f0f7f0; border-radius:8px; padding:20px 30px; 
  text-align:center; flex:1; min-width:120px;">
    <div style="font-size:2em; font-weight:bold; color:#2d6a4f;">27</div>
    <div style="font-size:0.9em;">Ecosystem Types</div>
  </div>

  <div style="background:#f0f7f0; border-radius:8px; padding:20px 30px; 
  text-align:center; flex:1; min-width:120px;">
    <div style="font-size:2em; font-weight:bold; color:#2d6a4f;">87%</div>
    <div style="font-size:0.9em;">Classification Accuracy</div>
  </div>

  <div style="background:#f0f7f0; border-radius:8px; padding:20px 30px; 
  text-align:center; flex:1; min-width:120px;">
    <div style="font-size:2em; font-weight:bold; color:#2d6a4f;">Open</div>
    <div style="font-size:0.9em;">Access & Reproducible</div>
  </div>

</div>

---

## 🌍 Explore the Data Interactively

The **Belize EcoDynamics Explorer** web application is the interactive companion to the 
Belize Ecosystem Atlas. It lets you explore all 26 ecosystem types across 
the full 2015–2026 time series directly in your browser — toggle between 
years, zoom into specific regions, and visualize how Belize's landscapes 
have shifted over more than a decade.

<div style="text-align:center; margin:30px 0;">
  <a href="https://ee-mirakf-s25.projects.earthengine.app/view/belize-ecodynamics-explorer" 
  style="background:#2d6a4f; color:white; padding:14px 32px; 
  border-radius:6px; text-decoration:none; font-size:1.1em; 
  font-weight:bold;">🌍 Launch Belize EcoDynamics Explorer</a>
</div>

*Belize EcoDynamics Explorer runs entirely in your browser via Google Earth Engine — 
no download or installation required.*

---

<img src="/gee_preview.png" alt="Belize EcoDynamics Explorer Preview">

---


## 🗺️ Why This Atlas Needed to Exist

Belize has experienced accelerating urbanization, agricultural expansion, 
and climate-driven environmental change over the past decade. Yet the 
country's most recent ecosystem map dated to 2017 — nearly a decade 
behind the pace of change on the ground. Field-based mapping is too slow 
and too costly to keep up, leaving policymakers, conservation 
organizations, and Belizean communities without current data for the 
decisions that matter most.

The Belize Ecosystem Atlas was built to close that gap. Using satellite 
remote sensing, Google Earth Engine, and machine learning, we developed 
a reproducible framework that can be updated annually as new data become 
available — providing a low-cost, high-accuracy alternative to traditional 
field inventories. All outputs are openly available for download, giving 
Belizean agencies, researchers, and conservation organizations direct 
access to current ecosystem data. This framework is also designed as a 
transferable template for other tropical countries facing similar 
mapping gaps.

---

## 🔭 What Is Coming Next

The Belize Ecosystem Atlas is a living scientific resource. The next 
major update will add **ecosystem service layers** to the existing 
framework, allowing users to explore not just where ecosystems are, 
but what they provide to people and communities — from carbon storage 
and coastal protection to biodiversity support and water regulation.

Planned additions include:

- 🌿 **Carbon Storage & Sequestration**
- 🌊 **Coastal Protection & Wave Attenuation**
- 💧 **Water Quality Regulation**
- 🐦 **Biodiversity & Habitat Quality**
- 🏙️ **Nature-Based Solutions Planning Layers**

If you are a researcher, conservation organization, or government agency 
interested in collaborating on or contributing to these layers,
[get in touch](mailto:mirakf@bu.edu)!

---

## 📥 Access the Data

All ecosystem maps are freely available for research, conservation 
planning, and policy use. To help us track data usage and ensure 
proper citation, please submit a short data request form.

**You will receive download links via email within 48 hours.**

<a href="/data-request.html" 
style="background:#2d6a4f; color:white; padding:14px 32px; 
border-radius:6px; text-decoration:none; font-size:1.1em; 
font-weight:bold;">📥 Request Data Access</a>

### Available Data

All years are available in the following formats:
**GeoTIFF (Raster) · Shapefile · KMZ · High Quality PDF · GeoJSON**

| Year |
|------|
| 2026 |
| 2025 |
| 2024 |
| 2023 |
| 2022 |
| 2021 |
| 2020 |
| 2019 |
| 2018 |
| 2017 |
| 2016 |
| 2015 |

---

<div style="background:#fef9e7; border-left:4px solid #f4a100; 
padding:15px 20px; margin:20px 0; border-radius:4px;">
📝 <strong>Suggested Citation</strong><br><br>
Kelly-Fair, M., Gopal, S., & Koch, M. (<em>in prep</em>). 
The Belize Ecosystem Atlas: An annually updatable open ecosystem 
mapping framework for Belize, 2015–2026. Boston University.
<br><br>
<em>A Zenodo DOI for this dataset is forthcoming. 
Check back for an updated citation.</em>
</div>

---

## ⚙️ How It Was Built

### The Challenge of Ecosystem Mapping at Scale

Mapping 27 distinct ecosystem types across an entire country — from 
coral reefs and seagrass beds to submontane pine forests and mangrove 
littorals — is not a problem you can solve by hand. The taxonomic depth 
of the classification, the geographic scale of the study area, and the 
requirement for annual reproducibility demanded a machine learning 
approach grounded in the best available remote sensing data.

### Variable Selection and Modeling

From an initial pool of **290 GIS-derived and remotely sensed variables**, 
we applied a variable importance function within an 
**eXtreme Gradient Boosting (XGBoost)** model — implemented in the 
R `caret` package — to identify the ten most informative predictors 
for ecosystem classification:

- 🏔️ Slope and elevation
- 👥 Human population count
- 🌧️ Precipitation
- 🌊 Bathymetry
- 🗺️ Two prior Belize ecosystem maps
- 📡 Sentinel-1 Synthetic Aperture Radar (SAR) incidence angle
- 🌡️ Landsat-8 thermal infrared (Band 10)
- 🌿 Gray-Level Co-occurrence Matrix (GLCM) texture measure
  derived from Landsat-8 Band 5

The full classification was implemented in **Google Earth Engine**, 
achieving an overall accuracy of **82.0%**, rising to **87.3%** after 
post-classification refinements. The complete codebase is openly 
available on [GitHub](https://github.com/yourusername) so that other 
researchers and tropical countries facing similar mapping gaps can 
adapt this framework for their own contexts.

---

## 🌿 Ground Truth: Boots on the Ground

Numbers and algorithms only go so far. In February 2026, a team from 
Boston University joined forces with 
[Wild Earth Allies](https://wildearthallies.org/) to ground-truth the 
Atlas classification across Central Belize — hiking into submontane 
forests, wading through mangroves, and confirming ecosystem boundaries 
with some of the most experienced botanists and ecologists working in 
Belize today.

Using a stratified random sampling design, the team confirmed **12 
distinct forest types** across both lowland and submontane environments, 
including mangrove, littoral, scrub, moist, pine, and wet forests. 
The validation data from this expedition directly informed the 
post-classification adjustments that pushed overall accuracy to 87.3%.

---

*📸 Field photo placeholder — add your Belize fieldwork photo here*

---

## 🔗 Connect & Learn More

- 📄 Read the peer-reviewed methodology: 
  *[Dissertation Chapter 1 — in prep](#)*
- 💻 Explore the full codebase on 
  [GitHub](https://github.com/yourusername)
- 🌍 Explore the data interactively on 
  [Belize EcoDynamics Explorer](https://ee-mirakf-s25.projects.earthengine.app/view/belize-ecosystems)
- 📬 Questions, collaborations, or data requests: 
  [mirakf@bu.edu](mailto:mirakf@bu.edu)