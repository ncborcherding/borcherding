# Modeling Clonal Trajectories with immSterna

## Getting Started

Longitudinal repertoire data is irregularly sampled, ragged, and varies
by orders of magnitude in sequencing depth. **immSterna** decomposes the
frequency trajectory of every clone into a small library of basis
functions of continuous time that are shared across all clones:

``` math
\mu_i(t) = s_i \sum_{k=1}^{K} \beta_{ik}\, b_k(t)
```

Here $`b_k`$ is a basis curve shared by every clone, $`\beta_i`$ is a
vector of weights on the simplex, and $`s_i`$ is the clone’s amplitude.
Shape and size are separated on purpose: $`\beta_i`$ says what a clone’s
trajectory looks like and $`s_i`$ says how big it is.

Two engines sit behind one interface:

- `engine = "sterna"` is a rebuilt model with a negative binomial count
  likelihood, sequencing depth as a log offset, an identifiable spline
  basis, and group-level tests that hold their nominal level when clones
  are nested within subjects.
- `engine = "decomptcr"` reproduces the published DecompTCR code path,
  so a published result can be reproduced directly.

immSterna handles irregular sampling without binning, and it supports
B-cell receptor data through clonal lineages rather than exact
sequences.

More information is available at the [immSterna GitHub
Repo](https://github.com/BorchLab/immSterna).

### Citation

immSterna is an R port and rebuild of DecompTCR. If you use immSterna,
please also cite the original method:

- **DecompTCR**: Shi, Nazaret and Azizi. *Nature Immunology* (2026).
  [doi:10.1038/s41590-026-02631-2](https://doi.org/10.1038/s41590-026-02631-2)

### Installation

``` r

devtools::install_github("BorchLab/immSterna")
```

## Integration with scRepertoire

`combineTrajectories()` turns repertoire data into a `TrajectorySet`,
the single representation every engine reads. It accepts the output of
[`combineTCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineTCR.md)
or
[`combineBCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineBCR.md)
directly, as well as Seurat and SingleCellExperiment objects with clonal
information attached by
[`combineExpression()`](https://www.borch.dev/uploads/scRepertoire/reference/combineExpression.md),
or a bulk long table.

Nothing is inferred: every column is read because you named it, and a
missing one is an error rather than a guess. For a scRepertoire list,
the list names are the samples, and the sample-level time and subject
come from a `sample.meta` table keyed by those names.
`depth.by = "cells"` uses the number of cells with a receptor in each
sample as the denominator, which is the correct one for single-cell
frequencies.

The scRepertoire example data (`contig_list`) pairs blood and lung
samples rather than following patients over time, so the code below
shows the pattern for a longitudinal cohort without running it:

``` r

combined.TCR <- combineTCR(contig_list,
                           samples = c("PT1_d0", "PT1_d30", "PT1_d90",
                                       "PT2_d0", "PT2_d30", "PT2_d90"))

# One row per sample, named as in combined.TCR
meta <- data.frame(subject   = rep(c("PT1", "PT2"), each = 3),
                   day       = rep(c(0, 30, 90), times = 2),
                   condition = rep(c("stable", "rejecting"), each = 3),
                   row.names = names(combined.TCR))

tr <- combineTrajectories(
  combined.TCR,
  clone.key   = cloneKey("exact", clone.call = "CTaa", scope.by = "subject"),
  time.by     = "day",
  sample.meta = meta,
  depth.by    = "cells",
  group.by    = c("condition", "subject")
)
```

`scope.by = "subject"` says that the same CDR3 in two subjects is two
trajectories, not one. By default, `combineTrajectories()` keeps clones
seen at two or more timepoints, as the published method does, and
reports how many it removed; `min.timepoints = 1` keeps everything.

### The Three Observation States

A clone-sample pair is one of three things, and conflating the last two
is the most common error in this kind of analysis:

| state | meaning |
|----|----|
| `count > 0` | observed, carrying its depth |
| `count == 0` inside the clone’s block | looked for and not found, which is informative in proportion to depth |
| outside the block | never sampled, contributing nothing |

## Building a Trajectory Set

To show the full workflow, we simulate a small cohort: six subjects, 25
clones each, sampled at five irregular time points, with three of the
subjects in a “rejecting” condition that shifts usage of the first
component.

``` r

tr <- simulateTrajectories(
  n.group = 6,
  n.clone = 25,
  K = 3,
  times = c(0, 30, 90, 180, 365),
  condition = rep(c("stable", "rejecting"), each = 3),
  condition.effect = c(1.2, 0, 0),
  seed = 1
)
tr
```

    ## class: TrajectorySet 
    ## dim: 131 24 
    ## metadata(2): provenance truth
    ## assays(1): count
    ## rownames(131): g01|c0001 g01|c0002 ... g06|c0024 g06|c0025
    ## rowData names(5): .block clone nTimepoints nObserved totalCount
    ## colnames(24): g01_t0 g02_t0 ... g04_t365 g05_t365
    ## colData names(6): time .depth ... depth condition

## Fitting

`runSterna()` fits the decomposition. `lambda` (the smoothing weight)
and `seed` have no defaults: a factorization of this kind is only weakly
identified, so an unseeded fit is not reproducible, and bases fitted at
two different smoothing weights are two different estimates.

``` r

fit <- runSterna(tr,
                 n.basis = 3,
                 lambda = 0.1,
                 seed = 1)
fit
```

Counts enter a negative binomial likelihood with each sample’s depth as
a log offset. A clone missing from a shallow sample costs almost
nothing, while the same absence from a deep sample is strong evidence.
The per-clone shape weights and amplitudes are random effects,
integrated out by the Laplace approximation.

## Visualizing the Decomposition

`plotBasis()` shows the shared basis curves over continuous time:

``` r

plotBasis(fit)
```

![](immSterna_files/figure-html/basis-1.png)

`plotTrajectory()` overlays the fitted mean trajectory on the observed
frequencies for the largest clones:

``` r

plotTrajectory(fit, top = 6)
```

![](immSterna_files/figure-html/trajectories-1.png)

`plotWeightHeatmap()` shows each clone’s weights across the components:

``` r

plotWeightHeatmap(fit)
```

![](immSterna_files/figure-html/heatmap-1.png)

`plotCloneFlow()` shows how the top clones distribute across components:

``` r

plotCloneFlow(fit, top = 30)
```

![](immSterna_files/figure-html/flow-1.png)

Every plotting function takes `export.table = TRUE` and returns the data
it would have drawn, so the numbers behind a panel can be checked
directly.

### What the Basis Does and Does Not Identify

A shared non-negative decomposition with simplex weights is identified
only up to the convex hull of the weights that actually occur. Two quite
different-looking sets of basis curves can produce the same mean
trajectory for every clone. In simulation, mean trajectories are
recovered at a log-scale correlation of 0.93 and amplitudes at 0.96,
while the worst-matched individual basis component can be recovered
poorly. **Read the fitted trajectories with confidence; read an
individual component with care.**

When the model is given more components than the data support, the
weights can collapse onto the prior mean. `runSterna()` warns when that
happens.

## Choosing a Component Count

`selectK()` splits the groups into folds, fits the shared parameters
without each fold, and scores that fold’s clones with each clone’s
weights and amplitude integrated out. Every clone is scored once, by a
basis fitted without its own group. The difference $`D_K - D_1`$ is what
an extra component bought.

``` r

curve <- selectK(tr,
                 n.basis = 1:3,
                 lambda = 0.1,
                 seed = 1,
                 nest.by = ".block",
                 n.fold = 3,
                 n.start = 1)
curve[, c("n.basis", "delta", "se", "p.value", "collapsed", "selected")]
```

    ##   n.basis     delta       se   p.value collapsed selected
    ## 1       1   0.00000  0.00000        NA         0     TRUE
    ## 2       2 -55.09736 43.01935 0.1282342         0    FALSE
    ## 3       3 -85.39301 33.14744 0.3416626         0    FALSE

Six subjects is too few for a reliable choice; in practice, more groups
(subjects) buy much more power than more clones per group, and the
number of distinct sampling times caps how many components the design
can tell apart.

`basisStability()` answers a different question: having chosen `K`, do
the components come back on a refit? Components are matched by solving
an assignment problem on their correlations, never by label.

``` r

basisStability(tr,
               n.basis = 2:3,
               lambda = 0.1,
               seed = 1,
               n.seed = 3)
```

    ##   n.basis n.seed n.dropped pairs correlation.median correlation.min
    ## 1       2      3         0     3          1.0000000        1.000000
    ## 2       3      3         0     3          0.6847748        0.259658
    ##   worst.component status.ok collapsed method_version
    ## 1       1.0000000         1         0    stability/1
    ## 2      -0.3598609         0         0    stability/1

Read `worst.component` before quoting an individual component: a high
median with a low worst means most components reproduce and one does
not. Stability measures how well identified the decomposition is, not
whether it is real, so it cannot be used to choose `K`.

## Merging and Assigning Clones

A decomposition fitted with more components than the data support ends
up with near-duplicates. `mergeBases()` combines correlated components,
and `mergeError()` reports the largest relative change in any clone’s
mean trajectory caused by the merge:

``` r

merged <- mergeBases(fit,
                     method = "correlation",
                     height = 0.3)
mergeError(merged)
```

    ## [1] 0.007499098

`assignClones()` turns each clone’s weight vector into a component
membership:

``` r

assigned <- assignClones(fit, method = "dominant")
table(assigned$component)
```

    ## 
    ##  b1  b2  b3 
    ##  11   6 114

`"dominant"` is the default and the only rule that partitions the
clones. `"knee"` reproduces the published step, which gives each
component its own cutoff, so a clone can belong to several components or
to none.

## Testing Enrichment

`testEnrichment()` tests whether component usage differs between
conditions:

``` r

res <- testEnrichment(fit,
                      condition = "condition",
                      nest.by = ".block",
                      seed = 1,
                      n.perm = 999)
res[, c("component", "group1", "group2", "p.value", "p.adjusted")]
```

    ##   component    group1 group2 p.value p.adjusted
    ## 1        b1 rejecting stable   0.100        0.1
    ## 2        b2 rejecting stable   0.095        0.1
    ## 3        b3 rejecting stable   0.087        0.1

`nest.by` has no default. Clones are nested in subjects, so a test that
treats them as independent observations has a false-positive rate far
above its nominal level. The permutation is over subjects, which keeps
each subject’s clones together. `method = "clone"` is available to
reproduce a clone-level analysis, and warns about the error rate it
carries.

## B-cell Lineages

Somatic hypermutation fragments one B-cell lineage into many exact
sequences, so a trajectory built on exact sequences would split one
clone’s history into pieces. `callLineages()` calls lineages first,
pooling every timepoint within a subject, and names each lineage by a
hash of its member sequences so names are reproducible across runs. The
lineage column is then used as the clone identity with
`cloneKey("column", ...)`:

``` r

called <- callLineages(contigs,
                       junction.by = "junction",
                       v.by = "v_call",
                       j.by = "j_call",
                       scope.by = "subject",
                       method = "scoper")

tr.bcr <- combineTrajectories(
  called,
  clone.key = cloneKey("column",
                       clone.call = "lineage",
                       scope.by = "subject"),
  time.by = "day",
  sample.by = "sample",
  depth.by = "depth",
  count.by = "count",
  group.by = "subject"
)
```

## Reproducing DecompTCR

To reproduce a published DecompTCR analysis, use the faithful engine.
Its joint log density, gradient and optimizer path are checked pointwise
against the published model. `lambda` is an error for this engine,
because the published model has no penalty on its basis.

``` r

fit.decomp <- runSterna(tr,
                        n.basis = 10,
                        seed = 1,
                        engine = "decomptcr")
```

## Conclusion

This has been a general overview of modeling clonal trajectories with
immSterna alongside scRepertoire. If you have any questions, comments or
suggestions, feel free to visit the [GitHub
repository](https://github.com/BorchLab/immSterna).

### Session Info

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
    ## [1] immSterna_0.99.0    scRepertoire_2.11.1 ggplot2_4.0.5      
    ## 
    ## loaded via a namespace (and not attached):
    ##   [1] gridExtra_2.3.1             rlang_1.3.0                
    ##   [3] magrittr_2.0.5              clue_0.3-68                
    ##   [5] otel_0.3.0                  matrixStats_1.5.0          
    ##   [7] compiler_4.6.2              systemfonts_1.3.5          
    ##   [9] vctrs_0.7.3                 reshape2_1.4.5             
    ##  [11] ggalluvial_0.12.6           quantreg_6.1               
    ##  [13] stringr_1.6.0               pkgconfig_2.0.3            
    ##  [15] fastmap_1.2.0               XVector_0.52.0             
    ##  [17] labeling_0.4.3              ggraph_2.2.2               
    ##  [19] rmarkdown_2.32              ragg_1.5.2                 
    ##  [21] MatrixModels_0.5-4          purrr_1.2.2                
    ##  [23] xfun_0.63                   cachem_1.1.0               
    ##  [25] jsonlite_2.0.0              DelayedArray_0.38.2        
    ##  [27] BiocParallel_1.46.0         tweenr_2.0.3               
    ##  [29] cluster_2.1.8.3             RTMB_2.0                   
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
    ##  [53] TMB_1.9.25                  codetools_0.2-20           
    ##  [55] listenv_1.1.0               lattice_0.23-1             
    ##  [57] tibble_3.3.1                plyr_1.8.9                 
    ##  [59] Biobase_2.72.0              withr_3.0.3                
    ##  [61] S7_1.0.1                    evaluate_1.0.5             
    ##  [63] future_1.83.0               desc_1.4.3                 
    ##  [65] survival_3.8-12             polyclip_1.10-7            
    ##  [67] pillar_1.11.1               MatrixGenerics_1.24.0      
    ##  [69] stats4_4.6.2                generics_0.1.4             
    ##  [71] sp_2.2-4                    S4Vectors_0.50.3           
    ##  [73] scales_1.4.0                globals_0.20.0             
    ##  [75] immApex_1.7.2               glue_1.8.1                 
    ##  [77] tools_4.6.2                 SparseM_1.84-2             
    ##  [79] fs_2.1.0                    graphlayouts_1.3.0         
    ##  [81] dotCall64_1.2               tidygraph_1.3.1            
    ##  [83] grid_4.6.2                  tidyr_1.3.2                
    ##  [85] SingleCellExperiment_1.34.0 ggforce_0.6.0              
    ##  [87] cli_3.6.6                   textshaping_1.1.0          
    ##  [89] spam_2.11-4                 S4Arrays_1.12.1            
    ##  [91] viridisLite_0.4.3           ggdendro_0.2.0             
    ##  [93] dplyr_1.2.1                 gtable_0.3.6               
    ##  [95] sass_0.5.0                  digest_0.6.39              
    ##  [97] progressr_1.1.0             BiocGenerics_0.58.1        
    ##  [99] SparseArray_1.12.3          ggrepel_0.9.8              
    ## [101] rjson_0.2.23                htmlwidgets_1.6.4          
    ## [103] SeuratObject_5.4.0          farver_2.1.2               
    ## [105] memoise_2.0.1               htmltools_0.5.9            
    ## [107] pkgdown_2.2.1               lifecycle_1.0.5            
    ## [109] MASS_7.3-66
