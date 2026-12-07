# Changelog

## [1.0] - 2026-12-06

- Add MetaPhlAn, Sylph, mOTUs and Kaiju in addition to Kraken2 as taxonomy profilers
- Add Bracken for abundance re-estimation of the Kraken2 reports
- Run every profiler in its own subworkflow that can be switched on or off with a workflow input; the Bracken subworkflow is nested in the Kraken2 subworkflow, reuses the Kraken2 reports and only runs when Kraken2 runs
- Standardise Kraken2, Bracken, MetaPhlAn, mOTUs and Kaiju outputs with taxpasta, sample by sample, keeping sample names in a column
- Pass only species-level MetaPhlAn rows to taxpasta to avoid counting cumulative clade abundances several times
- Add a combined table of all profilers, a summary per taxonomic rank and a collection of abundance tables with one table per rank, the first header row names the classifier, the second the sample; in MultiQC each rank has a table and a stacked bar chart with one row per classifier and sample and the most abundant taxa as columns
- Add MultiQC for an aggregated HTML report for cross-sample and cross-tool comparisons, showing only the profilers that ran; Sylph samples are named like the other profilers; mOTUs and Kaiju get a top-species bar chart
- Decompress the reads before mOTUs, which recognises compressed files only by their file name extension, and before Kaiju, which reads uncompressed FASTQ only
- Offer the databases installed on the Galaxy server as choices for all database inputs
- Name and tag the workflow outputs by profiler (`kraken2`, `bracken`, `metaphlan`, `sylph`, `motus`, `kaiju`, `combined`) and hide intermediate datasets

## [0.1] - 2024-04-25

First release.
