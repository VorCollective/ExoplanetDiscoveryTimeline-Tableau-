# Exoplanet Discovery Analysis



A Tableau project exploring selected properties of confirmed exoplanets. This repository contains a cleaned catalog snapshot and spreadsheet data-source files used alongside the public dashboard.



## Explore the project



[Tableau Public dashboard](https://public.tableau.com/app/profile/benson.lemungat8781/viz/ExoplanetAnalysisVisualization/Dashboard)



[Companion web app](https://exoplanet-visualization-analysis2025.lovable.app/)



[Project write-up](https://lebensons.hashnode.dev/exoplanet-visualization-and-analysis)



## Repository contents



`Exoplanet_cleansheet.csv` — Cleaned static dataset; 111 records and 15 columns in the current version, including discovery year, host star, selected orbital and planetary measurements, and related fields.



`Exoplanet Tableau DataSource/` — Spreadsheet data-source files associated with the Tableau analysis.



## Data scope



The data in this repository are a snapshot, not a live feed. The repository does not currently include an automated download, cleaning, or refresh pipeline. The project references the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/) as a source; consult the archive for current catalog values and definitions.



## Reproducing the analysis



Use the CSV and spreadsheet files with Tableau or another analysis tool. For the published view, use the Tableau Public link above. The repository does not contain the hosted dashboard source code or a scripted ETL workflow.



## Notes



This is an independent data-visualization project. Catalog fields and values can change as source data are updated; verify scientific details against the original archive before relying on them.
