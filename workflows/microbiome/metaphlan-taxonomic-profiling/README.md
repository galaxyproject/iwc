# MetaPhlAn Taxonomic Profiling

This workflow performs taxonomic profiling of quality-controlled, host-removed metagenomic short reads with MetaPhlAn, standardises the species-level profiles with taxpasta and generates a Krona chart.

It is the profiler subworkflow of the IWC *Metagenomic Taxonomic Community Profiling* workflow (`microbiome/metagenomic-taxonomy-profiling`), which runs several profilers side by side and combines their results. Use this workflow to run MetaPhlAn on its own.

## Inputs

- **Metagenomic reads after quality control and host removal**: Paired collection (list:paired) of quality-controlled, host-removed metagenomic short reads in fastqsanger or fastqsanger.gz format. The element identifiers are used as sample names. Reads must already be quality controlled and cleaned of host/contaminant reads, for example with the IWC *Host or contamination removal on short reads* workflow.
- **MetaPhlAn database**: MetaPhlAn marker gene database installed on the Galaxy server (e.g. a CHOCOPhlAn SGB database).
- **NCBI taxonomy**: NCBI taxonomy version used by taxpasta to add names, ranks and lineages.

Database inputs offer the databases installed on the Galaxy server.

## Workflow overview

1. **MetaPhlAn** estimates the relative abundance of clades from clade-specific marker genes, per sample.
2. **Krona** chart of the MetaPhlAn profiles of all samples.
3. Only the species rows (and the unclassified fraction) are kept: MetaPhlAn reports a cumulative abundance for every rank, so passing all rows would count the same reads several times, and SGB rows have no NCBI identifier.
4. **taxpasta** standardises each profile with the NCBI taxonomy (taxon name, rank and lineages); the samples are joined into one table with a `sample` column.

## Comparison with similar workflows

- **Metagenomic Taxonomic Community Profiling** (`microbiome/metagenomic-taxonomy-profiling`, [iwc#1063](https://github.com/galaxyproject/iwc/pull/1063)): runs this subworkflow together with the other profilers (Kraken2 and Bracken, MetaPhlAn, Sylph, mOTUs, Kaiju) on the same reads and combines their results into one standardised table, abundance tables and one MultiQC report. Use it to compare profilers; use this workflow if you only need MetaPhlAn.
- **Kraken2 and Bracken Taxonomic Profiling**, **Sylph Taxonomic Profiling**, **mOTUs Taxonomic Profiling**, **Kaiju Taxonomic Profiling**: the other standalone profiler workflows have the same kinds of outputs and tags (see below), so their results can be compared and combined.
- **Taxonomy Profiling and Visualisation with Krona** (`microbiome/pathogen-identification/taxonomy-profiling-and-visualization-with-krona`): profiles pre-processed Nanopore reads with Kraken2 (k-mer matching against a reference database), as part of the PathoGFAIR pathogen detection workflows. MetaPhlAn instead uses clade-specific marker genes, which makes it fast and precise for well-characterised species, but it misses organisms without markers in the database.

## Outputs

| Output | Tags |
| --- | --- |
| MetaPhlAn profile | `metaphlan`, `profile` |
| MetaPhlAn Krona chart | `metaphlan`, `krona` |
| MetaPhlAn standardised profiles | `metaphlan`, `taxpasta-standardised` |
| MetaPhlAn profiles for MultiQC module | `metaphlan`, `multiqc-module` |
| MetaPhlAn top species for MultiQC custom content | `metaphlan`, `multiqc-custom` |

Notes:

- The MetaPhlAn profiles for the MultiQC module are the MetaPhlAn profiles themselves (no job is run).
- Outputs are tagged with the profiler and the kind of output: `profile` (the profiler's own output), `read-classification`, `krona`, `taxpasta-standardised` (columns `sample, taxonomy_id, name, rank, lineage, id_lineage, rank_lineage, count`), `multiqc-module` (input for the MultiQC module of the profiler) and `multiqc-custom` (top 10 species per sample as MultiQC custom content, bar chart). Intermediate datasets are hidden.
