# These scripts are to be run once, until a new dataset is updated

## 1. convert-shps-to-rda.R

Instead of connecting directly to the data portal, read in shapefiles and export everything to a .rda file. If any shapefiles get updated, re-run script. Save a copy of the .rda to `X:/DSA/shiny-uploads/community-profiles/data/community_profile_shapes.rda`

## 2. compile-raw-chas.R

Download the CHAS data and run script to munge it into an Elmer-friendly format.

## 3. disp-risk-to-sqlite.R

Exports CHAS views from Elmer to a stand-alone SQLite database. This allows the app to be publicly available.

## 4. compile-rdi-for-download.R

Exports the RDI related data to excel files, similar to the ACS versions.