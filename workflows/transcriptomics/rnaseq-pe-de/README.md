# RNA-Seq Analysis: Paired-End Reads to Differential Expression

This workflow runs a complete paired-end RNA-seq analysis, from raw FASTQ files to differential expression results with visualizations. Samples and their experimental design are described once, in a Galaxy sample sheet collection. Blocking factors such as batch can be included through a custom DESeq2 design formula.

The workflow combines two IWC workflows:

- [RNA-Seq Analysis: Paired-End Read Processing and Quantification](https://iwc.galaxyproject.org/workflow/rnaseq-pe-main/) (`rnaseq-pe`) is *linked*, not copied. The subworkflow step references the published version (v1.8) through its Dockstore TRS URL, and Galaxy fetches it when the workflow is imported. Updating the read processing means bumping that link to a newer `rnaseq-pe` release.
- [RNA-Seq Differential Expression Analysis from a Sample Sheet with Visualization](https://iwc.galaxyproject.org/workflow/rnaseq-de-sample-sheet-main/) (`rnaseq-de-sample-sheet`) performs the differential expression analysis. It is embedded until it is published, and will then be linked the same way.

Importing this workflow requires Galaxy 26.1 or newer.

## Which workflow should I use?

- Use this workflow to go from paired-end FASTQ files to differential expression results in a single run.
- Use `rnaseq-pe` (or [`rnaseq-sr`](https://iwc.galaxyproject.org/workflow/rnaseq-sr-main/) for single-end reads) alone to get count tables, coverage tracks and QC without differential expression.
- Use `rnaseq-de-sample-sheet` (any design) or [`rnaseq-de`](https://iwc.galaxyproject.org/workflow/rnaseq-de-main/) (exactly two conditions) when you already have count tables.

## Inputs dataset

- **Sample sheet of paired-end reads**: A sample sheet collection of paired FASTQ files (fastqsanger or fastqsanger.gz) with these columns:
  - **Condition** (required): the primary experimental factor, e.g. `control` / `treated`.
  - **Replicate** (optional): replicate number.
  - **Batch_1**, **Batch_2**, **Batch_3** (optional): blocking factors, e.g. sequencing batch, that can be added to the design formula.
- **GTF file of annotation**: A GTF file with gene annotations, compatible with the reference genome. Ideally it should contain `gene_id`, `gene_biotype` and `gene_name` attributes, as these are used both for read counting and for annotating the differential expression results.
- **GTF with regions to exclude from FPKM normalization with Cufflinks** (optional): For instance a GTF that masks chrM. Only relevant when Cufflinks FPKM computation is enabled.

## Inputs values

- **Reference genome**: The reference genome used for STAR alignment. This field will be adapted to the genomes available for STAR on your Galaxy instance.
- **Strandedness**: Library strandedness. For stranded libraries, reverse means that the first read of a pair is complementary to the coding sequence, and forward means it has the same orientation. Used for read counting, stranded coverage and FPKM computation.
- **DESeq2 design formula**: An R formula starting with `~` built from sample sheet column names, e.g. `~ Condition` for a single factor or `~ Batch_1 + Condition` to account for a batch effect. The **last** variable is the primary factor tested.
- **Reference level** (optional): The reference level of the primary factor, e.g. `control`. It must be one of the values of the primary factor in the sample sheet. If empty, the first level encountered is used.

  The analysis reports a single contrast: one level of the primary factor (the last variable of the design formula) against the reference level. If the primary factor has more than two levels, the compared level is the first non-reference level encountered in sample sheet order; to compare other levels, reorder the samples or run the workflow again with another reference level.

- **Adjusted p-value threshold**: Genes with an adjusted p-value below this threshold are considered differentially expressed. Default: 0.05.
- **log2 fold change threshold**: Genes with an absolute log2 fold change above this value are selected as significantly differentially expressed. A log2 fold change of 1 corresponds to a 2-fold change. Default: 1.0.
- **Forward adapter** and **Reverse adapter** (optional): Adapter sequences to trim. By default, fastp overlaps both reads and only uses these sequences if R1 and R2 do not overlap. Typical values are TruSeq (`AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC` / `AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT`) and Nextera (`CTGTCTCTTATACACATCTCCGAGCCCACGAGAC` / `CTGTCTCTTATACACATCTGACGCTGCCGACGA`).
- **Use featureCounts for generating count tables**: Whether to use featureCounts instead of STAR to generate count tables.
- **Generate additional QC reports**: Whether to compute additional QC metrics: Falco, Picard MarkDuplicates, read distribution over genomic features, gene body coverage and reads per chromosome.
- **Compute StringTie FPKM**: Whether to compute FPKM/TPM values with StringTie.
- **Compute Cufflinks FPKM**: Whether to compute FPKM values with Cufflinks (can be slow).

## Processing

### Sample sheet

- The sample sheet collection is converted to a plain paired collection for processing, and to a table of sample metadata for DESeq2.
- The design formula and the reference level are checked against that table at the start of the run, alongside read processing. The check itself takes seconds, so it fails as soon as its job has run, and names the problem in its error message, if the formula uses a column that is not in the sample sheet (or the column of sample identifiers), if a sample has no value in one of the columns the formula uses, if the primary factor has fewer than two levels, or if the reference level is not a value of the primary factor. Read processing is not stopped by a failed check, so the count tables can still be used: correct the design and run `rnaseq-de-sample-sheet` on them, or cancel the invocation and start again.

### RNA-seq read processing (`rnaseq-pe`)

- Adapters and low quality bases are removed with **fastp**.
- Reads are mapped with **STAR** using ENCODE parameters. STAR also counts reads per gene and computes strand-specific normalized coverage on uniquely mapped reads.
- Optionally, **featureCounts** generates the count tables, and **Cufflinks** and/or **StringTie** compute FPKM values.
- Unstranded and stranded coverage tracks are generated in bigWig format.
- **MultiQC** aggregates the QC metrics of all tools into a single report.

### Differential expression analysis (`rnaseq-de-sample-sheet`)

- **DESeq2** performs the differential expression analysis with the design formula and the sample sheet metadata, and produces normalized counts and diagnostic plots.
- The results table is annotated with gene positions, biotypes and gene symbols from the GTF file, and filtered with the adjusted p-value and log2 fold change thresholds.
- A **volcano plot** and **heatmaps** of log-transformed normalized counts and Z-scores are generated for the significantly differentially expressed genes.

## Outputs

### RNA-seq processing

- **Counts Table**: Read counts per gene and sample (from STAR or featureCounts).
- **MultiQC HTML report** and **MultiQC stats**: Aggregated quality control report and statistics.
- **Mapped Reads**: BAM files from STAR.
- **Unstranded Coverage** and **Stranded Coverage**: Normalized coverage tracks in bigWig format.
- **Gene Abundance Estimates from StringTie**: FPKM/TPM values (when enabled).
- **Genes Expression from Cufflinks** and **Transcripts Expression from Cufflinks**: FPKM values (when enabled).

### Differential expression analysis

- **Sample sheet table**: The sample metadata from the sample sheet, as used by DESeq2.
- **Annotated DESeq2 results table**: Results for all genes, with gene annotations, fold changes and adjusted p-values.
- **Significantly differentially expressed genes**: Results passing both the adjusted p-value and the log2 fold change thresholds.
- **DESeq2 Normalized Counts**: Normalized count matrix across all samples.
- **DESeq2 Plots**: Diagnostic plots including PCA, dispersion estimates and MA plot.
- **Volcano Plot of DE genes**: Volcano plot highlighting significantly differentially expressed genes.
- **Heatmap of Z-scores** and **Heatmap of log transformed normalized counts**: Heatmaps of the significantly differentially expressed genes.

The differential expression datasets in the history are named after these outputs.

## Report

The workflow report (the *Report* tab of the workflow invocation) shows the sample sheet, a link to the MultiQC report, the table of significantly differentially expressed genes, the volcano plot and the Z-score heatmap on one page, with links to the other differential expression outputs.
