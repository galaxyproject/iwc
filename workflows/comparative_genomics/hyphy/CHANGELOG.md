# Changelog

## [0.4] - 2026-12-14

### Automatic update
- `toolshed.g2.bx.psu.edu/repos/iuc/ucsc_fasplit/fasplit/482` was updated to `toolshed.g2.bx.psu.edu/repos/iuc/ucsc_fasplit/fasplit/502`
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_awk_tool/9.11+galaxy0` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_awk_tool/9.12+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/iuc/iqtree/iqtree/3.1.3+galaxy1` was updated to `toolshed.g2.bx.psu.edu/repos/iuc/iqtree/iqtree/3.1.4+galaxy1`
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_text_file_with_recurring_lines/9.11+galaxy0` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_text_file_with_recurring_lines/9.12+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_sorted_uniq/9.11+galaxy0` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_sorted_uniq/9.12+galaxy0`

## [0.3] - 2026-08-24

### Automatic update
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_awk_tool/9.5+galaxy3` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_awk_tool/9.11+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/iuc/iqtree/iqtree/2.4.0+galaxy1` was updated to `toolshed.g2.bx.psu.edu/repos/iuc/iqtree/iqtree/3.1.3+galaxy1`
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_text_file_with_recurring_lines/9.5+galaxy3` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_text_file_with_recurring_lines/9.11+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_sorted_uniq/9.5+galaxy3` was updated to `toolshed.g2.bx.psu.edu/repos/bgruening/text_processing/tp_sorted_uniq/9.11+galaxy0`
- `toolshed.g2.bx.psu.edu/repos/iuc/drhip/drhip/0.1.4+galaxy0` was updated to `toolshed.g2.bx.psu.edu/repos/iuc/drhip/drhip/0.1.5+galaxy0`

## [0.2] - 2026-07-02

### Changed
- Replaced single `reference cds` input with `reference GTF` + `reference Fasta` inputs across all HyPhy workflows
  - Enables automated CDS extraction from annotated reference genomes
  - Aligns workflow parameters with BRC Analytics `ASSEMBLY_FASTA_URL` and `GENE_MODEL_URL` variables
- Updated CAPHEINE, HyPhy Core, HyPhy Compare, and HyPhy Preprocessing to version 0.2
- Replaced `denv1_ref_cds.fasta` with `denv1_genome.fasta` (NC_001477.1 full genome) as the reference FASTA test input
- Added `denv1_ref.gtf` with coordinates for two DENV1 CDS regions (capsid protein C and prM)
- Updated test parameter files to use genome FASTA + GTF inputs

## [0.1] - 2026-02-26

### Added
- Initial release of HyPhy workflows for comparative genomics
- CAPHEINE: Combined HyPhy Core and Compare workflow
  - Orchestrates complete HyPhy pipeline with codon-aware preprocessing
  - Optional branch-comparison analyses (CFEL and RELAX)
  - Supports foreground/background branch labeling via regex or explicit list
- HyPhy Core subworkflow
  - Codon-aware preprocessing and alignment
  - Core selection analyses (MEME, PRIME, BUSTED, FEL)
- HyPhy Compare subworkflow
  - Branch-comparison analyses (CFEL and RELAX)
- HyPhy Preprocessing subworkflow
  - Sequence cleanup and codon-aware alignment
- Comprehensive test suite with 4 scenarios for CAPHEINE workflow
- Test data including DENV1 reference CDS and 39 unaligned sequences
