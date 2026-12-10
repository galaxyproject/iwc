# Sylph Taxonomic Profiling

This workflow performs taxonomic profiling of quality-controlled, host-removed metagenomic short reads with Sylph and sylph-tax, merges the profiles of all samples, converts them to standard columns and generates a Krona chart.

It is the profiler subworkflow of the IWC *Metagenomic Taxonomic Community Profiling* workflow (`microbiome/metagenomic-taxonomy-profiling`), which runs several profilers side by side and combines their results. Use this workflow to run Sylph on its own.

## Inputs

- **Metagenomic reads after quality control and host removal**: Paired collection (list:paired) of quality-controlled, host-removed metagenomic short reads in fastqsanger or fastqsanger.gz format. The element identifiers are used as sample names. Reads must already be quality controlled and cleaned of host/contaminant reads, for example with the IWC *Host or contamination removal on short reads* workflow.
- **Sylph database**: Sylph genome sketch database installed on the Galaxy server.
- **Sylph taxonomy metadata**: sylph-tax metadata matching the Sylph database (e.g. GTDB metadata for a GTDB genome database).

Database inputs offer the databases installed on the Galaxy server.

## Workflow overview

1. **Sylph** estimates the abundance of the database genomes by k-mer containment against genome sketches, and **sylph-tax** adds the taxonomy, per sample.
2. The per-sample taxonomy profiles are merged into one wide table.
3. **Krona** chart of the merged profile.
4. The sylph-tax profiles are converted to the same columns as taxpasta output (`sample, taxonomy_id, name, rank, lineage, id_lineage, rank_lineage, count`), with the database lineage (e.g. GTDB).

## Comparison with similar workflows

- **Metagenomic Taxonomic Community Profiling** (`microbiome/metagenomic-taxonomy-profiling`, [iwc#1063](https://github.com/galaxyproject/iwc/pull/1063)): runs this subworkflow together with the other profilers (Kraken2 and Bracken, MetaPhlAn, Sylph, mOTUs, Kaiju) on the same reads and combines their results into one standardised table, abundance tables and one MultiQC report. Use it to compare profilers; use this workflow if you only need Sylph.
- **Kraken2 and Bracken Taxonomic Profiling**, **MetaPhlAn Taxonomic Profiling**, **mOTUs Taxonomic Profiling**, **Kaiju Taxonomic Profiling**: the other standalone profiler workflows have the same kinds of outputs and tags (see below), so their results can be compared and combined.
- **Taxonomy Profiling and Visualisation with Krona** (`microbiome/pathogen-identification/taxonomy-profiling-and-visualization-with-krona`): profiles pre-processed Nanopore reads with Kraken2 (k-mer matching assigning each read), as part of the PathoGFAIR pathogen detection workflows. Sylph instead estimates which database genomes are present, with their ANI and coverage, from k-mer containment against genome sketches, without classifying single reads.

## Outputs

| Output | Tags |
| --- | --- |
| Sylph profile | `sylph`, `profile` |
| Sylph merged profile | `sylph` |
| Sylph taxonomy profiles for MultiQC module | `sylph`, `multiqc-module` |
| Sylph Krona chart | `sylph`, `krona` |
| Sylph standardised profiles | `sylph`, `taxpasta-standardised` |
| Sylph top species for MultiQC custom content | `sylph`, `multiqc-custom` |

Notes:

- **Sylph profile** is the genome-level Sylph output (one row per database genome, with ANI and coverage); the **Sylph taxonomy profiles** (sylph-tax, one per sample) are the input of the MultiQC `sylphtax` module.
- taxpasta does not support Sylph: the Sylph standardised profiles are made by converting the sylph-tax profiles to the taxpasta columns, with the lineage of the Sylph database (e.g. GTDB) as `taxonomy_id`. Taxon names are those of the database, e.g. *Pseudomonadota* instead of *Proteobacteria*.
- Outputs are tagged with the profiler and the kind of output: `profile` (the profiler's own output), `read-classification`, `krona`, `taxpasta-standardised` (columns `sample, taxonomy_id, name, rank, lineage, id_lineage, rank_lineage, count`), `multiqc-module` (input for the MultiQC module of the profiler) and `multiqc-custom` (top 10 species per sample as MultiQC custom content, bar chart). Intermediate datasets are hidden.
