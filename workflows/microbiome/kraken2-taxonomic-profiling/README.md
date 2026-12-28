# Kraken2 and Bracken Taxonomic Profiling

This workflow performs taxonomic profiling of quality-controlled, host-removed metagenomic short reads with Kraken2, optionally re-estimates the abundances with Bracken, standardises the profiles with taxpasta and generates Krona charts.

It is the profiler subworkflow of the IWC *Metagenomic Taxonomic Community Profiling* workflow (`microbiome/metagenomic-taxonomy-profiling`), which runs several profilers side by side and combines their results. Use this workflow to run Kraken2 on its own.

## Inputs

- **Metagenomic reads after quality control and host removal**: Paired collection (list:paired) of quality-controlled, host-removed metagenomic short reads in fastqsanger or fastqsanger.gz format. The element identifiers are used as sample names. Reads must already be quality controlled and cleaned of host/contaminant reads, for example with the IWC *Host or contamination removal on short reads* workflow.
- **Kraken2 database**: Kraken2 database installed on the Galaxy server, e.g. `k2_minusb_20210517`. The content of the pre-built RefSeq databases is described in [Ben Langmead's AWS indexes](https://benlangmead.github.io/aws-indexes/k2).
- **NCBI taxonomy**: NCBI taxonomy version used by taxpasta to add names, ranks and lineages. Ideally it matches the taxonomy used to build the Kraken2 database.
- **Run Bracken**: switch the Bracken re-estimation on or off.
- **Bracken database**: k-mer distribution built from the same Kraken2 database and for the read length of the input reads. It must be selected even when Bracken is off; it is then not used.
- **Bracken taxonomic level**: rank at which Bracken re-estimates abundances: `D`, `P`, `C`, `O`, `F`, `G`, `S` (species, default), `S1` or `S2`.

Database inputs offer the databases installed on the Galaxy server.

## Workflow overview

1. **Kraken2** assigns each read pair to a taxon by k-mer matching against the selected database and writes a classification and a report per sample.
2. **Krona** chart of the Kraken2 reports of all samples (via KrakenTools `kreport2krona`).
3. **taxpasta** standardises each Kraken2 report with the NCBI taxonomy (taxon name, rank and lineages); the samples are joined into one table with a `sample` column.
4. Optional nested **Bracken** subworkflow (input *Run Bracken*): re-estimates the abundances from the Kraken2 reports at the selected rank, with a Krona chart, a Kraken-style report and a taxpasta-standardised table. Bracken reuses the Kraken2 reports, Kraken2 is not run a second time.

## Comparison with similar workflows

- **Metagenomic Taxonomic Community Profiling** (`microbiome/metagenomic-taxonomy-profiling`, [iwc#1063](https://github.com/galaxyproject/iwc/pull/1063)): runs this subworkflow together with the other profilers (Kraken2 and Bracken, MetaPhlAn, Sylph, mOTUs, Kaiju) on the same reads and combines their results into one standardised table, abundance tables and one MultiQC report. Use it to compare profilers; use this workflow if you only need Kraken2.
- **MetaPhlAn Taxonomic Profiling**, **Sylph Taxonomic Profiling**, **mOTUs Taxonomic Profiling**, **Kaiju Taxonomic Profiling**: the other standalone profiler workflows have the same kinds of outputs and tags (see below), so their results can be compared and combined.
- **Taxonomy Profiling and Visualisation with Krona** (`microbiome/pathogen-identification/taxonomy-profiling-and-visualization-with-krona`): also runs Kraken2 with a Krona chart, but on pre-processed Nanopore reads, as part of the PathoGFAIR pathogen detection workflows. It has no Bracken re-estimation, taxpasta standardisation or MultiQC outputs.

## Outputs

| Output | Tags |
| --- | --- |
| Kraken2 read classification | `kraken2`, `read-classification` |
| Kraken2 report | `kraken2`, `profile` |
| Bracken report | `bracken`, `profile` |
| Bracken Kraken-style report | `bracken` |
| Bracken Krona chart | `bracken`, `krona` |
| Bracken reports for MultiQC module | `bracken`, `multiqc-module` |
| Bracken standardised profiles | `bracken`, `taxpasta-standardised` |
| Bracken top species for MultiQC custom content | `bracken`, `multiqc-custom` |
| Kraken2 Krona chart | `kraken2`, `krona` |
| Kraken2 standardised profiles | `kraken2`, `taxpasta-standardised` |
| Kraken2 reports for MultiQC module | `kraken2`, `multiqc-module` |
| Kraken2 top species for MultiQC custom content | `kraken2`, `multiqc-custom` |

Notes:

- The Bracken outputs are only created when *Run Bracken* is on. The Bracken reports for the MultiQC module have a `_Bracken` suffix on the sample names, so that they can be shown next to the Kraken2 reports in the same MultiQC Kraken module.
- The Kraken2 reports for the MultiQC module are the Kraken2 reports themselves (no job is run).
- Outputs are tagged with the profiler and the kind of output: `profile` (the profiler's own output), `read-classification`, `krona`, `taxpasta-standardised` (columns `sample, taxonomy_id, name, rank, lineage, id_lineage, rank_lineage, count`), `multiqc-module` (input for the MultiQC module of the profiler) and `multiqc-custom` (top 10 species per sample as MultiQC custom content, bar chart). Intermediate datasets are hidden.
