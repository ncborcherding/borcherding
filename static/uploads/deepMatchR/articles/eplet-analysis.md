# Eplet Analysis

## Introduction

Eplets are short amino acid sequences that form antibody-binding
epitopes on HLA molecules. They are key determinants of HLA
immunogenicity and play a crucial role in: - Predicting antibody
development risk in transplantation - Understanding patterns of HLA
sensitization - Guiding donor selection strategies

This article covers eplet-based analysis in **deepMatchR**.

## Loading the Package

``` r

library(deepMatchR)
```

## Understanding Eplets

### What are Eplets?

Eplets are small configurations of polymorphic amino acid residues on
the molecular surface of HLA molecules. They were originally defined by
the HLAMatchmaker algorithm and are catalogued in the [Eplet
Registry](https://www.epregistry.com.br/).

Key concepts:

- **Evidence Level:** Indicates how well-characterized the eplet is
  - A1/A2: Antibody-verified eplets
  - B: Theoretically predicted
  - D: Deprecated
- **Exposition:** Surface accessibility
  - High: Clearly exposed on molecular surface
  - Intermediate/Low: Less accessible
- **Reactivity:** Whether antibody binding has been confirmed

## Quantifying Eplet Mismatches

### Basic Comparison

The
[`quantifyEpletMismatch()`](https://www.borch.dev/uploads/deepMatchR/reference/quantifyEpletMismatch.md)
function calculates non-shared eplets between two alleles:

``` r

# Basic eplet comparison (A1/A2 evidence level by default)
quantifyEpletMismatch("A*01:01", "A*02:01")
#> [1] 13
```

### Filtering by Evidence Level

``` r

# Only antibody-verified eplets (A1)
quantifyEpletMismatch("A*01:01", "A*02:01", evidence_level = "A1")
#> [1] 8

# All evidence levels including theoretical
quantifyEpletMismatch("A*01:01", "A*02:01", evidence_level = NULL)
#> [1] 59
```

### Filtering by Exposition

``` r

# High-exposition eplets only
quantifyEpletMismatch("B*07:02", "B*44:02", exposition_filter = "High")
#> [1] 6
```

### Filtering by Reactivity

``` r

# Confirmed reactive eplets only
quantifyEpletMismatch("C*07:01", "C*06:02",
                      evidence_level = NULL,
                      reactivity_filter = "Confirmed")
#> [1] 9
```

## Calculating Eplet Load

For donor-recipient matching, use
[`calculateEpletLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateEpletLoad.md)
to compute total donor-specific eplets across all loci.

### Creating Genotypes

``` r

recipient <- data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02", B_2 = "B*08:01",
  DQB1_1 = "DQB1*02:02", DQB1_2 = "DQB1*03:01"
)

donor <- data.frame(
  A_1 = "A*03:01", A_2 = "A*24:02",
  B_1 = "B*44:02", B_2 = "B*51:01",
  DQB1_1 = "DQB1*06:02", DQB1_2 = "DQB1*03:01"
)

rgeno <- hlaGeno(recipient)
dgeno <- hlaGeno(donor)
```

### Total Eplet Load

``` r

calculateEpletLoad(rgeno, dgeno)
#> [1] 18
```

### Per-Locus Summary

``` r

per_locus <- calculateEpletLoad(rgeno, dgeno, return = "per_locus")
per_locus
#>   locus eplet_load
#> 1     A          4
#> 2     B          6
#> 3  DQB1          8
```

### Pairwise Allele Matrix

``` r

mB <- calculateEpletLoad(
  rgeno, dgeno,
  return = "pairwise",
  pairwise_locus = "B"
)
mB
#>          donor
#> recipient B*44:02 B*51:01
#>   B*07:02       5       4
#>   B*08:01       4       3
```

### Applying Filters

``` r

# High-exposition eplets only
calculateEpletLoad(rgeno, dgeno, exposition_filter = "High")
#> [1] 14

# Antibody-confirmed eplets only
calculateEpletLoad(rgeno, dgeno, reactivity_filter = "Confirmed")
#> [1] 18

# All evidence levels (no filter)
calculateEpletLoad(rgeno, dgeno, evidence_level = NULL)
#> [1] 77
```

## Working Backwards from a Serum

Everything above runs forwards: given two alleles, which eplets differ.
[`deconvoluteEplets()`](https://www.borch.dev/uploads/deepMatchR/reference/deconvoluteEplets.md)
runs the question backwards. Given a single-antigen bead result, which
eplets would account for the pattern of reactivity the serum actually
produced?

``` r

data(deepMatchR_example)
sab <- deepMatchR_example[["ClassI_example"]]

deconvoluteEplets(sab, cutoff = 2000, top = 8, verbose = FALSE)
#>     eplet   exposition n_alleles n_pos_with n_pos_total n_neg_with n_neg_total
#> 1    82LR         High        24         23          38          1          59
#> 2     80I         High        17         16          38          1          59
#> 3     41T         High        12         12          38          0          59
#> 4   69TNT Intermediate        34         24          38         10          59
#> 5   80TLR         High         7          7          38          0          59
#> 6   163EW Intermediate        15         11          38          4          59
#> 7 163LS/G Intermediate         5          5          38          0          59
#> 8   163LW         High        23         14          38          9          59
#>   sensitivity specificity   odds_ratio      p_value        p_adj
#> 1   0.6052632   0.9830508 8.893333e+01 2.659726e-11 1.090488e-09
#> 2   0.4210526   0.9830508 4.218182e+01 3.548649e-07 7.274731e-06
#> 3   0.3157895   1.0000000 1.226365e+17 3.798061e-06 4.253712e-05
#> 4   0.6315789   0.8305085 8.400000e+00 4.149963e-06 4.253712e-05
#> 5   0.1842105   1.0000000 5.999957e+16 9.824085e-04 8.055750e-03
#> 6   0.2894737   0.9322034 5.601852e+00 4.171587e-03 2.850584e-02
#> 7   0.1315789   1.0000000 4.025945e+16 7.788564e-03 4.561873e-02
#> 8   0.3684211   0.8474576 3.240741e+00 1.465793e-02 7.512191e-02
```

Each eplet gets a two-by-two table of beads – positive or negative,
carrying the eplet or not. `sensitivity` is the share of positive beads
it covers and `specificity` the share of negative beads it correctly
leaves out; the p-value is the one-sided Fisher exact test on that
table.

An eplet that explains a serum completely sits at sensitivity 1 and
specificity 1. In practice the top of the table is a *set* of eplets
that co-occur on the same alleles and that this panel cannot separate –
which is information rather than a failure. It says what the assay can
and cannot resolve, and nothing here establishes which eplet the
antibody actually binds.

The cut-off is the main lever. Raising it keeps only the strongest beads
positive, which usually sharpens specificity and costs sensitivity:

``` r

strict <- deconvoluteEplets(sab, cutoff = 8000, top = 5, verbose = FALSE)
strict[, c("eplet", "n_alleles", "sensitivity", "specificity", "p_value")]
#>     eplet n_alleles sensitivity specificity      p_value
#> 1     41T        12   0.5000000   1.0000000 3.793405e-09
#> 2   80TLR         7   0.2916667   1.0000000 2.694205e-05
#> 3   69TNT        34   0.6666667   0.7534247 2.880506e-04
#> 4    82LR        24   0.5416667   0.8493151 2.952016e-04
#> 5 163LS/G         5   0.2083333   1.0000000 6.595287e-04
```

`min_alleles` is worth keeping above two. An eplet carried by one or two
panel alleles cannot be told apart from the alleles themselves by this
test, so it will rank on the strength of a single bead.

``` r

deconvoluteEplets(sab, min_alleles = 15L, top = 5,
                  verbose = FALSE)[, c("eplet", "n_alleles", "sensitivity",
                                       "specificity")]
#>   eplet n_alleles sensitivity specificity
#> 1  82LR        24   0.6052632   0.9830508
#> 2   80I        17   0.4210526   0.9830508
#> 3 69TNT        34   0.6315789   0.8305085
#> 4 163EW        15   0.2894737   0.9322034
#> 5 163LW        23   0.3684211   0.8474576
```

Class II works the same way:

``` r

sab2 <- deepMatchR_example[["ClassII_example"]]
deconvoluteEplets(sab2, cutoff = 2000, top = 5,
                  verbose = FALSE)[, c("eplet", "exposition", "n_alleles",
                                       "sensitivity", "specificity")]
#>    eplet exposition n_alleles sensitivity specificity
#> 1    56E       High        18  0.78260870   1.0000000
#> 2  85GPM       High        11  0.34782609   0.9583333
#> 3 84DEAV       High        20  0.43478261   0.8611111
#> 4   31FY       High        15  0.17391304   0.8472222
#> 5    16Y        Low         3  0.04347826   0.9722222
```

## Clinical Interpretation

### Eplet Load and DSA Risk

Higher eplet mismatch loads are generally associated with increased risk
of donor-specific antibody (DSA) development. However, interpretation
should consider:

1.  **Evidence quality:** A1/A2 eplets have stronger clinical validation
2.  **Surface exposition:** High-exposition eplets are more accessible
    to antibodies
3.  **Previous sensitization:** Patient’s existing antibody profile
4.  **Immunosuppression:** Treatment protocol intensity

### Recommended Thresholds

While specific thresholds vary by center and organ type, general
guidelines suggest:

| Eplet Load | Risk Level |
|------------|------------|
| 0-10       | Low        |
| 11-20      | Moderate   |
| \>20       | High       |

> **Note:** These are general guidelines. Always consult your
> institution’s protocols.

## Function Reference

### `quantifyEpletMismatch()`

| Argument             | Default        | Description                       |
|----------------------|----------------|-----------------------------------|
| `allele1`, `allele2` | –              | Two HLA alleles to compare        |
| `evidence_level`     | `c("A1","A2")` | Filter by evidence level          |
| `exposition_filter`  | `NULL`         | Filter by surface exposition      |
| `reactivity_filter`  | `NULL`         | Filter by reactivity confirmation |

### `calculateEpletLoad()`

| Argument | Default | Description |
|----|----|----|
| `recipient`, `donor` | – | HLA genotypes from [`hlaGeno()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaGeno.md); `recipient` may instead be an `hla_pairs` object |
| `loci` | `NULL` | Restrict to specific loci |
| `evidence_level` | `c("A1","A2")` | Filter by evidence level |
| `exposition_filter` | `NULL` | Filter by surface exposition |
| `reactivity_filter` | `NULL` | Filter by reactivity confirmation |
| `direction` | `"HvG"` | `"HvG"`, `"GvH"` or `"symmetric"` |
| `return` | `"total"` | `"total"`, `"per_locus"`, or `"pairwise"` |
| `pairwise_locus` | `NULL` | Locus for pairwise matrix |

### `deconvoluteEplets()`

| Argument | Description |
|----|----|
| `sab` | A SAB result data.frame, or a path to one |
| `cutoff` | MFI at or above which a bead is positive |
| `evidence_level` | Registry evidence levels to keep |
| `min_alleles` | Drop eplets on fewer than this many panel alleles |
| `top` | Return at most this many eplets |
| `correction` | Any [`p.adjust()`](https://rdrr.io/r/stats/p.adjust.html) method, or `"none"` |

## Session Information

``` r

sessionInfo()
#> R version 4.6.2 (2026-10-29)
#> Platform: x86_64-pc-linux-gnu
#> Running under: Ubuntu 26.04.1 LTS
#> 
#> Matrix products: default
#> BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3 
#> LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.32.so;  LAPACK version 3.12.0
#> 
#> locale:
#>  [1] LC_CTYPE=C.UTF-8       LC_NUMERIC=C           LC_TIME=C.UTF-8       
#>  [4] LC_COLLATE=C.UTF-8     LC_MONETARY=C.UTF-8    LC_MESSAGES=C.UTF-8   
#>  [7] LC_PAPER=C.UTF-8       LC_NAME=C              LC_ADDRESS=C          
#> [10] LC_TELEPHONE=C         LC_MEASUREMENT=C.UTF-8 LC_IDENTIFICATION=C   
#> 
#> time zone: UTC
#> tzcode source: system (glibc)
#> 
#> attached base packages:
#> [1] stats     graphics  grDevices utils     datasets  methods   base     
#> 
#> other attached packages:
#> [1] deepMatchR_0.99.0 BiocStyle_2.40.0 
#> 
#> loaded via a namespace (and not attached):
#>  [1] sass_0.5.0          generics_0.1.4      xml2_1.6.0         
#>  [4] immReferent_1.1.1   digest_0.6.39       magrittr_2.0.5     
#>  [7] evaluate_1.0.5      grid_4.6.2          RColorBrewer_1.1-3 
#> [10] bookdown_0.48       fastmap_1.2.0       jsonlite_2.0.0     
#> [13] BiocManager_1.30.27 httr_1.4.9          rvest_1.0.5        
#> [16] scales_1.4.0        Biostrings_2.80.2   textshaping_1.1.0  
#> [19] jquerylib_0.1.4     cli_3.6.6           rlang_1.3.0        
#> [22] crayon_1.5.3        XVector_0.52.0      cachem_1.1.0       
#> [25] yaml_2.3.12         otel_0.3.0          parallel_4.6.2     
#> [28] tools_4.6.2         memoise_2.0.1       dplyr_1.2.1        
#> [31] ggplot2_4.0.4       BiocGenerics_0.58.1 vctrs_0.7.3        
#> [34] R6_2.6.1            stats4_4.6.2        lifecycle_1.0.5    
#> [37] pwalign_1.8.0       Seqinfo_1.2.0       S4Vectors_0.50.3   
#> [40] fs_2.1.0            IRanges_2.46.0      ragg_1.5.2         
#> [43] pkgconfig_2.0.3     desc_1.4.3          pkgdown_2.2.1      
#> [46] pillar_1.11.1       bslib_0.12.0        gtable_0.3.6       
#> [49] data.table_1.18.6.1 glue_1.8.1          systemfonts_1.3.4  
#> [52] xfun_0.63           tibble_3.3.1        tidyselect_1.2.1   
#> [55] knitr_1.52          farver_2.1.2        htmltools_0.5.9    
#> [58] rmarkdown_2.32      compiler_4.6.2      S7_1.0.0
```
