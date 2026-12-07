---
permalink: /Research/
title: "Research"
author_profile: true
redirect_from:
  - /md/
  - /Research.html
---

{% include toc %}

Research Goals: 
The overarching goal of my research is to advance sustainable development at the intersection of hydrology, climate science, and agricultural systems. Changing climate and rapid population growth have intensified demands on food and water resources. My work addresses these challenges by developing models, data-driven tools, and management strategies that improve how we understand, predict, and respond to hydroclimatic extremes and agricultural water use.

# RESEARCH THEMES

## Rainfall Extremes & IDF Curves
Projecting future rainfall intensity-duration-frequency (IDF) curves under climate change using artificial neural networks and Bayesian uncertainty quantification, with direct applications to engineering design, stormwater infrastructure, and flood risk management across the Southeast United States.

## Soil Erosion & Land Use
Quantifying mid-century rainfall erosivity under climate change and developing Best Management Practices (BMPs) for hilly watersheds using the process-based [WEPP](https://www.fs.usda.gov/ccrc/tool/watershed-erosion-prediction-project-wepp) soil erosion model across diverse farming systems.

## Hydrological Modeling
Integrating subsurface tile drainage into the [Variable Infiltration Capacity (VIC)](https://vic.readthedocs.io/en/master/Overview/ModelOverview/) land surface model for water and nutrient management in poorly drained agricultural soils; water quality modeling with SWAT; and flood estimation with [HEC-RAS](https://www.hec.usace.army.mil/software/hec-ras/).

## Precision Agriculture & Remote Sensing
UAS-based crop water stress assessment and sensor-driven irrigation management for corn and soybean systems, enabling site-specific decision-making under variable field conditions and changing climate.

# RESEARCH EXPERIENCES

<div style="margin-bottom: 2rem; overflow: hidden;">
  <img align="left" width="210" src="/images/VIC.PNG" style="margin-right: 24px; margin-bottom: 8px; border-radius: 6px;" alt="VIC tile drainage modeling">
  <p>
    <strong>Subsurface Tile Drainage Integration into the Variable Infiltration Capacity (VIC) Model</strong><br>
    Subsurface tile drainage is critical for water and nutrient management in poorly drained agricultural soils, particularly across the U.S. Corn Belt. Uncontrolled nitrogen loss from drained fields is a primary driver of hypoxia in the Gulf of Mexico. This project integrates tile drainage processes into the VIC land surface model at both field and watershed scales, enabling improved simulation of water table dynamics, nutrient transport, and drainage outflow — supporting more informed water and nutrient management decisions under current and future climate conditions.
  </p>
</div>

<div style="margin-bottom: 2rem; overflow: hidden;">
  <img align="left" width="210" src="/images/UAV.jpeg" style="margin-right: 24px; margin-bottom: 8px; border-radius: 6px;" alt="UAS crop monitoring">
  <p>
    <strong>UAS-Based Approaches for Estimating Crop Water Requirements</strong><br>
    According to the 2012 Census of Agriculture, irrigated agriculture in the United States accounts for just 14% of the total cultivated area but contributes 39% of the country's total farm sales. While the yield benefits are not as large, farmers in the Eastern Corn Belt have increasingly used irrigation as a risk-reduction strategy, with irrigated acres in Indiana and Illinois increasing by 22% after the 2012 drought. According to the Fifth National Climate Assessment, summers in the Midwest are expected to become hotter, increasing both heat stress and drought stress in crops. Winter and spring conditions will become increasingly wet, resulting in a need to retain water from the wet spring for use when the crops are heat and drought-stressed. Supplemental irrigation to replace evaporative losses during times of stress can support yield potential. Effective irrigation management requires accurate estimation of crop evapotranspiration, a critical parameter for managing the water balance. Our study utilizes thermal and RGB imagery from Unmanned Aircraft Systems (UAS) of irrigated and non-irrigated corn and soybean plots to estimate crop water stress and evapotranspiration rates.
  </p>
</div>

<div style="clear:both; margin-bottom: 2rem; overflow: hidden;">
  <img align="left" width="210" src="/images/PhD.jpg" style="margin-right: 24px; margin-bottom: 8px; border-radius: 6px;" alt="Climate change and rainfall research">
  <p>
    <strong>Climate Change Implications on Rainfall Characteristics and Erosivity</strong><br>
    This research developed high-temporal-resolution precipitation data by combining in-situ observations with NetCDF climate model outputs. Key contributions include: (1) the <a href="https://github.com/bijoychandraAU/PrecipTDS">PrecipTDS</a> R-package for generating projected 15-minute rainfall from multiple climate models; (2) quantification of projected mid-century rainfall erosivity over the Southeast US; (3) ANN-empowered IDF curves for future climate scenarios; and (4) a Bayesian framework for IDF uncertainty quantification.
  </p>
</div>

<div style="clear:both; margin-bottom: 2rem; overflow: hidden;">
  <img align="left" width="210" src="/images/3.ICAR.jpg" style="margin-right: 24px; margin-bottom: 8px; border-radius: 6px;" alt="Soil erosion and watershed research">
  <p>
    <strong>Runoff, Soil Erosion & Best Management Practices in Hilly Watersheds</strong><br>
    Assessed runoff generation and soil erosion potential across different farming systems in small hilly watersheds under changing climate conditions. Using the process-based WEPP model, Best Management Practices were developed and evaluated for their effectiveness in reducing erosion. Field and laboratory soil textural analyses were conducted to parameterize and validate simulation results across distinct land-use scenarios.
  </p>
</div>

<div style="clear:both; margin-bottom: 2rem; overflow: hidden;">
  <img align="left" width="210" src="/images/5.MTech.png" style="margin-right: 24px; margin-bottom: 8px; border-radius: 6px;" alt="Hydraulic flood modeling research">
  <p>
    <strong>Hydraulic Modeling for Flood Discharge Estimation</strong><br>
    Developed and validated a 1-D unsteady flow model using HEC-RAS for the Chattahoochee (USA) and Godavari (India) rivers to estimate flood discharge using at-site stage information alone — without relying on traditional discharge measurement. Field-measured river cross-sections and daily weather station data were collected and analyzed, contributing to practical approaches for flood estimation in data-scarce environments.
  </p>
</div>

<div style="clear:both;"></div>

# SELECTED PUBLICATIONS

## Peer-reviewed
- **Takhellambam, B. S.**, Srivastava, P., Lamba, J., Zhao, W., Kumar, H., Tian, D., & Molinari, R. (2024). **Artificial neural network-empowered projected future rainfall intensity-duration-frequency curves under changing climate**. *Atmospheric Research, 297*, 107122. [DOI](https://doi.org/10.1016/j.atmosres.2023.107122)

- Kumar, H., Srivastava, P., Lamba, J., Lena, B., Diamantopoulos, E., Ortiz, B., **Takhellambam, B.S.**, Morata, G., Bondesan, L., 2023. **A methodology to optimize site-specific field capacity and irrigation thresholds**. *Agricultural Water Management, 286*, 108385. [DOI](https://doi.org/10.1016/j.agwat.2023.108385)

- Zhao, W., Abhishek, A., **Takhellambam, B.S.**, Zhang, J., Zhao, Y., Kinouchi, T., 2023. **Spatiotemporal variability of current and future sub-daily rainfall in Japan using state-of-the-art high-quality datasets**. *Water Resources Research, 59*, e2022WR03430. [DOI](https://doi.org/10.1029/2022WR034305)

- **Takhellambam, B.S.**, Srivastava, P., Lamba, J., McGehee, R.P., Kumar, H., Tian, D., 2022. **Projected mid-century rainfall erosivity under climate change over the southeastern United States**. *Science of The Total Environment*. 161119. [DOI](https://doi.org/10.1016/j.scitotenv.2022.161119)

- **Takhellambam, B.S.**, Srivastava, P., Lamba, J., McGehee, R.P., Kumar, H., Tian, D., 2022. **Temporal disaggregation of hourly precipitation under changing climate over the Southeast United States**. *Scientific Data, 9*, 11. [DOI](https://doi.org/10.1038/s41597-022-01304-7)

- Kumar, H., Srivastava, P., Lamba, J., Diamantopoulos, E., Ortiz, B., Morata, G., **Takhellambam, B.S.**, Bondesan, L., 2022. **Site-specific irrigation scheduling using one-layer soil hydraulic properties and inverse modeling**. *Agricultural Water Management, 273*, 107877. [DOI](https://doi.org/10.1016/j.agwat.2022.107877)

- Kumar, H., Srivastava, P., Lamba, J., Ortiz, B.V., Way, T.R., Sangha, L., **Takhellambam, B.S.**, Morata, G., Molinari, R., 2022. **Within-field variability in nutrients for site-specific agricultural management in irrigated cornfield**. *Journal of ASABE, 65*, 865–880. [DOI](https://doi.org/10.13031/ja.15042)

- Kumar, H., Srivastava, P., Ortiz, B.V., Morata, G., **Takhellambam, B.S.**, Lamba, J., Bondesan, L., 2021. **Field-scale spatial and temporal soil water variability in irrigated croplands**. *Transactions of the ASABE*, 1277–1294. [DOI](https://doi.org/10.13031/trans.14335)

## Non Peer-reviewed

- Kumar, H., Srivastava, P., Lamba, J., Ortiz, B.V., Lyon, S.W., **Takhellambam, B.S.**, Morata, G., Bondesan, L., 2023. **Integral Approach of Unsupervised Learning and Temporal Stability in Irrigation Management**, in: ASABE Paper No. 2200176. Presented at the Annual International Meeting, ASABE, St. Joseph, MI, p. 1. [DOI](https://elibrary.asabe.org/azdez.asp?JID=5&AID=54325&CID=oma2023&T=1)

- **Takhellambam, B.S.**, Srivastava, P., Lamba, J., McGehee, R.P., Kumar, H., Tian, D., 2022. **Projected rainfall erosivity under climate change in the southeastern United States**, in: ASABE Paper No. 2200176. Presented at the Annual International Meeting, ASABE, St. Joseph, MI, p. 1. [DOI](https://doi.org/10.13031/aim.202200176)

- **Takhellambam, B.S.**, Srivastava, P., Lamba, J., Zhao, W., Kumar, H., Tian, D., 2022. **Assessment of projected change in Intensity-duration-frequency (IDF) curves for Southeastern, United States using Artificial Neural Networks.**, in: ASABE Paper No. 2200175. Presented at the Annual International Meeting, ASABE, St. Joseph, MI, p. 1. [DOI](https://doi.org/10.13031/aim.202200175)

## In Progress/Under Review

- Karki, R., **Takhellambam, B.S.**, Srivastava, P., 2026, **Performance Evaluation of Gridded Climate Data for Capturing Trends and Extremes in Temperature and Precipitation over the Mid-Atlantic Region of US**, *International Journal of Climatology* (Under review).

- **Takhellambam, B.S.**, Srivastava, P., Lamba, Kumar, H., Molinari, R., (2026). **A Bayesian framework for uncertainty quantification of rainfall Intensity–Duration–Frequency (IDF) curves**, *Atmospheric Research* (Under review).

Full publication list → [Google Scholar](https://scholar.google.com/citations?user=I6bZieUAAAAJ&hl=en)

# TOOLS & DATA

- **[PrecipTDS](https://github.com/bijoychandraAU/PrecipTDS)** — R-package for generating projected 15-minute rainfall from CMIP climate model outputs. Available open-source on GitHub.

- **SE US Sub-hourly Precipitation Dataset** — Temporally disaggregated, high-resolution precipitation dataset for the Southeast United States, published open-access in *Scientific Data* (2022). [doi:10.1038/s41597-022-01304-7](https://doi.org/10.1038/s41597-022-01304-7)

- **VIC + Tile Drainage Module** — Extended Variable Infiltration Capacity land surface model with integrated subsurface drainage processes for poorly drained agricultural soils *(in progress)*.

# PROFESSIONAL SERVICE & AFFILIATIONS

<div style="display: flex; flex-wrap: wrap; gap: 40px; margin-top: 20px;">

  <div style="flex: 1; min-width: 300px; line-height: 1.6;">
    <h3 style="border-bottom: 2px solid #eee; padding-bottom: 10px;">Professional Memberships</h3>
    <ul style="list-style-type: none; padding-left: 0;">
      <li><strong>ASABE</strong> | American Society of Agricultural and Biological Engineers</li>
      <li><strong>AGU</strong> | American Geophysical Union</li>
      <li><strong>AWRA</strong> | American Water Resources Association (National & Alabama Sections)</li>
      <li><strong>AABFEIO</strong> | Association of Agricultural, Biological, and Food Engineers of Indian Origin</li>
      <li><strong>ASCE</strong> | American Society of Civil Engineers</li>
    </ul>
  </div>

  <div style="flex: 1; min-width: 300px; line-height: 1.6;">
    <h3 style="border-bottom: 2px solid #eee; padding-bottom: 10px;">Leadership & Outreach</h3>
    <p style="margin-bottom: 8px;"><strong>NRES Ambassador Mentor</strong><br>
    <span style="color: #666;">Purdue University</span></p>
    <ul style="padding-left: 18px;">
      <li>Lead recruitment and mentoring for undergraduate ambassador students.</li>
      <li>Strategize and execute outreach programs for the Natural Resources & Environmental Sciences department.</li>
    </ul>
  </div>

</div>

## Journal Reviewer

*Consistently contributing to the peer-review process for high-impact journals in hydrology, data science, and environmental modeling:*

<div style="font-size: 0.9em; column-count: 2; column-gap: 40px; color: #444;">
  <ul style="margin-top: 0;">
    <li>CATENA</li>
    <li>Scientific Data (Nature Portfolio)</li>
    <li>Science of the Total Environment</li>
    <li>Journal of Hydrology: Regional Studies</li>
    <li>Transactions of the ASABE</li>
    <li>Geoscientific Model Development</li>
    <li>Hydrology and Earth System Sciences</li>
    <li>Agricultural Systems</li>
    <li>Computers and Electronics in Agriculture</li>
    <li>Frontier in Artificial Intelligence</li>
    <li>Modeling Earth Systems and Environment</li>
    <li>International Soil and Water Conservation Research</li>
    <li>Groundwater for Sustainable Development</li>
    <li>Applied Engineering in Agriculture</li>
    <li>Stochastic Env. Research & Risk Assessment</li>
    <li>Atmosfera</li>
    <li>Environmental Modelling and Software</li>
  </ul>
</div>
