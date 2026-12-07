# Removing Barcode Hopping with vdjHopper

## Introduction

Single-cell V(D)J libraries from several samples are usually pooled and
sequenced on the same flow cell. On patterned flow cells, a small
fraction of reads can pick up the sample index of a different library,
an effect known as **barcode hopping** or **index switching**. A hopped
read keeps its original cell barcode and UMI, so in the receiving sample
it either adds to a real cell with the same barcode or, more often,
forms a **phantom cell** that carries a clonotype from a completely
different sample.

For repertoire analysis, phantom cells cause specific problems:

- Clones look **shared between samples**, or even between individuals,
  inflating clonal overlap.
- Clonal tracking across time points or tissues picks up false matches.
- Clone sizes and diversity estimates are distorted in the receiving
  sample.

[vdjHopper](https://github.com/BorchLab/vdjHopper) finds and removes
this contamination. It uses the fact that a cell barcode plus UMI (a
**cellUMI**) is essentially unique to one library:

1.  It reads the `CB`/`UB` tags and contig assignments from each
    sample’s Cell Ranger `all_contig.bam`.
2.  It finds cellUMIs that appear in more than one sample.
3.  If one sample holds at least `contamination_threshold` of a
    cellUMI’s reads, the cellUMI is kept there and removed from the
    others. Otherwise it is removed everywhere.
4.  It carries the removals through to contigs, cells and (optionally)
    raw FASTQ files.

The cleaned output is standard 10x `filtered_contig_annotations`, so it
goes straight into
[`combineTCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineTCR.md),
[`combineBCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineBCR.md)
and
[`loadContigs()`](https://www.borch.dev/uploads/scRepertoire/reference/loadContigs.md).

## Installation

``` r

if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("BorchLab/vdjHopper")
```

## Example Data

vdjHopper includes a small synthetic dataset: three samples (`S1`, `S2`,
`S3`) built from real 10x TCR contigs, with simulated reads and **known
barcode hopping**. It has:

- **Resolvable** events, where an entire donor cell hops into the next
  sample with 1 read per UMI.
- **Ambiguous** events, where two UMIs are shared with similar read
  counts.
- Three genuine **barcode collisions**, where two real cells share a
  cell barcode but not their UMIs. These must not be flagged.

`loadExampleData()` copies the data into a temporary directory with the
same layout as a Cell Ranger VDJ run:

``` r

ex <- loadExampleData()
list.files(ex$vdj_dir, recursive = TRUE)
```

    ##  [1] "S1/outs/all_contig.bam"                 
    ##  [2] "S1/outs/all_contig.bam.bai"             
    ##  [3] "S1/outs/all_contig.fasta"               
    ##  [4] "S1/outs/filtered_contig_annotations.csv"
    ##  [5] "S2/outs/all_contig.bam"                 
    ##  [6] "S2/outs/all_contig.bam.bai"             
    ##  [7] "S2/outs/all_contig.fasta"               
    ##  [8] "S2/outs/filtered_contig_annotations.csv"
    ##  [9] "S3/outs/all_contig.bam"                 
    ## [10] "S3/outs/all_contig.bam.bai"             
    ## [11] "S3/outs/all_contig.fasta"               
    ## [12] "S3/outs/filtered_contig_annotations.csv"

``` r

# The injected ground truth
table(ex$truth$type, ex$truth$expected_removal)
```

    ##             
    ##              both recipient
    ##   ambiguous    12         0
    ##   resolvable    0       101

## Running vdjHopper

Point `runDecontamination()` at a directory with one Cell Ranger VDJ
output per sample (`<sample>/outs/all_contig.bam` and
`<sample>/outs/filtered_contig_annotations.csv`). You can also pass a
named vector of BAM files with `contigs =`.

``` r

res <- runDecontamination(ex$vdj_dir,
                          contamination_threshold = 0.8)
res
```

    ## <vdjHopperResult>
    ##   samples:               S1, S2, S3 
    ##   threshold:             0.8 
    ##   shared cellUMIs:       113 
    ##   removed cellUMI pairs: 125 
    ##   reads removed:         256 
    ##   contigs:               321 -> 291

The result holds the raw contig tables (`res$contigs_raw`) and the
cleaned ones (`res$contigs`), which are named lists ready for
scRepertoire.

## Quality Control

### Per-Sample Summary

``` r

summarizeContamination(res)
```

    ##   sample n_reads n_cell_umis n_shared_cell_umis n_removed_cell_umis
    ## 1     S1    3114         482                 69                  37
    ## 2     S2    3316         521                 80                  40
    ## 3     S3    3017         476                 77                  48
    ##   n_reads_removed pct_reads_removed n_contigs n_contigs_removed n_cells
    ## 1              86             2.762       109                10      56
    ## 2              80             2.413       109                10      56
    ## 3              90             2.983       103                10      53
    ##   n_cells_lost
    ## 1            6
    ## 2            6
    ## 3            6

``` r

plotContaminationSummary(res)
```

![](vdjHopper_files/figure-html/qc_summary_plot-1.png)

### Direction of Hopping

`hoppingMatrix()` and `plotHoppingMatrix()` count hopped cellUMIs by the
sample they came from (rows) and the sample they were removed from
(columns):

``` r

plotHoppingMatrix(res)
```

![](vdjHopper_files/figure-html/qc_matrix-1.png)

### Choosing a Threshold

For each shared cellUMI, `plotSwapFraction()` shows the fraction of its
reads in the dominant sample. True hopping events pile up near 1. Values
near `1 / n_samples` cannot be assigned to a source. Choose a
`contamination_threshold` that separates the two groups.

``` r

plotSwapFraction(res)
```

![](vdjHopper_files/figure-html/qc_swap-1.png)

## Using Cleaned Contigs in scRepertoire

The cleaned contig list goes directly into
[`combineTCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineTCR.md).
To see the effect, we combine both the raw and the cleaned contigs:

``` r

combined.raw <- combineTCR(res$contigs_raw,
                           samples = names(res$contigs_raw))

combined.clean <- combineTCR(res$contigs,
                             samples = names(res$contigs))

# Number of cells per sample before and after cleaning
rbind(raw = sapply(combined.raw, nrow),
      clean = sapply(combined.clean, nrow))
```

    ##       S1 S2 S3
    ## raw   56 56 53
    ## clean 50 50 47

### Shared Clones Between Samples

In this dataset, every clone that looks shared between samples comes
from barcode hopping.
[`clonalOverlap()`](https://www.borch.dev/uploads/scRepertoire/reference/clonalOverlap.md)
with `method = "raw"` counts the clones shared between each pair of
samples:

``` r

clonalOverlap(combined.raw,
              clone.call = "strict",
              method = "raw") +
  ggplot2::ggtitle("Before vdjHopper")
```

![](vdjHopper_files/figure-html/overlap_raw-1.png)

``` r

clonalOverlap(combined.clean,
              clone.call = "strict",
              method = "raw") +
  ggplot2::ggtitle("After vdjHopper")
```

![](vdjHopper_files/figure-html/overlap_clean-1.png)

### Clonal Composition

Removing phantom cells also changes the clone counts within each sample:

``` r

quant.raw <- clonalQuant(combined.raw,
                         clone.call = "strict",
                         export.table = TRUE)
quant.clean <- clonalQuant(combined.clean,
                           clone.call = "strict",
                           export.table = TRUE)

quant <- rbind(data.frame(quant.raw, data = "raw"),
               data.frame(quant.clean, data = "cleaned"))
quant$data <- factor(quant$data, levels = c("raw", "cleaned"))

ggplot2::ggplot(quant, ggplot2::aes(x = values, y = contigs, fill = data)) +
  ggplot2::geom_col(position = "dodge") +
  ggplot2::scale_fill_manual(values = c(raw = "grey60", cleaned = "#2166ac")) +
  ggplot2::labs(x = NULL, y = "Unique clones", fill = NULL) +
  ggplot2::theme_classic()
```

![](vdjHopper_files/figure-html/quant-1.png)

### Loading from Disk

To keep the standard
[`loadContigs()`](https://www.borch.dev/uploads/scRepertoire/reference/loadContigs.md)
workflow, write the cleaned tables to disk with `cleanContigs()`, which
puts them in the same layout Cell Ranger uses:

``` r

cell.umis <- extractCellUMIs(ex$bams)
removals <- resolveContaminants(identifyContaminants(cell.umis))

out.dir <- file.path(tempdir(), "vdjHopper_contigs")
cleaned <- cleanContigs(cell.umis,
                        removals,
                        ex$contigs,
                        output_dir = out.dir)

contig.list <- loadContigs(input = out.dir,
                           format = "10X")
names(contig.list)
```

    ## NULL

## Flagging Phantom Cells in Single-Cell Objects

Phantom cells are also present in the gene-expression library, because
the same barcodes were called as cells. `getCellHopping()` returns one
row per cell, keyed `<sample>_<barcode>`, the same barcode format used
by
[`combineTCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineTCR.md)
and
[`combineExpression()`](https://www.borch.dev/uploads/scRepertoire/reference/combineExpression.md):

``` r

hop <- getCellHopping(res)
head(hop[order(-hop$frac_removed), ])
```

    ##                                     barcode sample       cell_barcode n_umis
    ## S1_ACTTTCAAGCTCCTTC-1 S1_ACTTTCAAGCTCCTTC-1     S1 ACTTTCAAGCTCCTTC-1      9
    ## S1_CTCCTAGGTCAGGACA-1 S1_CTCCTAGGTCAGGACA-1     S1 CTCCTAGGTCAGGACA-1      6
    ## S1_GCTGCGATCTGCTGTC-1 S1_GCTGCGATCTGCTGTC-1     S1 GCTGCGATCTGCTGTC-1      2
    ## S2_AAGGTTCAGGCCGAAT-1 S2_AAGGTTCAGGCCGAAT-1     S2 AAGGTTCAGGCCGAAT-1      2
    ## S2_ATAACGCGTCAGATAA-1 S2_ATAACGCGTCAGATAA-1     S2 ATAACGCGTCAGATAA-1      9
    ## S2_CTTTGCGCACTGAAGG-1 S2_CTTTGCGCACTGAAGG-1     S2 CTTTGCGCACTGAAGG-1      8
    ##                       n_umis_removed frac_removed n_contigs n_contigs_removed
    ## S1_ACTTTCAAGCTCCTTC-1              9            1         2                 2
    ## S1_CTCCTAGGTCAGGACA-1              6            1         2                 2
    ## S1_GCTGCGATCTGCTGTC-1              2            1         1                 1
    ## S2_AAGGTTCAGGCCGAAT-1              2            1         1                 1
    ## S2_ATAACGCGTCAGATAA-1              9            1         2                 2
    ## S2_CTTTGCGCACTGAAGG-1              8            1         2                 2
    ##                       all_contigs_removed
    ## S1_ACTTTCAAGCTCCTTC-1                TRUE
    ## S1_CTCCTAGGTCAGGACA-1                TRUE
    ## S1_GCTGCGATCTGCTGTC-1                TRUE
    ## S2_AAGGTTCAGGCCGAAT-1                TRUE
    ## S2_ATAACGCGTCAGATAA-1                TRUE
    ## S2_CTTTGCGCACTGAAGG-1                TRUE

``` r

table(sample = hop$sample,
      phantom = hop$all_contigs_removed)
```

    ##       phantom
    ## sample FALSE TRUE
    ##     S1    50    6
    ##     S2    50    6
    ##     S3    47    6

You can add the table to a Seurat object (or the `colData()` of a
`SingleCellExperiment`) to flag, inspect or remove these barcodes before
calling
[`combineExpression()`](https://www.borch.dev/uploads/scRepertoire/reference/combineExpression.md):

``` r

seurat.obj <- Seurat::AddMetaData(seurat.obj, metadata = hop)

# Remove phantom cells before attaching clones
seurat.obj <- subset(seurat.obj, subset = all_contigs_removed %in% c(FALSE, NA))

seurat.obj <- combineExpression(combined.clean,
                                seurat.obj,
                                clone.call = "strict")
```

## Optional: Recovering Missing Chains

Cells often have only one chain detected. `pairChains()` estimates
chain-pair frequencies from fully paired cells with an
Expectation-Maximization algorithm, and imputes a missing partner only
when it has been seen with that chain in several paired cells
(`min_support`) with high posterior probability (`min_posterior`):

``` r

pairs <- pairChains(res$contigs,
                    chain_type = "TCR")
table(pairs$status)
```

    ## 
    ## imputed  paired 
    ##       3     144

With `output = "contigs"`, the imputed chains are added to the contig
tables (flagged `imputed = TRUE`, with 0 UMIs) so they can be combined
as usual:

``` r

paired.contigs <- pairChains(res$contigs,
                             output = "contigs")

combined.paired <- combineTCR(paired.contigs,
                              samples = names(paired.contigs))
```

## Optional: Cleaning Raw FASTQ Files

If you would rather rerun `cellranger vdj` on decontaminated reads, give
`fastq_dir` and `output_dir`. Every read of a removed cellUMI is dropped
from all of the sample’s FASTQ files (R1, R2, …), so mates stay in sync:

``` r

runDecontamination("path/to/vdj",
                   fastq_dir = "path/to/fastqs",
                   output_dir = "path/to/output")
```

For more details, including IgBLAST re-annotation of contigs, see the
[vdjHopper repository](https://github.com/BorchLab/vdjHopper).

## Session Info

``` r

sessionInfo()
```

    ## R version 4.6.2 (2026-10-29)
    ## Platform: x86_64-pc-linux-gnu
    ## Running under: Ubuntu 26.04.1 LTS
    ## 
    ## Matrix products: default
    ## BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3 
    ## LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.32.so;  LAPACK version 3.12.0
    ## 
    ## locale:
    ##  [1] LC_CTYPE=C.UTF-8       LC_NUMERIC=C           LC_TIME=C.UTF-8       
    ##  [4] LC_COLLATE=C.UTF-8     LC_MONETARY=C.UTF-8    LC_MESSAGES=C.UTF-8   
    ##  [7] LC_PAPER=C.UTF-8       LC_NAME=C              LC_ADDRESS=C          
    ## [10] LC_TELEPHONE=C         LC_MEASUREMENT=C.UTF-8 LC_IDENTIFICATION=C   
    ## 
    ## time zone: UTC
    ## tzcode source: system (glibc)
    ## 
    ## attached base packages:
    ## [1] stats     graphics  grDevices utils     datasets  methods   base     
    ## 
    ## other attached packages:
    ## [1] scRepertoire_2.11.1 ggplot2_4.0.5       vdjHopper_0.99.0   
    ## 
    ## loaded via a namespace (and not attached):
    ##   [1] bitops_1.1-0                gridExtra_2.3.1            
    ##   [3] rlang_1.3.0                 magrittr_2.0.5             
    ##   [5] otel_0.3.0                  matrixStats_1.5.0          
    ##   [7] compiler_4.6.2              systemfonts_1.3.5          
    ##   [9] vctrs_0.7.3                 reshape2_1.4.5             
    ##  [11] ggalluvial_0.12.6           quantreg_6.1               
    ##  [13] stringr_1.6.0               crayon_1.5.3               
    ##  [15] pkgconfig_2.0.3             fastmap_1.2.0              
    ##  [17] XVector_0.52.0              labeling_0.4.3             
    ##  [19] ggraph_2.2.2                Rsamtools_2.28.0           
    ##  [21] rmarkdown_2.32              ragg_1.5.2                 
    ##  [23] MatrixModels_0.5-4          purrr_1.2.2                
    ##  [25] xfun_0.63                   cachem_1.1.0               
    ##  [27] jsonlite_2.0.0              DelayedArray_0.38.2        
    ##  [29] BiocParallel_1.46.0         tweenr_2.0.3               
    ##  [31] parallel_4.6.2              R6_2.6.1                   
    ##  [33] bslib_0.12.0                stringi_1.8.9              
    ##  [35] RColorBrewer_1.1-3          parallelly_1.50.0          
    ##  [37] GenomicRanges_1.64.0        jquerylib_0.1.4            
    ##  [39] Rcpp_1.1.2                  Seqinfo_1.2.0              
    ##  [41] SummarizedExperiment_1.42.0 knitr_1.52                 
    ##  [43] future.apply_1.21.0         iNEXT_3.0.2                
    ##  [45] IRanges_2.46.0              Matrix_1.7-6               
    ##  [47] splines_4.6.2               igraph_2.3.4               
    ##  [49] tidyselect_1.2.1            abind_1.4-8                
    ##  [51] yaml_2.3.12                 viridis_0.6.5              
    ##  [53] codetools_0.2-20            listenv_1.1.0              
    ##  [55] lattice_0.23-1              tibble_3.3.1               
    ##  [57] plyr_1.8.9                  Biobase_2.72.0             
    ##  [59] withr_3.0.3                 S7_1.0.1                   
    ##  [61] evaluate_1.0.5              future_1.83.0              
    ##  [63] desc_1.4.3                  survival_3.8-12            
    ##  [65] polyclip_1.10-7             Biostrings_2.80.2          
    ##  [67] pillar_1.11.1               MatrixGenerics_1.24.0      
    ##  [69] stats4_4.6.2                generics_0.1.4             
    ##  [71] sp_2.2-4                    S4Vectors_0.50.3           
    ##  [73] scales_1.4.0                globals_0.20.0             
    ##  [75] immApex_1.7.2               glue_1.8.1                 
    ##  [77] tools_4.6.2                 data.table_1.18.6.1        
    ##  [79] SparseM_1.84-2              fs_2.1.0                   
    ##  [81] graphlayouts_1.3.0          dotCall64_1.2              
    ##  [83] tidygraph_1.3.1             grid_4.6.2                 
    ##  [85] tidyr_1.3.2                 SingleCellExperiment_1.34.0
    ##  [87] ggforce_0.6.0               cli_3.6.6                  
    ##  [89] textshaping_1.1.0           spam_2.11-4                
    ##  [91] S4Arrays_1.12.1             viridisLite_0.4.3          
    ##  [93] ggdendro_0.2.0              dplyr_1.2.1                
    ##  [95] gtable_0.3.6                sass_0.5.0                 
    ##  [97] digest_0.6.39               progressr_1.1.0            
    ##  [99] BiocGenerics_0.58.1         SparseArray_1.12.3         
    ## [101] ggrepel_0.9.8               rjson_0.2.23               
    ## [103] htmlwidgets_1.6.4           SeuratObject_5.4.0         
    ## [105] farver_2.1.2                memoise_2.0.1              
    ## [107] htmltools_0.5.9             pkgdown_2.2.1              
    ## [109] lifecycle_1.0.5             MASS_7.3-66
