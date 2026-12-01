# Global Earthquakes and Tsunami Risk: A Geovisualization

Where do tsunami-generating earthquakes happen, and which measurements hint at them? A visual analysis of 782 large earthquakes (2001-2022) in relation to tectonic plate boundaries, with colour-blind-safe design choices.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/GeoPandas-139C5A?logo=pandas&logoColor=white" alt="GeoPandas">
  <img src="https://img.shields.io/badge/Matplotlib-11557C" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-4C72B0" alt="Seaborn">
  <img src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

<p align="center">
  <img src="pics/earthquake_pacific_colorblind.png" width="95%" alt="Global earthquakes and plate boundaries on a Pacific-centred Robinson map. Black triangles mark tsunami events.">
</p>

Course project for data visualization (HS25). You can read the full write-up in the [project report (PDF)](gdv_project_report.pdf). The code that produces every figure is in [`Visualization.ipynb`](Visualization.ipynb).

## Key findings

- **The strongest correlations are data artefacts.** `Year` (ρ = +0.66), `nst` (−0.61) and `dmin` (+0.61) reflect a source change in 2013: the tsunami label is 0 for all 364 events before 2013, and the fields `nst` and `dmin` switch which one is zero-coded at the same time. Within 2013–2022 these correlations vanish (|ρ| < 0.1).
- **After correcting for this, magnitude and location carry the signal.** Within 2013–2022 the tsunami share rises with magnitude (ρ = +0.17, 68 % to over 80 %), drops for very deep events (> 300 km: 53 %), and is clearly higher offshore (79 %) than onshore (55 %).
- **Distance to the coast and to subduction zones matters, the boundary type alone does not.** Tsunami events lie closer to convergent boundaries (median 102 km vs 175 km), but the share is similar for all three nearest-boundary types, because almost all large earthquakes occur near convergent boundaries.
- **High model scores on the full data are leakage.** A year-grouped cross-validated classifier reaches AUC 0.96 with `Year`, but only 0.67 with seismic measurements and 0.83 with physics and geography on the clean 2013–2022 subset.
- **Design choices were verified, not assumed.** The Okabe-Ito palette is simulated for colour-vision deficiency (clearly better for deuteranopia and protanopia, weaker for tritanopia, insufficient in greyscale alone), and the tsunami label is encoded redundantly by shape and brightness.

## Dataset

782 earthquakes from 2001 to 2022 with no missing values (zeros partly encode missing data, see finding 1). The magnitude ranges from 6.5 to 9.1 (mean 6.94), and 28 events reach magnitude 8 or more, including the 2004 and 2011 mega-earthquakes (9.1). 304 events (38.9 %) carry a tsunami label, 478 (61.1 %) do not. This share is a property of the sample, not a probability of tsunami occurrence.

| Feature | Meaning |
|---|---|
| `magnitude` | Recorded earthquake magnitude |
| `cdi` | Community Decimal Intensity |
| `mmi` | Modified Mercalli intensity (instrumental) |
| `sig` | Event significance level |
| `nst` | Number of seismic stations that recorded the event |
| `dmin` | Horizontal distance to the nearest station (degrees) |
| `gap` | Azimuthal gap between stations (degrees) |
| `depth` | Focal depth (km) |
| `latitude`, `longitude` | Epicentre location |
| `Year`, `Month` | Time of the event |
| `tsunami` | Tsunami occurred (1) or not (0), the target variable |

## Analysis in the notebook

The notebook follows Shneiderman's mantra (overview first, then filter, then details). Every figure answers one question, and the encoding is chosen by perceptual ranking (Cleveland & McGill), figure-ground separation and scale type (Crameri et al.).

| Step | Figure | Result |
|---|---|---|
| Overview | `earthquake.png` | Large events cluster on narrow belts. |
| Data quality | `data_structural_break.png` | The label and the zero-coded fields change in 2013. |
| Distributions | `distributions_ecdf.png` | `nst`, `dmin`, `cdi` differ between the eras, not between the classes. |
| Physics | `physical_drivers.png` | Gutenberg-Richter b ≈ 0.88, tsunami share by magnitude and depth with Wilson intervals. |
| Correlations | `correlationmatrix.png`, `correlations_target.png` | Spearman ρ on a diverging scale, bootstrap intervals, full data vs 2013–2022. |
| Colour check | `palette_check.png` | CVD simulation and ΔE of the plate-boundary palettes. |
| Main map | `earthquake_pacific_colorblind.png` | Plate boundaries and label, hollow markers for the unreliable pre-2013 label. |
| Density | `density_and_share_maps.png` | Equal-Earth hexbins for event density and tsunami share. |
| Spatial test | `boundary_and_coast.png` | Coast distance, distance to subduction zones, share by setting. |
| Leakage check | `cv_auc.png` | Year-grouped cross-validated AUC by feature set. |

<p align="center">
  <img src="pics/data_structural_break.png" width="85%" alt="Structural break in 2013: label and zero-coded fields">
</p>

<p align="center">
  <img src="pics/correlations_target.png" width="70%" alt="Correlation of each feature with the tsunami label, full data vs 2013-2022">
</p>

<p align="center">
  <img src="pics/boundary_and_coast.png" width="95%" alt="Distance to coast, distance to subduction zones and tsunami share by setting">
</p>

<p align="center">
  <img src="pics/density_and_share_maps.png" width="85%" alt="Hexbin maps of event density and tsunami share, Equal Earth projection">
</p>

## Design rationale

| Decision | Why |
|---|---|
| **Diverging blue-orange scale** for correlations | Correlations have a sign and a neutral centre at 0. The first version used the sequential `magma` map, which hides the sign. |
| **Spearman instead of Pearson** | `cdi` and `mmi` are ordinal, `nst`, `dmin` and `sig` are skewed or zero-inflated, and the target is binary. |
| **Robinson projection** for overview maps, **Equal Earth** for hexbins | Robinson is a balanced compromise. Density aggregation needs equal-area cells. |
| **Okabe-Ito palette** for plate boundaries | Verified by CVD simulation: ΔE 43 and 23 for deuteranopia and protanopia (first version: 23 and 9). Tritanopia is weaker (17), greyscale insufficient for both palettes. |
| **Shape and grey/black tones** for the tsunami label | The target is encoded redundantly by form and brightness, so it stays readable without colour. |
| **Muted base map, hollow markers** | Data is the figure and the map the ground. Hollow markers flag the unreliable pre-2013 label. |

The first version of the plate map used blue, brown and purple. The final version replaces them with the Okabe-Ito colours:

| First version | Colour-blind-safe version |
|---|---|
| <img src="pics/earthquake_plateboundaries.png" width="100%" alt="Plate map, first colour scheme"> | <img src="pics/earthquake_plateboundaries_colorblind.png" width="100%" alt="Plate map, Okabe-Ito colours"> |

(Both images are archived figures of the first iteration. The notebook now produces the improved `earthquake_pacific_colorblind.png` shown at the top.)

## Limitations

- The dataset contains only events of magnitude 6.5 and above, is not representative, and its tsunami share is not an occurrence probability. Tsunamis from landslides or volcanoes are not covered.
- The origin of the label and the 2013 break are undocumented. The two-source explanation is a hypothesis. For example, no event in the Sunda arc (Java/Sumatra) carries the label in 2013–2022, which points to gaps in the labelling.
- The analysis is exploratory. Intervals are not corrected for multiple testing, and the year-grouped cross-validation does not remove spatial autocorrelation. The classifier is a leakage diagnostic, not a hazard model.
- Distances are approximations (Natural Earth 1:50m, haversine to vertices sampled every 0.1°).

## Repository structure

```
.
├── Visualization.ipynb   # Data-quality analysis, statistics, maps and figures
├── gdv_project_report.pdf
├── Presentation.pptx
├── pics/                 # Figures exported by the notebook
├── data/                 # Earthquake CSV, plate boundary shapefiles, country borders
└── references/           # Bibliography and cited sources
```

## Run it yourself

```bash
pip install -r requirements.txt
jupyter notebook Visualization.ipynb
```

Start the notebook from the repository root, because the data paths (`./data/...`) and the output folder (`pics/`) are relative to it.

## Data sources and references

- **Earthquake data:** [Global Earthquake-Tsunami Risk Assessment Dataset](https://www.kaggle.com/datasets/ahmeduzaki/global-earthquake-tsunami-risk-assessment-dataset) (Kaggle).
- **Plate boundaries:** [Tectonic plates](https://data.humdata.org/dataset/tectonic-plate) (Humanitarian Data Exchange), based on the PLATES project of the Institute for Geophysics, University of Texas at Austin.
- **Country borders:** [Natural Earth](https://www.naturalearthdata.com/), 1:50m Admin 0 countries.
- Nunez, J. R., Anderton, C. R., & Renslow, R. S. (2018). Optimizing colormaps with consideration for color vision deficiency to enable accurate interpretation of scientific data. *PLOS ONE*, 13(7), e0199239. [doi:10.1371/journal.pone.0199239](https://doi.org/10.1371/journal.pone.0199239)
- [Color palette](https://siegal.bio.nyu.edu/color-palette/), Siegal Lab (Okabe-Ito colours).
- [Robinson Projection: A Balanced World Map Explained](https://thecartographicinstitute.com/robinson-projection-a-balanced-view-of-the-world/), The Cartographic Institute.
- [What is it about an earthquake that causes a tsunami?](https://www.usgs.gov/faqs/what-it-about-earthquake-causes-a-tsunami), U.S. Geological Survey.
- [Plate Tectonics and the Ring of Fire](https://education.nationalgeographic.org/resource/plate-tectonics-ring-fire), National Geographic.

Please check the terms of use of the original datasets before reusing the data.
