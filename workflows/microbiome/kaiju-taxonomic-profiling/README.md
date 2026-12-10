# Kaiju Taxonomic Profiling

This workflow performs taxonomic profiling of quality-controlled, host-removed metagenomic short reads with Kaiju (protein-level classification), summarises the classifications per sample at species level, standardises the profiles with taxpasta and generates a Krona chart and a top-species summary for MultiQC.

It is the profiler subworkflow of the IWC *Metagenomic Taxonomic Community Profiling* workflow (`microbiome/metagenomic-taxonomy-profiling`), which runs several profilers side by side and combines their results. Use this workflow to run Kaiju on its own.

## Inputs

- **Metagenomic reads after quality control and host removal**: Paired collection (list:paired) of quality-controlled, host-removed metagenomic short reads in fastqsanger or fastqsanger.gz format. The element identifiers are used as sample names. Reads must already be quality controlled and cleaned of host/contaminant reads, for example with the IWC *Host or contamination removal on short reads* workflow.
- **Kaiju database**: Kaiju database installed on the Galaxy server (e.g. viral genomes from NCBI RefSeq for tests, `refseq`, `nr` or `nr_euk` for real data).
- **NCBI taxonomy**: NCBI taxonomy version used by taxpasta to add names, ranks and lineages.

Database inputs offer the databases installed on the Galaxy server.

## Workflow overview

1. The reads are decompressed first: Kaiju reads uncompressed FASTQ only.
2. **Kaiju** assigns each read pair to a taxon by protein-level matches of the translated reads against a protein database.
3. **kaiju2table** summarises the classifications of each sample at species level.
4. **taxpasta** standardises each profile with the NCBI taxonomy (taxon name, rank and lineages); the samples are joined into one table with a `sample` column.
5. **Krona** chart and a table of the 10 most abundant species per sample for a MultiQC bar chart.

## Comparison with similar workflows

- **Metagenomic Taxonomic Community Profiling** (`microbiome/metagenomic-taxonomy-profiling`, [iwc#1063](https://github.com/galaxyproject/iwc/pull/1063)): runs this subworkflow together with the other profilers (Kraken2 and Bracken, MetaPhlAn, Sylph, mOTUs, Kaiju) on the same reads and combines their results into one standardised table, abundance tables and one MultiQC report. Use it to compare profilers; use this workflow if you only need Kaiju.
- **Kraken2 and Bracken Taxonomic Profiling**, **MetaPhlAn Taxonomic Profiling**, **Sylph Taxonomic Profiling**, **mOTUs Taxonomic Profiling**: the other standalone profiler workflows have the same kinds of outputs and tags (see below), so their results can be compared and combined.
- **Taxonomy Profiling and Visualisation with Krona** (`microbiome/pathogen-identification/taxonomy-profiling-and-visualization-with-krona`): profiles pre-processed Nanopore reads with Kraken2 (nucleotide k-mer matching), as part of the PathoGFAIR pathogen detection workflows. Kaiju instead matches the translated reads against protein databases, which is more sensitive for divergent organisms, e.g. viruses or novel species.

## Outputs

| Output | Tags |
| --- | --- |
| Kaiju read classification | `kaiju`, `read-classification` |
| Kaiju profile | `kaiju`, `profile` |
| Kaiju standardised profiles | `kaiju`, `taxpasta-standardised` |
| Kaiju top species for MultiQC custom content | `kaiju`, `multiqc-custom` |
| Kaiju Krona chart | `kaiju`, `krona` |

Notes:

- The Galaxy MultiQC wrapper has no Kaiju module, so there is no MultiQC module output; use the custom content.
- Outputs are tagged with the profiler and the kind of output: `profile` (the profiler's own output), `read-classification`, `krona`, `taxpasta-standardised` (columns `sample, taxonomy_id, name, rank, lineage, id_lineage, rank_lineage, count`), `multiqc-module` (input for the MultiQC module of the profiler) and `multiqc-custom` (top 10 species per sample as MultiQC custom content, bar chart). Intermediate datasets are hidden.
