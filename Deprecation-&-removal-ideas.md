Deprecation in GDAL x.y = mark in the release notes & documentation of GDAL x.y that the functionality will be dropped in GDAL x.(y+1)

- Python 2 support: mark as deprecated for GDAL 3.1, drop in 3.2 ? Rationale: Python 2 security support ends January 2020
- GDAL SDE and OGR SDE drivers: drop in GDAL 3.1 ? Rationale: ESRI no longer ships SDE SDKs
- GDAL API_PROXY mechanism (https://gdal.org/doxygen/gdal_api_proxy.html): mar as deprecated for GDAL 3.1, drop in 3.2 ? Mostly an experiment by myself (E. Rouault), that I haven't used recently. Probably unused by many
- Other drivers ? There are certainly very niche ones, but that might still be used. Hard to know