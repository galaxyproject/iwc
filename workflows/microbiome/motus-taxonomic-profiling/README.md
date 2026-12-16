# mOTUs Taxonomic Profiling

This workflow performs taxonomic profiling of quality-controlled, host-removed metagenomic short reads with mOTUs, standardises the profiles with taxpasta and generates a Krona chart and a top-species summary for MultiQC.

It is the profiler subworkflow of the IWC *Metagenomic Taxonomic Community Profiling* workflow (`microbiome/metagenomic-taxonomy-profiling`), which runs several profilers side by side and combines their results. Use this workflow to run mOTUs on its own.

## Inputs

- **Metagenomic reads after quality control and host removal**: Paired collection (list:paired) of quality-controlled, host-removed metagenomic short reads in fastqsanger or fastqsanger.gz format. The element identifiers are used as sample names. Reads must already be quality controlled and cleaned of host/contaminant reads, for example with the IWC *Host or contamination removal on short reads* workflow.
- **mOTUs database**: mOTUs database installed on the Galaxy server.
- **NCBI taxonomy**: NCBI taxonomy version used by taxpasta to add names, ranks and lineages.

Database inputs offer the databases installed on the Galaxy server.

## Workflow overview

1. The reads are decompressed first: mOTUs recognises compressed files only by their `.gz` file name extension, which Galaxy datasets do not have.
2. **mOTUs** estimates relative abundances from universal single-copy marker genes, per sample, with NCBI taxonomy identifiers.
3. The relative abundances are converted to integer parts per million, as taxpasta does for MetaPhlAn.
4. **taxpasta** standardises each profile with the NCBI taxonomy (taxon name, rank and lineages); the samples are joined into one table with a `sample` column.
5. **Krona** chart and a table of the 10 most abundant species per sample for a MultiQC bar chart.

## Comparison with similar workflows

- **Metagenomic Taxonomic Community Profiling** (`microbiome/metagenomic-taxonomy-profiling`, [iwc#1063](https://github.com/galaxyproject/iwc/pull/1063)): runs this subworkflow together with the other profilers (Kraken2 and Bracken, MetaPhlAn, Sylph, mOTUs, Kaiju) on the same reads and combines their results into one standardised table, abundance tables and one MultiQC report. Use it to compare profilers; use this workflow if you only need mOTUs.
- **Kraken2 and Bracken Taxonomic Profiling**, **MetaPhlAn Taxonomic Profiling**, **Sylph Taxonomic Profiling**, **Kaiju Taxonomic Profiling**: the other standalone profiler workflows have the same kinds of outputs and tags (see below), so their results can be compared and combined.
- **Taxonomy Profiling and Visualisation with Krona** (`microbiome/pathogen-identification/taxonomy-profiling-and-visualization-with-krona`): profiles pre-processed Nanopore reads with Kraken2 (k-mer matching against a reference database), as part of the PathoGFAIR pathogen detection workflows. mOTUs instead uses universal single-copy marker genes, so it also counts species without a reference genome (unknown mOTUs).

## Outputs

| Output | Tags |
| --- | --- |
| mOTUs profile | `motus`, `profile` |
| mOTUs standardised profiles | `motus`, `taxpasta-standardised` |
| mOTUs top species for MultiQC custom content | `motus`, `multiqc-custom` |
| mOTUs Krona chart | `motus`, `krona` |

Notes:

- The Galaxy MultiQC wrapper has no mOTUs module, so there is no MultiQC module output; use the custom content.
- Outputs are tagged with the profiler and the kind of output: `profile` (the profiler's own output), `read-classification`, `krona`, `taxpasta-standardised` (columns `sample, taxonomy_id, name, rank, lineage, id_lineage, rank_lineage, count`), `multiqc-module` (input for the MultiQC module of the profiler) and `multiqc-custom` (top 10 species per sample as MultiQC custom content, bar chart). Intermediate datasets are hidden.
