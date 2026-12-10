# Changelog

## [1.0] - 2026-12-09

- Add MetaPhlAn, Sylph, mOTUs and Kaiju in addition to Kraken2 as taxonomy profilers
- Add Bracken for abundance re-estimation of the Kraken2 reports
- Run every profiler in its own subworkflow that can be switched on or off with a workflow input; the Bracken subworkflow is nested in the Kraken2 subworkflow, reuses the Kraken2 reports and only runs when Kraken2 runs
- Standardise Kraken2, Bracken, MetaPhlAn, mOTUs and Kaiju outputs with taxpasta, sample by sample, keeping sample names in a column
- Pass only species-level MetaPhlAn rows to taxpasta to avoid counting cumulative clade abundances several times
- Add a combined table of all profilers, a summary per taxonomic rank and a collection of abundance tables with one table per rank, the first header row names the classifier, the second the sample; in MultiQC each rank has a table and a stacked bar chart with one row per classifier and sample and the most abundant taxa as columns
- Add MultiQC for an aggregated HTML report for cross-sample and cross-tool comparisons, showing only the profilers that ran; Sylph samples are named like the other profilers; mOTUs and Kaiju get a top-species bar chart
- Decompress the reads before mOTUs, which recognises compressed files only by their file name extension, and before Kaiju, which reads uncompressed FASTQ only
- Offer the databases installed on the Galaxy server as choices for all database inputs
- Give every profiler subworkflow the same kinds of visible outputs: the profiler's own profile, a Krona chart, the taxpasta-standardised profiles, the inputs of the MultiQC module where MultiQC has one (Kraken2, Bracken, MetaPhlAn, Sylph) and a top-species table as MultiQC custom content (all profilers)
- Tag every output with its profiler (`kraken2`, `bracken`, `metaphlan`, `sylph`, `motus`, `kaiju`) or `combined`, and with the kind of output (`profile`, `read-classification`, `krona`, `taxpasta-standardised`, `multiqc-module`, `multiqc-custom`, `abundance-table`, `multiqc-report`); hide intermediate datasets
- Return the genome-level Sylph profile and the sylph-tax taxonomy profiles
- Pass each sample's name to MetaPhlAn and mOTUs, so that their profiles name the sample (instead of `Metaphlan_Analysis` or no name)

## [0.1] - 2024-04-25

First release.
