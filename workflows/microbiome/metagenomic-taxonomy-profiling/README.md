# Metagenomic Taxonomic Community Profiling

This workflow performs taxonomic profiling of quality-controlled, host-removed metagenomic short reads with a selectable set of profilers, standardises their outputs with taxpasta, combines all profiles into tables summarised per taxonomic rank, and generates Krona charts and a MultiQC report.

Each profiler runs in its own subworkflow and can be switched on or off with a workflow input. The Bracken subworkflow is nested in the Kraken2 subworkflow, so it reuses the Kraken2 reports and can only run when Kraken2 runs:

| Profiler | Approach | Taxonomy |
| --- | --- | --- |
| **Kraken2** | k-mer matching against genomes | NCBI |
| **Bracken** | re-estimation of the Kraken2 abundances (reuses the Kraken2 reports, Kraken2 is not run a second time) | NCBI |
| **MetaPhlAn** | clade-specific marker genes | NCBI identifiers of the marker database |
| **Sylph** | k-mer containment against genome sketches, with sylph-tax | depends on the database (e.g. GTDB) |
| **mOTUs** | universal single-copy marker genes | NCBI |
| **Kaiju** | protein-level matches of translated reads against a protein database | NCBI |

## Inputs

### Reads

- **Metagenomic reads after quality control and host removal**: a paired collection (`list:paired`) of metagenomic short reads in `fastqsanger` or `fastqsanger.gz` format. Reads must already be quality controlled and cleaned of host/contaminant reads, for example with the IWC *Host or contamination removal on short reads* workflow. The element identifiers are used as sample names in all profiles and reports.

### Choosing the profilers

- **Run Kraken2**, **Run Bracken**, **Run MetaPhlAn**, **Run Sylph**, **Run mOTUs**, **Run Kaiju**: switch each profiler on (default) or off. Bracken only runs when Kraken2 runs too. At least one profiler must be switched on.

### Reference databases

All database inputs are the identifiers of databases installed on the Galaxy server (the workflow form only offers the values accepted by the connected tool). A database must be selected even when the corresponding profiler is switched off; it is then not used.

- **Kraken2 database**: e.g. `k2_minusb_20210517`. The content of the pre-built RefSeq databases is described in [Ben Langmead's AWS indexes](https://benlangmead.github.io/aws-indexes/k2).
- **Bracken database**: k-mer distribution built from the same Kraken2 database as above and for the read length of the input reads; otherwise the re-estimation is not valid.
- **Bracken taxonomic level**: rank at which Bracken re-estimates abundances: `D`, `P`, `C`, `O`, `F`, `G`, `S` (species, default), `S1` or `S2`.
- **MetaPhlAn database**: MetaPhlAn marker gene database (e.g. a CHOCOPhlAn SGB database).
- **Sylph database** and **Sylph taxonomy metadata**: Sylph genome sketch database and the matching sylph-tax metadata (e.g. GTDB metadata for a GTDB genome database).
- **mOTUs database**: mOTUs database (e.g. version 3.1.0).
- **Kaiju database**: Kaiju database (e.g. viral genomes from NCBI RefSeq for tests, `refseq`, `nr` or `nr_euk` for real data).
- **NCBI taxonomy**: NCBI taxonomy version used by taxpasta to add names, ranks and lineages to the standardised profiles. Ideally it matches the taxonomy used to build the profiler databases.

## Workflow overview

1. **Profiling**, one subworkflow per selected profiler, each also producing a **Krona** chart. For mOTUs and Kaiju, the reads are decompressed first: mOTUs recognises compressed files only by their `.gz` file name extension, and Kaiju reads uncompressed FASTQ only. Kaiju classifications are summarised per sample at species level with kaiju2table.
2. **Standardisation** with **taxpasta** of the Kraken2, Bracken, MetaPhlAn, mOTUs and Kaiju profiles, one sample at a time, adding taxon name, rank and full lineages. Samples are then joined with their names in a `sample` column (no header manipulation, so columns cannot be shifted). Two profiler-specific preparation steps make the standardised values comparable:
   - MetaPhlAn reports a cumulative abundance for every rank (kingdom ... SGB). Only the species rows (and the unclassified fraction) are passed to taxpasta, so that the same reads are not counted several times and SGB rows (which have no NCBI identifier) are not added to the unclassified fraction.
   - mOTUs relative abundances are converted to integer parts per million, as taxpasta does for MetaPhlAn.
   - Sylph profiles (GTDB taxonomy) are converted to the same columns with the GTDB lineage.
3. **Combination** of the standardised profiles of all profilers that ran into one table, then **summary per taxonomic rank**: the abundances of each profiler are summed up to domain, phylum, class, order, family, genus and species and expressed as percentage of the profile of each sample (including an "unassigned at this rank" row).
4. **Abundance tables per rank**: for each rank from domain to species, a table with one row per taxon name and one column per profiler and sample, sorted by decreasing mean percentage. The first header row names the classifier, the second the sample. They are returned as a collection with one element per rank.
5. **MultiQC** report with the Kraken2 and Bracken (Kraken module, Bracken samples have a `_Bracken` suffix), MetaPhlAn and Sylph modules, plus a bar chart of the 10 most abundant species for mOTUs and for Kaiju (which have no MultiQC module in the Galaxy MultiQC wrapper), and, for each rank, a table and a stacked bar chart covering all profilers, with one row per classifier and sample (the table has the classifier and the sample in their own columns and shows the 20 most abundant taxa of the rank, the bar chart the 10 most abundant; all other taxa and the unassigned fraction are summed up in their own columns). Sylph samples are named like the other profilers so that they share one row in the General Statistics. Only the profilers that ran are shown.

## Outputs

Every profiler subworkflow returns the same kinds of outputs (only when the profiler ran), tagged with the profiler (`kraken2`, `bracken`, `metaphlan`, `sylph`, `motus`, `kaiju`) and the kind of output:

| Kind (tag) | Kraken2 | Bracken | MetaPhlAn | Sylph | mOTUs | Kaiju |
| --- | --- | --- | --- | --- | --- | --- |
| Profile (`profile`) | Kraken2 report | Bracken report | MetaPhlAn profile | Sylph profile (one row per genome) | mOTUs profile | Kaiju profile (kaiju2table, species) |
| Krona chart (`krona`) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Standardised profiles (`taxpasta-standardised`) | ✓ | ✓ | ✓ | ✓ (taxpasta columns, see below) | ✓ | ✓ |
| MultiQC module input (`multiqc-module`) | Kraken2 reports | Bracken reports (`_Bracken` sample suffix) | MetaPhlAn profiles | Sylph taxonomy profiles (sylph-tax) | – | – |
| MultiQC custom content (`multiqc-custom`): top 10 species per sample | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Per-read classification (`read-classification`) | ✓ | – | – | – | – | ✓ |

Further profiler-specific outputs: the Bracken Kraken-style report and the Sylph merged profile (one column per sample). The standardised profiles have the columns `sample, taxonomy_id, name, rank, lineage, id_lineage, rank_lineage, count`. They are made with taxpasta, except for Sylph, which taxpasta does not support: the sylph-tax profiles are converted to the same columns with the lineage of the Sylph database (e.g. GTDB). The MultiQC report uses the module inputs and the mOTUs and Kaiju custom content.

Outputs combining all profilers (tag `combined`):

- **Standardised profiles of all classifiers**: the standardised tables of all profilers that ran, with a `classifier` column.
- **Abundances per taxonomic rank**: long table `classifier, sample, rank, taxonomy_id, name, count, percentage`.
- **Abundance tables per rank**: collection with one wide table of percentages per rank (`domain`, `phylum`, `class`, `order`, `family`, `genus`, `species`), one column per profiler and sample, with the classifier on the first and the sample on the second header row.
- **MultiQC report**.

Counts are not comparable between profilers (reads for Kraken2, Bracken and Kaiju, parts per million of the relative abundance for MetaPhlAn, mOTUs and Sylph); use the percentages to compare profilers. Kraken2, Bracken, MetaPhlAn, mOTUs and Kaiju use NCBI taxon names, Sylph uses the names of its database (e.g. GTDB), so the same organism can appear under different names (e.g. *Proteobacteria* and *Pseudomonadota*).

## Comparison with similar workflows

- **Metagenomics Taxonomic and Antibiotic Resistance Gene (ARG) Profiling** (`microbiome/metagenomic-raw-reads-amr-analysis`): profiles taxonomy with Sylph only and focuses on antibiotic resistance gene prediction. Use it when ARG profiling is the main goal.
- **MAGs taxonomy annotation** (`microbiome/mags-taxonomy-annotation`): assigns taxonomy to assembled metagenome-assembled genomes, not to reads.
