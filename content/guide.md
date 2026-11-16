---
title: "User Guide & Application Use Cases"
description: "Step-by-step workflows and scenario guides for exploring the Belize EcoDynamics Explorer and Belize Ecosystem Atlas."
date: 2026-11-16
url: "/ecodynamics-guide/"
draft: false
---

# 📖 Belize EcoDynamics Explorer: User Guide & Scenario Tutorials

Welcome to the official user guide for the **Belize EcoDynamics Explorer**—the interactive companion app to **The Belize Ecosystem Atlas**. 

This guide outlines three real-world scenarios demonstrating how researchers, conservation managers, and policy-makers can leverage the tool's 12-year time series (2015–2026), split-panel change detection, and single-pixel historical trajectories.

---

## 💬 Have Feedback or Feature Requests?
We are actively refining this open-access tool to support conservation and decision-making across Belize. If you encountered a bug, have suggestions for new features, or want to share how you're using the data, please let us know!

👉 **[Submit Feedback & Feature Requests via Google Form](https://forms.gle/YOUR_GOOGLE_FORM_ID_HERE)**

---

## Scenario A: Coastal Mangrove & Littoral Forest Loss Assessment
**Target Users:** Coastal Zone Management Authority & Institute (CZMAI), Coastal Conservation NGOs.  
**Objective:** Evaluate coastal development, mangrove loss, and littoral forest conversion along vulnerable coastlines (e.g., Placencia Peninsula, Ambergris Caye) between 2017 and 2026.

### Empirical Context:
*Our model reveals that between 2017 and 2026, **1 in 110 coastal forests** in Belize were converted to human-use areas.*

### Step-by-Step Workflow:
1. **Inspect Baseline Coverage:** In the left sidebar, open the **Highlight Ecosystem** dropdown and select `Mangrove & Littoral Forest (Combined)`. The base map will highlight coastal canopy corridors in solid neon yellow.
2. **Configure Change Detection:** On the right-hand **Ecosystem Change Detection** panel:
   * Set **Select Baseline Year (A)** to `2017`.
   * Set **Select Comparison Year (B)** to `2026`.
   * Set **Target Ecosystem for Dynamics** to `Mangrove & Littoral Forest (Combined)`.
3. **Execute Transition Algebra:** Click **Run Comparison**. The central window will split into a interactive **Swipe Map**:
   * **Left Panel:** Displays the 2017 baseline map.
   * **Right Panel:** Displays the 2026 comparison map overlaid with **Loss (Red)** and **Gain (Green)**.
4. **Visual & Quantitative Inspection:**
   * Drag the central vertical swipe bar left and right across Placencia or Ambergris Caye to visually compare the canopy boundaries.
   * Review the **Dynamics Assessment Summary** column chart in the right sidebar for total hectares lost vs. gained.
5. **Inspect Historical Pixel Trajectory:**
   * Click directly on a red (Loss) pixel along the coast.
   * Review the **Historical Pixel Timeline** line graph in the left sidebar to trace the exact calendar year the pixel converted from Mangrove/Littoral Forest to Urban or Agricultural Use.

---

## Scenario B: Agricultural Expansion & Deforestation Tracking
**Target Users:** Forest Department, Agricultural Extension Officers, Land Use Planners.  
**Objective:** Track agricultural encroachment into lowland broad-leaved moist forests and savannas in the Cayo and Orange Walk Districts.

### Empirical Context:
*Our framework indicates that between 2017 and 2026, **1 in 280 inland forests** were converted to agricultural or human-use landscapes.*

### Step-by-Step Workflow:
1. **Target Agriculture:** On the right-hand **Ecosystem Change Detection** sidebar:
   * Set **Baseline Year (A)** to `2015` and **Comparison Year (B)** to `2026`.
   * Set **Target Ecosystem** to `Agricultural Uses`.
2. **Run Comparison:** Click **Run Comparison**. The right side of the split map will highlight all newly expanded agricultural areas in **Neon Green**.
3. **Analyze Transition Summaries:** Review the column chart in the right panel to quantify total agricultural expansion in hectares across Belize over the 11-year window.
4. **Verify Land-Use History:** Click an expanded agricultural patch to generate a **Single-Pixel Trajectory Over Time** line graph, observing the multi-year transition from `Lowland broad-leaved moist forest` $\rightarrow$ `Agricultural uses`.

---

## Scenario C: Marine Protected Area (MPA) & Reef Stability Verification
**Target Users:** Marine Biologists, Fisheries Officers, Marine Reserve Managers.  
**Objective:** Confirm structural stability and rule-out temporal classification noise across shallow coral reefs and seagrass beds (e.g., Turneffe Atoll, Glover's Reef).

### Step-by-Step Workflow:
1. **Isolate Marine Systems:** In the left sidebar's **Highlight Ecosystem** dropdown, select `Coral Reef` or `Seagrass`.
2. **Verify Anti-Popping Filter:** Click any point along the barrier reef crest or inner lagoon seagrass beds.
3. **Inspect Multi-Year Stability:** Examine the Y-axis line chart in the **Historical Pixel Timeline** panel. Confirm that the pixel remains locked as `Coral Reef` or `Seagrass` across all 12 years (2015–2026) without temporary "flickering" into `Open Sea`.

---

## 📄 Documenting Your Findings: Generating a Session Report
When you finish analyzing a region or running a change comparison:
1. Click the **📄 Generate Session Report** button at the bottom of the left sidebar.
2. An executive summary modal will pop up displaying active map settings, year comparisons, calculated hectares, and a timestamped log of all clicked coordinates.
3. You can screenshot or copy-paste this report directly into official reports, academic papers, or policy briefs!

---

## 🔗 Quick Links
* 🌍 [Launch the Belize EcoDynamics Explorer App](https://mirakf.users.earthengine.app/view/belize-ecodynamics)
* 📥 [Download Raw GeoTIFF Rasters & Shapefiles](https://mirakf.github.io/belize-ecosystem-atlas/)
* 💬 [Submit App Feedback & Usability Requests](https://forms.gle/YOUR_GOOGLE_FORM_ID_HERE)