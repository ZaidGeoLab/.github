![Zaid GeoLab — Engineering smarter geospatial workflows.](https://raw.githubusercontent.com/ZaidGeoLab/.github/main/profile/banner.png)

Zaid GeoLab builds geospatial software for desktop GIS, imagery review and spatial data quality. GIS engineer [Zaid Dayane](https://github.com/ZAYZDN) founded the independent initiative in Morocco.

[Software](#software) · [Engineering standards](https://github.com/ZaidGeoLab/.github/blob/main/STANDARDS.md) · [Collaborate](https://github.com/ZaidGeoLab/.github/blob/main/CONTRIBUTING.md)

## Software

### ORTHOFAST ZD · QGIS · Private development

When a survey team receives a corrected orthophoto, how can it tell which tile changed and whether the edges still line up? ORTHOFAST ZD explores that review step in QGIS. We use synthetic imagery to study alignment, tile selection and preview reuse while preserving the originals.

There is no public build or download. The public [community repository](https://github.com/ZaidGeoLab/.github) contains our engineering standards, reporting channels and contribution guidelines.

## Where we work

| Domain | Engineering focus |
| --- | --- |
| Desktop GIS | QGIS, PyQGIS and GDAL automation for repetitive processing and validation |
| Imagery and surveying | Orthophotos, remote sensing, photogrammetry, point clouds and field workflows |
| Spatial data systems | PostGIS, data quality checks and web delivery |

## How we evaluate a tool

1. **Protect the input.** Keep generated files separate and verify that the originals are unchanged.
2. **Check correctness.** Compare coordinates, pixels or geometries against a known example. Include a failure case and a safe retry.
3. **Measure repeatably.** Record versions, workload and cache state. Report preparation time separately from repeated use.

## Bring a workflow

[Propose a workflow](https://github.com/ZaidGeoLab/.github/issues/new/choose) with the manual steps, a synthetic example, the software versions and a result someone else can check. For example, describe two adjacent tiles with a one-pixel gap and how a reviewer should see it. Keep client files, local paths and sensitive locations out of public issues.

[Organization repositories](https://github.com/orgs/ZaidGeoLab/repositories) · [Private security reports](https://github.com/ZaidGeoLab/.github/security/advisories/new)
