# 🛣️ Step 5b — Distance to Roads, Railways and Waterways

Part of the pipeline for **forest fire susceptibility mapping of India (2000–2022)**. This step supplies three of the
15 predictor variables of Biswas et al. (2025): distance to roads, railways and waterways.

**Notebook:** [`Step5b_Accessibility_Distance_Analysis.ipynb`](Step5b_Accessibility_Distance_Analysis.ipynb)
**Kernel:** `firerisk-anaconda3` (Python 3.12.7) **Feeds:** Step 6 (integrated table) and the CDR-PINO input stack.

## Why these variables
Most forest fires in India are ignited by people (agricultural burning, clearing, camp fires, discarded matches).
Proximity to roads and railways is a standard proxy for ignition-source density; waterways add a second mechanism,
because riparian corridors carry denser fuel and attract grazing, fishing and settlement. In the reference study
the three variables carry 10.8 % of the model's total importance (roads 5.7 %, railways 4.6 %, waterways 0.5 %).

## Method (and why)
| Choice | Reason |
|---|---|
| Geofabrik OpenStreetMap extracts, 2022 (6 India zone files) | the data source named by the reference study |
| Boundary `India_State_Boundary.shp` (dissolved), simplified to a 13,451-vertex mask (0.005°) | the same boundary as every other step avoids edge misalignment; the simplification is negligible at 1 km and makes the clip finish in minutes |
| Roads: motorway, trunk, primary, secondary, tertiary and `_link` (884,940 of 10.7 M features) | `tertiary` is the standard rural / forest-fringe access class in India |
| Railways: all except `subway` (100,915 of 105,263) | underground lines are not an access corridor |
| Waterways: river, canal, stream; `drain` excluded (234,313 of 255,094) | drains are artificial channels, not a fuel or access signal |
| Euclidean distance transform on a custom India-centred equidistant conic projection (GPU) | a flat degree × 111 km conversion errs by > 19 % over India's latitude range; Euclidean distance is the mainstream choice in ignition-risk work |
| Native 1/120° grid plus a 0.25° comparison raster | the 0.25° raster is only for comparison with the reference study's resolution |

**Validation.** Distances were compared with exact geodesic distances at 3,000 random cells: RMSE 0.31 km (roads),
0.65 km (railways), 0.32 km (waterways).

**Limitation.** Euclidean distance ignores terrain difficulty; a cost-distance or travel-time surface would capture
accessibility more faithfully (stated in the paper's limitations).

## Results (India mask of 4,160,768 cells, km)
| Variable | Min | Max | Mean | P95 |
|---|---:|---:|---:|---:|
| Distance to roads | 0.00 | 260.1 | 5.60 | 15.21 |
| Distance to railways | 0.00 | 1,610.0 | 37.44 | 157.50 |
| Distance to waterways | 0.00 | 385.6 | 6.68 | 25.86 |

The 1,610 km railway maximum is real geography: it lies in the Andaman and Nicobar Islands, which have no rail link.

**Fire coincidence** (541,017 of the 541,545 Step 1 fire points fall on a valid cell):

| Variable | National mean | Fire-point mean | Difference |
|---|---:|---:|---:|
| Distance to roads | 5.60 km | 3.42 km | **−38.9 %** |
| Distance to railways | 37.44 km | 39.99 km | +6.8 % |
| Distance to waterways | 6.68 km | 2.38 km | **−64.4 %** |

Fires lie much closer to roads and waterways than the national baseline; railways show almost no effect.

## Outputs
```
Accessibility_Outputs/
├── D1_Distance_to_Roads_native_1km.tif / _comparison_025deg.tif       (not tracked)
├── D2_Distance_to_Railways_native_1km.tif / _comparison_025deg.tif    (not tracked)
├── D3_Distance_to_Waterways_native_1km.tif / _comparison_025deg.tif   (not tracked)
├── Accessibility_summary_statistics.csv, Accessibility_Fire_Coincidence.csv
└── Accessibility_Spatial_Maps.png, Accessibility_Fire_Coincidence.png
```
`verification/` holds an independent recalculation of these statistics from the raw data.

## How to run
```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=firerisk-anaconda3 --ExecutePreprocessor.timeout=21600 "Step5b_Accessibility_Distance_Analysis.ipynb"
```
Needs the Geofabrik OSM extracts plus Step 1's fire-point file and Step 2's NDVI grid reference (read from their
locations in the wider project, never copied here). Do not use `geopandas.clip()` on the raw boundary (422,929
vertices; it does not finish); use the simplified mask. Never run this notebook while another GPU-heavy kernel is active.

## Reference
Biswas, U., Mahato, S., & Joshi, P. K. (2025). Spatial prediction of forest fires in India: a machine learning
approach for improved risk assessment and early warning systems. *Environmental Science and Pollution Research*,
32(8), 4856–4878. DOI: 10.1007/s11356-025-35982-8.

## License
No license has been chosen yet for this repository's code.
