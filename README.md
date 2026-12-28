# TSDQA Framework — Revised Notebook

`tsdqa_framework_revised.ipynb` implements the task-weighted, threshold-free,
pseudo one-to-one REF–OBD assessment from the revised manuscript *"Selection of
Open Building Datasets for Health Facility and Pipe Water Infrastructure
Accessibility Modelling: A Case Study of Ashaiman Municipal District, Ghana"*.

The notebook compares four open building datasets (Google, Microsoft, OSM, GBA)
against a manually digitised reference layer of Ashaiman Municipal District:
every reference building and every OBD polygon is classified as matched or as
FN (omission) / FP (commission), and health- and water-accessibility task
weights are attached so omission burdens can be compared between
service-poor and service-rich areas.

## Requirements

Python 3.10+ with geopandas, rasterio, shapely, numpy, pandas, scipy and
matplotlib:

```bash
pip install -r requirements.txt
```

(If this repo contains only the notebook: `pip install geopandas rasterio shapely numpy pandas scipy matplotlib`.)

## Data inputs

Place your files in a `data/` folder next to the notebook, or edit the paths in
the `CONFIG` cell (cell 1):

| CONFIG key | Description |
| --- | --- |
| `reference` | manually digitised reference building polygons (GeoPackage, projected CRS in metres) |
| `google` / `microsoft` / `osm` / `gba` | open building dataset polygons (GeoPackage) |
| `health_accessibility` | health-facility accessibility raster (GeoTIFF) |
| `water_accessibility` | water-infrastructure accessibility raster (GeoTIFF) |
| `water_factors` (optional) | `pipe_distance` / `slope` / `population` rasters for the AHP sensitivity analysis |

Both layers must carry a CRS; geographic (degree) CRSs are rejected, and OBD
layers are reprojected to the reference CRS automatically.

## How to run

1. Open the notebook in Jupyter Lab / Jupyter Notebook / VS Code.
2. Edit the configuration cell (cell 1): file paths, `MIN_OVERLAP_AREA_M2`,
   and the `RASTER_IS_0_100` scale hints.
3. Run all cells top to bottom.

Everything is computed locally; no network access is needed.

## Outputs

Written to `outputs/threshold_free_obd_assessment/`:

Per dataset (`<name>/` = `google/`, `microsoft/`, `osm/`, `gba/`):

| File | Content |
| --- | --- |
| `<name>_ref_correspondence_results.gpkg` | reference buildings with FN/FP classes and task weights |
| `<name>_ref_correspondence_map.png` | reference-layer correspondence map |
| `<name>_obd_correspondence_map.png` | OBD-layer correspondence map |
| `<name>_primary_matches.csv` | pseudo one-to-one matches (REF_ID, OBD_ID, centroid distance) |
| `<name>_overlap_components.csv` | connected components (1:1, over- and under-segmentation relations) |
| `<name>_summary.csv` | per-dataset counts and weighted omission burdens |

Top level:

| File | Content |
| --- | --- |
| `all_datasets_summary.csv` | combined summary for all four datasets |
| `contingency_table.csv` | per-building contingency table (dataset × REF class) |
| `summary_bar_chart.png` | matches / FN / FP / multiple detections per dataset |
| `area3_composite_overlay.png` | composite overlay of close-up area 3 |

The weighted-omission and overlay close-up maps are shown inline only and are
not saved to disk.

## Key settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `MIN_OVERLAP_AREA_M2` | `1.0` | overlaps below 1 m² are excluded from matching; set `0.0` to reproduce the original intersects-only behaviour |
| `RASTER_IS_0_100` | `{"water": True, "health": False}` | raster scale hints for the weight normalisation constant — confirm the semantics of your rasters before rerunning |
| `RUN_POSITIONAL_DISPLACEMENT_DIAGNOSTIC` | `False` | optional diagnostic for matched pairs whose centroids are more than 10 m apart |

## Method in brief

- Threshold-free matching: positive-area overlap graph (touching boundaries and
  slivers below 1 m² are never correspondences) plus iterative mutual
  nearest-centroid assignment (pseudo one-to-one).
- Terminology: unmatched reference buildings = **FN (omissions)**, unmatched OBD
  polygons = **FP (commissions)**; the reference layer is a reference, not
  ground truth.
- Task weights: `access_weight = A/A*` and `deficit_weight = 1 - A/A*`; the
  deficit weight is the equity-oriented direction, and weighted omission is
  summed strictly over omissions (FN only).
- Raster extraction uses `all_touched=True` so small buildings are not dropped
  by centre-of-pixel rasterisation.

## Headless alternative

If you also use the `tsdqa/` package with `scripts/run_assessment.py`, the same
results can be reproduced without a notebook (see the package README in
`3_code/README.md`).

---

When publishing results, cite the four open building datasets per their
respective licences.
