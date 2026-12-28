# RNA-Seq Differential Expression Analysis from a Sample Sheet with Visualization

This workflow runs a DESeq2 differential expression analysis on per-sample count tables, using a sample sheet and a custom design formula. It supports designs with additional blocking factors such as batch, specified through the design formula. It then annotates and filters the results and generates a volcano plot and heatmaps of the significantly differentially expressed genes.

## Which workflow should I use?

- Use this workflow when your samples are described in a sample sheet, or when your design includes extra factors (e.g. `~ Batch_1 + Condition`).
- Use [RNA-Seq Differential Expression Analysis with Visualization](https://iwc.galaxyproject.org/workflow/rnaseq-de-main/) (`rnaseq-de`) for the simple case of exactly two conditions provided as two separate collections.
- Use [RNA-Seq Analysis: Paired-End Reads to Differential Expression](https://iwc.galaxyproject.org/workflow/rnaseq-pe-de-main/) (`rnaseq-pe-de`) to go from paired-end FASTQ files to differential expression results in one run. It runs this workflow as its differential expression part.

## Inputs dataset

- **Count tables**: A list collection with one count table per sample. Gene identifiers go in the first column and counts in the second, for example as produced by featureCounts, STAR (`--quantMode GeneCounts`, after column extraction) or the [RNA-seq paired-end](https://iwc.galaxyproject.org/workflow/rnaseq-pe-main/) and [single-end](https://iwc.galaxyproject.org/workflow/rnaseq-sr-main/) IWC workflows. The element identifiers must match the sample identifiers in the sample sheet.
- **Sample sheet**: A tabular file with a header line. The first column contains the sample identifiers and the other columns contain the experimental factors, for example:

  ```
  sample      Condition  Batch_1
  SRR5085167  wt         b1
  SRR5085168  wt         b2
  SRR5085169  mut        b1
  SRR5085170  mut        b2
  ```

  The header line must not start with `#`. Column names are read by R, so they should be valid R names (letters, digits, `.` and `_`, starting with a letter). R rewrites any other character to `.`: a column named `Batch 1` becomes `Batch.1`. A Galaxy sample sheet collection can be converted to this format with the *Sample sheet to tabular* tool, with column headers enabled.
- **Gene annotation**: The same GTF file used for mapping and quantification. It is used to annotate the DESeq2 results table. Ideally, the GTF file should contain `gene_id`, `gene_biotype` and `gene_name` attributes.

## Inputs values

- **DESeq2 design formula**: An R formula starting with `~` that combines sample sheet column names, e.g. `~ Condition` or `~ Batch_1 + Condition`. The **last** variable of the formula is the primary factor used for the reported contrast.

  Interaction terms (`*` or `:`) can be used, e.g. `~ Genotype + Treatment + Genotype:Treatment`. By default the workflow still reports the contrast of the primary factor. With an interaction term that is the effect of the primary factor at the reference level of the other factors (for those, the level of the first element of the count table collection, which cannot be set), not an average effect, and `~ Condition * Batch_1` makes `Batch_1` the primary factor. To report the interaction itself, set **Model coefficient**.
- **Reference level** (optional): The level of the primary factor used as reference (denominator of the fold change), e.g. `wt` or `control`. If empty, the level of the first element of the count table collection is used, not the first row of the sample sheet. A collection sorted by sample name can then make the treated group the reference and flip the sign of every fold change, so set the reference level explicitly.
- **Target level** (optional): The level of the primary factor compared against the reference level (numerator of the fold change), e.g. `mut` or `treated`. Leave it empty when the primary factor has two levels.

  The analysis reports a single contrast: the target level of the primary factor against the reference level. A primary factor with more than two levels needs a target level or a model coefficient, otherwise DESeq2 stops with an error. The samples of the other levels stay in the model, so they contribute to the dispersion estimates, to the estimates of the other factors and to the normalized counts. To compare other levels, run the workflow again with another target or reference level. To leave samples out of the analysis, remove them from both the count table collection and the sample sheet (DESeq2 stops if a sample is in one but not the other).

- **Model coefficient** (optional): Reports a coefficient of the model instead of the target level against the reference level, for example the interaction of `~ Genotype + Treatment + Genotype:Treatment`. Give either the term as written in the design formula (`Genotype:Treatment`), which works when the term has a single coefficient (both factors have two levels), or the coefficient name (e.g. `Genotypemutant.Treatmenttreated`). DESeq2 lists the coefficient names in its job output, and in its error message when the given name is not in the model. For an interaction of two factors with two levels each, a positive log2 fold change means that the effect of the primary factor (its other level against its reference level) is higher at the non-reference level of the other factor than at its reference level. The reference level of the other factor is the level of the first element of the count table collection, so a different first sample can change the coefficient name and flip the sign: put a control sample first in the collection, and check the coefficient name in the job output. Names are case-sensitive. The target level is not used when a coefficient is given. An interaction can only be estimated when there are more samples than coefficients, so every combination of levels needs samples and at least one needs replicates.

- **Adjusted p-value threshold**: All the genes with an adjusted p-value less than this value are considered as differentially expressed. With a value of 0.05, expect 5% of false positives in the differentially expressed genes list. Default: 0.05.
- **log2 fold change threshold**: All the genes with an absolute log2 fold change (regardless of up or down regulation) above this value are selected. A log2 fold change of 3 corresponds to an absolute fold change of 8 (2³). Default: 1.0.
- **Count tables have header**: Whether the count tables have a header line. Count tables from featureCounts usually have one, while count tables from STAR do not.

## Processing

- **DESeq2** performs the differential expression analysis with the given design formula and reference level. It also produces a normalized counts table and diagnostic plots (PCA, dispersion estimates, MA plot, etc.).
- The results table is annotated with gene positions, biotypes and gene symbols from the GTF.
- The annotated results table is filtered with the adjusted p-value and log2 fold change thresholds.
- A volcano plot is generated highlighting the top 10 significantly differentially expressed genes.
- A heatmap of log-transformed normalized counts and a heatmap of Z-scores are generated for the significantly differentially expressed genes. Both are skipped when fewer than two genes pass the thresholds.

## Outputs

- **Annotated DESeq2 results table**: DESeq2 results for all genes, with gene annotations.
- **Significantly differentially expressed genes**: Annotated results filtered with the adjusted p-value and log2 fold change thresholds.
- **DESeq2 Normalized Counts**: Normalized counts of all genes in all samples.
- **DESeq2 Plots**: DESeq2 diagnostic plots (PDF).
- **Volcano Plot of DE genes**: Volcano plot of the DESeq2 results.
- **Heatmap of log transformed normalized counts** and **Heatmap of Z-scores**: Heatmaps of the significantly differentially expressed genes. Not drawn when there are fewer than two of them.

The datasets in the history are named after these outputs.

## Report

The workflow report (the *Report* tab of the workflow invocation) shows the sample sheet, the table of significantly differentially expressed genes, the volcano plot and the Z-score heatmap on one page, with links to the other outputs.
