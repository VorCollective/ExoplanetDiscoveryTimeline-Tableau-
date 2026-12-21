# Exoplanet Discovery Analysis

A Tableau visualization project built around a small, cleaned catalog snapshot of confirmed exoplanets. This repository contains a 111-row CSV and associated spreadsheet data-source files; it is not the complete NASA Exoplanet Archive.

## Explore the project

- [Tableau Public dashboard](https://public.tableau.com/app/profile/benson.lemungat8781/viz/ExoplanetAnalysisVisualization/Dashboard)
- [Companion web app](https://exoplanet-visualization-analysis2025.lovable.app/)
- [Project write-up](https://lebensons.hashnode.dev/exoplanet-visualization-and-analysis)

## Snapshot at a glance

The chart below is a static summary generated directly from `Exoplanet_cleansheet.csv`, counting rows by `Disc_year`. It reflects only this 111-row repository snapshot; it is not a current global discovery total.

![Static catalog snapshot: exoplanet rows by discovery year](assets/discoveries-by-year.png)

**Source:** [`Exoplanet_cleansheet.csv`](Exoplanet_cleansheet.csv), with NASA Exoplanet Archive field conventions referenced at the [archive](https://exoplanetarchive.ipac.caltech.edu/). Git history records the CSV as added on **2025-10-30**; the repository does not record when the source data were extracted, so this is a file-history date, not a verified archive-as-of date. The CSV has 111 data rows and 15 columns.

The companion app and dashboard may show substantially larger totals because they use different datasets and/or broader catalog scope than this selected CSV. Their displayed totals should not be compared as if calculated from the same records or snapshot.

## Files and fields

- `Exoplanet_cleansheet.csv` — selected planet/system records and measurements.
- `Exoplanet Tableau DataSource/` — six Excel workbooks used as Tableau data-source files.

| CSV field | Meaning |
| --- | --- |
| `Pl_name` | Planet name |
| `Hostname` | Host star/system name |
| `Disc_year` | Discovery year |
| `Pl_orbper` | Planet orbital period (archive field; see archive for units/definition) |
| `Pl_orbsmax` | Planet orbital semi-major axis (archive field; see archive for units/definition) |
| `Pl_rade` | Planet radius (archive field; see archive for units/definition) |
| `Pl_eqt` | Planet equilibrium temperature (archive field; see archive for units/definition) |
| `St_teff` | Host-star effective temperature |
| `St_rad` | Host-star radius |
| `Sy_dist` | System distance |
| `St_lum` | Host-star luminosity field |
| `Rad_cat` | Radius-category label in this CSV; derivation is not documented here |
| `Disc_dec` | Discovery decade label in this CSV; derivation is not documented here |
| `Habit_sco` | Habitability-score label in this CSV; definition is not documented here |
| `Orb_zone` | Orbital-zone label in this CSV; definition is not documented here |

The archive documents standardized field definitions and units; consult it before interpreting measurements. The repository does not document transformations or derivations for its four custom/derived labels (`Rad_cat`, `Disc_dec`, `Habit_sco`, `Orb_zone`).

## Use and limitations

Open the CSV or workbooks with Tableau or another analysis tool. This repository does **not** contain an automated extraction, ETL, or refresh pipeline, nor the hosted dashboard’s source code. The CSV is a static selection, not a live feed; consult the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/) for current catalog values and authoritative definitions.
