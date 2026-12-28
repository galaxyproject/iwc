# Changelog

## [0.1.4] - 2026-12-21

### Automatic update
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_text_file_with_recurring_lines/9.11+galaxy0` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_text_file_with_recurring_lines/9.12+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/imgteam/2d_histogram_equalization/ip_histogram_equalization/0.25.2+galaxy0` was updated to `toolshed.g2.bx.psu.edu/repos/imgteam/2d_histogram_equalization/ip_histogram_equalization/0.25.2+galaxy2`
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_sed_tool/9.11+galaxy0` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_sed_tool/9.12+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/imgteam/2d_auto_threshold/ip_threshold/0.25.2+galaxy0` was updated to `toolshed.g2.bx.psu.edu/repos/imgteam/2d_auto_threshold/ip_threshold/0.25.2+galaxy1`
- `toolshed.g2.bx.psu.edu/repos/imgteam/2d_feature_extraction/ip_2d_feature_extraction/0.25.2+galaxy1` was updated to `toolshed.g2.bx.psu.edu/repos/imgteam/2d_feature_extraction/ip_2d_feature_extraction/0.25.2+galaxy2`
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_cat/9.11+galaxy0` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_cat/9.12+galaxy0`

## [0.1.3] - 2026-08-24

### Automatic update
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_text_file_with_recurring_lines/9.5+galaxy3` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_text_file_with_recurring_lines/9.11+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_sed_tool/9.5+galaxy3` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_sed_tool/9.11+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_cat/9.5+galaxy3` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_cat/9.11+galaxy0`

## [0.1.2] - 2026-06-09

### Added
- Stain intensity normalization step using CLAHE (Contrast Limited Adaptive Histogram Equalization) before colour deconvolution, to reduce staining variability across images.

### Changed
- Add interactive workflow report with invocation summary, input image viewer, staining mask viewer, and results table.
- Update `ip_imageinfo` to `8.0.0+galaxy0` (was `5.7.1+galaxy1`).
- Update `ip_split_image` to `2.3.5+galaxy1` (was `2.3.5+galaxy0`).
- Update `imagej2_analyze_particles_binary` to `20240614+galaxy1` (was `20240614+galaxy0`).
- Update `collection_element_identifiers` to `0.0.3` (was `0.0.2`).

## [0.1.1] - 2026-05-28

### Fixed
- Use bare ORCID identifier in `.dockstore.yml` so Dockstore accepts the author metadata.

## [0.1] - 2026-05-18

### Added
- Initial release of the Histological Staining Area Quantification workflow.
- Quantifies stained tissue area in brightfield IHC/MT images using colour deconvolution and automated thresholding.
- Compatible with Masson's Trichrome (MT) and Immunohistochemistry (IHC) stainings (H-E-DAB colour space).
- Test data available on Zenodo:
  - CD11b IHC ROIs — infarct zone (4-oxo-RA treated): https://doi.org/10.5281/zenodo.20157596
  - CD11b IHC ROIs — border zone (4-oxo-RA treated): https://doi.org/10.5281/zenodo.20158418
  - CD11b IHC ROIs — border and infarct zone (Vehicle/DMSO): https://doi.org/10.5281/zenodo.20271100