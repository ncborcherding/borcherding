# Repertoire Similarity Networks with immNephila

## Getting Started

**immNephila** builds TCR and BCR sequence-similarity networks, extracts
their topology at multiple resolutions, and compares whole repertoires
with optimal transport. It extends the network construction in
[immApex](https://github.com/BorchLab/immApex) with:

- **Pluggable edge weights**: binary (edge present or absent) or
  continuous (1 minus normalized distance).
- **Multi-resolution community structure**: Leiden or Louvain
  communities summarized with PAGA-style graph abstraction.
- **Optimal transport**: Wasserstein distances between entire repertoire
  distributions over a shared sequence-similarity graph, with a
  longitudinal decomposition into persistent, short-range and long-range
  components.
- **Paired-chain networks**: alpha and beta CDR3 chains combined with
  per-edge chain resolution.

More information is available at the [immNephila GitHub
Repo](https://github.com/BorchLab/immNephila).

### Installation

``` r

devtools::install_github("BorchLab/immNephila")
```

### Integration with the scRepertoire Ecosystem

immNephila reads clonal data through
[`immApex::getIR()`](https://rdrr.io/pkg/immApex/man/getIR.html), so its
network and transport functions accept:

- The output of **combineTCR()** or **combineBCR()**
- **Seurat** or **SingleCellExperiment** objects with clonal information
  from
  [`combineExpression()`](https://www.borch.dev/uploads/scRepertoire/reference/combineExpression.md)
- Plain data frames with a CDR3 column (scRepertoire, AIRR and immApex
  column names are recognized)

The `chains` argument picks the chain to use (`"TRB"` by default, or
`"TRA"`, `"Heavy"`, `"Light"`).

### The Data Set

We will use the scRepertoire example data derived from T cells of 4
patients with acute respiratory distress. It contains paired
peripheral-blood (B) and bronchoalveolar lavage (L) samples from the 10x
Cell Ranger pipeline.

``` r

data("contig_list")
combined.TCR <- combineTCR(contig_list,
                           samples = c("P17B", "P17L", "P18B", "P18L",
                                       "P19B", "P19L", "P20B", "P20L"))
```

## Building Networks

`build_network()` connects CDR3 sequences whose distance falls within
`threshold`. Here we build a network from the TRB chains of the lung
sample of patient 17:

``` r

g_binary <- build_network(combined.TCR["P17L"],
                          chains = "TRB",
                          weight_mode = "binary",
                          threshold = 0.15,
                          filter_v = FALSE)
g_binary
```

    ## IGRAPH f1fa5af UNW- 1654 396 -- 
    ## + attr: weight_mode (g/c), threshold (g/n), method (g/c),
    ## | n_input_sequences (g/n), filter_v (g/l), filter_j (g/l), chain_mode
    ## | (g/c), build_date (g/c), immNephila_version (g/c), name (v/c),
    ## | cdr3_aa (v/c), count (v/n), seq_length (v/n), distance (e/n), weight
    ## | (e/n)
    ## + edges from f1fa5af (vertex names):
    ##  [1] 102--630  102--915  104--154  104--159  104--613  104--918  104--1191
    ##  [8] 115--130  117--1492 119--182  119--567  119--787  119--1347 119--1429
    ## [15] 121--1031 122--258  122--567  122--787  122--911  125--179  125--201 
    ## [22] 125--1138 125--1197 125--1321 125--1620 127--524  167--389  175--348 
    ## + ... omitted several edges

With `weight_mode = "weighted"`, each edge carries a weight of 1 minus
the normalized distance, so closer sequences are more strongly
connected:

``` r

g_weighted <- build_network(combined.TCR["P17L"],
                            chains = "TRB",
                            weight_mode = "weighted",
                            threshold = 0.15,
                            filter_v = FALSE)
g_weighted
```

    ## IGRAPH 3c39874 UNW- 1654 396 -- 
    ## + attr: weight_mode (g/c), threshold (g/n), method (g/c),
    ## | n_input_sequences (g/n), filter_v (g/l), filter_j (g/l), chain_mode
    ## | (g/c), build_date (g/c), immNephila_version (g/c), name (v/c),
    ## | cdr3_aa (v/c), count (v/n), seq_length (v/n), distance (e/n), weight
    ## | (e/n)
    ## + edges from 3c39874 (vertex names):
    ##  [1] 3  --478  8  --10   8  --559  10 --556  12 --1360 13 --536  13 --1550
    ##  [8] 14 --24   15 --743  19 --839  22 --54   22 --457  22 --1082 22 --1448
    ## [15] 24 --832  24 --1263 28 --1496 226--1011 230--979  232--621  232--1285
    ## [22] 238--567  238--911  238--999  238--1406 241--766  241--904  241--1563
    ## + ... omitted several edges

Key parameters:

- **`weight_mode`**: `"binary"` or `"weighted"`
- **`threshold`**: maximum distance for an edge (0-1 for normalized
  metrics)
- **`method`**: distance metric (`"normalized_levenshtein"`,
  `"levenshtein"` or `"hamming"`)
- **`filter_v`**: if `TRUE`, only compare sequences that share a V gene,
  which is much faster on large data sets

## Network Metrics

`summarize_network()` computes topology summaries:

``` r

summarize_network(g_weighted,
                  metrics = c("basic", "degree", "clustering"))
```

    ## immNephila Network Summary
    ## ------------------------------ 
    ## Nodes: 1654 
    ## Edges: 396 
    ## Density: 3e-04 
    ## Components: 1329 
    ## Mean degree: 0.48

`public_hubs()` returns the most connected sequences, which are
candidates for convergent responses:

``` r

hubs <- public_hubs(g_weighted, top_n = 5)
hubs[, c("name", "degree", "cdr3_aa")]
```

    ##   name degree         cdr3_aa
    ## 1  461     10 CASSLGGSGYNEQFF
    ## 2  177      8 CASSLGTSSYNEQFF
    ## 3 1448      8  CASSQGLSTDTQYF
    ## 4 1501      8  CASSLRGGGYEQYF
    ## 5 1216      7  CASSPGTGSYEQYF

`filter_network()` removes poorly connected nodes, which helps both
plotting and community detection:

``` r

g_filt <- filter_network(g_weighted, min_degree = 2)
cat("Filtered:", vcount(g_filt), "nodes,", ecount(g_filt), "edges\n")
```

    ## Filtered: 175 nodes, 213 edges

## Visualization

``` r

plot_network(g_filt,
             size_by = "degree",
             title = "P17 Lung TRB Network")
```

![](immNephila_files/figure-html/plot-network-1.png)

``` r

plot_degree_distribution(g_weighted)
```

![](immNephila_files/figure-html/plot-degree-1.png)

``` r

plot_edge_weight_distribution(g_weighted,
                              title = "Edge Weight Distribution")
```

![](immNephila_files/figure-html/plot-weights-1.png)

## Comparing Networks

`compare_networks()` puts the summaries of two networks side by side.
Here we compare the blood and lung repertoires of patient 17:

``` r

g_blood <- build_network(combined.TCR["P17B"],
                         chains = "TRB",
                         threshold = 0.15,
                         filter_v = FALSE,
                         verbose = FALSE)

compare_networks(blood = g_blood,
                 lung = g_weighted,
                 metrics = "basic")
```

    ##   network n_nodes n_edges      density n_components largest_component_fraction
    ## 1   blood     588      74 0.0004287916          524                 0.02040816
    ## 2    lung    1654     396 0.0002896789         1329                 0.04353083
    ##   mean_degree median_degree degree_entropy
    ## 1   0.2517007             0      0.8638728
    ## 2   0.4788392             0      1.2869875

## Multi-Resolution Community Structure

PAGA (partition-based graph abstraction) summarizes a network as a
coarse graph in which each node is a community and edges mark
inter-community connectivity above random expectation.

``` r

comm <- detect_communities(g_weighted,
                           resolution = 1.0,
                           objective = "modularity")
comm
```

    ## immNephila Communities
    ## ------------------------- 
    ## Method: leiden 
    ## Resolution: 1 
    ## Communities: 1334 
    ## Modularity: 0.9456 
    ## Sizes: 31, 26, 23, 17, 17, 16, 13, 13, 12, 12, ...

``` r

pg <- build_paga_graph(g_weighted,
                       comm$membership,
                       threshold = 0.5)
pg
```

    ## IGRAPH 4a131cb UN-- 1334 5 -- 
    ## + attr: threshold (g/n), n_fine_nodes (g/n), n_fine_edges (g/n), name
    ## | (v/c), community_id (v/n), size (v/n), mean_count (v/n),
    ## | degree_entropy (v/n), connectivity (e/n)
    ## + edges from 4a131cb (vertex names):
    ## [1] 12--288 21--288 67--90  67--99  99--279

`multires_paga_features()` repeats this across resolutions and returns
features for each:

``` r

multires_paga_features(g_weighted,
                       resolutions = c(0.1, 1.0),
                       objective = "modularity",
                       threshold = 0.5)
```

    ## immNephila Multi-Resolution PAGA Features
    ## ---------------------------------------- 
    ## resolution_0.1: 1330 communities
    ## resolution_1: 1334 communities
    ## Hierarchical consistency (ARI):
    ##   0.773

### Similarity-Sensitive Diversity

`class_diversity()` computes Leinster-Cobbold diversity, which
generalizes Hill numbers with a similarity matrix: similar sequences
contribute less to diversity than equally abundant but dissimilar ones.

``` r

counts <- c(a = 10, b = 5, c = 3, d = 1)
class_diversity(counts, q = c(0, 1, 2, Inf))
```

    ##       q0       q1       q2     qInf 
    ## 4.000000 3.112887 2.674074 1.900000

## Optimal Transport Between Repertoires

Optimal transport compares entire repertoire distributions over a shared
reference graph, without first reducing each repertoire to a few summary
features.

### Building a Reference Graph

The reference graph pools every sequence across the samples to compare.
`group.by = "sample"` uses the `sample` column that
[`combineTCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineTCR.md)
adds, so each node records which samples contain it:

``` r

rg <- build_reference_graph(combined.TCR[c("P17B", "P17L")],
                            chains = "TRB",
                            group.by = "sample",
                            threshold = 0.15,
                            filter_v = FALSE,
                            verbose = FALSE)
rg
```

    ## IGRAPH 290b24d UNW- 2163 716 -- 
    ## + attr: weight_mode (g/c), threshold (g/n), method (g/c),
    ## | n_input_sequences (g/n), filter_v (g/l), filter_j (g/l), chain_mode
    ## | (g/c), build_date (g/c), immNephila_version (g/c), name (v/c),
    ## | cdr3_aa (v/c), count (v/n), seq_length (v/n), samples (v/x), distance
    ## | (e/n), weight (e/n)
    ## + edges from 290b24d (vertex names):
    ##  [1] 65 --182  65 --295  65 --924  65 --1461 65 --1599 65 --2017 70 --1306
    ##  [8] 72 --701  85 --688  88 --504  88 --557  88 --783  88 --1988 91 --1783
    ## [15] 91 --1994 92 --1805 92 --2068 95 --938  131--1030 131--1310 131--1692
    ## [22] 132--440  134--985  135--217  140--645  140--1231 143--172  143--186 
    ## + ... omitted several edges

### Mapping Repertoires and Computing Distances

``` r

# Transport cost between every pair of nodes in the reference graph
dm <- compute_graph_distances(rg, sparse = FALSE)

# Each repertoire as a distribution over the reference graph
d_blood <- map_repertoire_distribution(combined.TCR["P17B"], rg, chains = "TRB")
d_lung  <- map_repertoire_distribution(combined.TCR["P17L"], rg, chains = "TRB")

w <- repertoire_wasserstein(d_blood,
                            d_lung,
                            dm,
                            method = "sinkhorn",
                            epsilon = 0.1)
cat("Wasserstein distance (blood vs lung):", w$distance, "\n")
```

    ## Wasserstein distance (blood vs lung): 29.28326

### Transport Decomposition

`longitudinal_transport()` splits the transported mass into persistent
clones, short-range moves to similar sequences, and long-range moves to
dissimilar sequences. It is written for time points but applies to any
two related repertoires, such as blood and lung here:

``` r

lt <- longitudinal_transport(d_blood,
                             d_lung,
                             dm,
                             method = "sinkhorn",
                             epsilon = 0.1)
lt
```

    ## immNephila Transport Result
    ## ------------------------------ 
    ## Total Wasserstein cost: 29.2833 
    ## Persistent fraction: 0.059 
    ## Short-range fraction: 1 
    ## Long-range fraction: 0

``` r

transport_features(lt)
```

    ##    total_wasserstein  persistent_fraction short_range_fraction 
    ##         2.928326e+01         5.890047e-02         1.000000e+00 
    ##  long_range_fraction         flow_entropy             max_flow 
    ##         0.000000e+00         1.391553e+01         1.353915e-02 
    ##       n_active_flows 
    ##         5.956110e+05

### Depth Robustness

Normalizing each repertoire to a probability distribution removes the
library-size effect, but not depth-driven distortion: a deeper sample
detects more rare clones and spreads its mass over a longer tail,
inflating distances even between identical repertoires. There are three
controls:

- **Rarefy** each sample to a common depth before mapping (`rarefy_to`,
  averaged over `rarefy_reps` draws)
- **Reweight** abundances with `hill_q`: `q = 2` emphasizes abundant
  clones and suppresses the singleton tail
- **Debias** the Sinkhorn cost with `debias = TRUE`, which returns the
  unbiased Sinkhorn divergence

``` r

d_blood_q2 <- map_repertoire_distribution(combined.TCR["P17B"], rg,
                                          chains = "TRB",
                                          hill_q = 2)
d_lung_q2  <- map_repertoire_distribution(combined.TCR["P17L"], rg,
                                          chains = "TRB",
                                          hill_q = 2)

cohort_ot_matrix(list(blood = d_blood_q2, lung = d_lung_q2),
                 dm,
                 epsilon = 0.1,
                 debias = TRUE)
```

    ##         blood
    ## lung 31.62695

`depth_sensitivity()` measures how much of a distance is a depth
artifact, by rarefying one sample across a range of depths and measuring
the distance back to its own full-depth distribution.

## Paired-Chain Networks

immNephila also builds paired-chain (alpha + beta) TCR networks in which
each edge is resolved independently as alpha-driven or beta-driven. The
package includes a paired example data set:

``` r

data(nephila_paired_example)
sub_paired <- nephila_paired_example[nephila_paired_example$sample_id == "patient_01_pre", ]

g_paired <- build_network(sub_paired,
                          chain_mode = "paired",
                          edge_rule = "union",
                          threshold = c(alpha = 0.15, beta = 0.15),
                          filter_v = FALSE)

# Which chain drove each edge?
table(edge_attr(g_paired, "dominant_chain"))
```

    ## 
    ## alpha  beta 
    ##    11    48

- **`edge_rule`**: `"union"` (similar on either chain), `"intersection"`
  (similar on both) or `"both"` (keep all edges and tag the chain)
- **`threshold`**: a named vector `c(alpha = ..., beta = ...)` or one
  value for both chains
- **`dual_alpha`**: how to handle T cells with two alpha chains:
  `"min_distance"` (default) or `"dominant"`

`chain_partition_consistency()` asks whether alpha-only and beta-only
edges define similar communities, by clustering each separately and
comparing with the adjusted Rand index:

``` r

chain_partition_consistency(g_paired, resolution = 1.0)
```

    ## [1] 1

For cross-patient comparisons, `build_reference_graph()` builds the
topology from CDR3-beta distances and modulates edge weights by
alpha-chain similarity (`seq_col_alpha`, `v_col_alpha`, `lambda`).

## Exporting Networks

``` r

export_graphml(g_weighted, "P17L_network.graphml")
export_edge_list(g_weighted, "P17L_edges.csv")
```

## Conclusion

This has been a general overview of building and comparing repertoire
similarity networks with immNephila alongside scRepertoire. If you have
any questions, comments or suggestions, feel free to visit the [GitHub
repository](https://github.com/BorchLab/immNephila).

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
    ## [1] igraph_2.3.4        immNephila_0.99.0   scRepertoire_2.11.1
    ## [4] ggplot2_4.0.5      
    ## 
    ## loaded via a namespace (and not attached):
    ##   [1] gridExtra_2.3.1             rlang_1.3.0                
    ##   [3] magrittr_2.0.5              otel_0.3.0                 
    ##   [5] matrixStats_1.5.0           compiler_4.6.2             
    ##   [7] systemfonts_1.3.5           vctrs_0.7.3                
    ##   [9] reshape2_1.4.5              ggalluvial_0.12.6          
    ##  [11] quantreg_6.1                stringr_1.6.0              
    ##  [13] pkgconfig_2.0.3             fastmap_1.2.0              
    ##  [15] XVector_0.52.0              labeling_0.4.3             
    ##  [17] ggraph_2.2.2                rmarkdown_2.32             
    ##  [19] ragg_1.5.2                  MatrixModels_0.5-4         
    ##  [21] purrr_1.2.2                 xfun_0.63                  
    ##  [23] cachem_1.1.0                jsonlite_2.0.0             
    ##  [25] DelayedArray_0.38.2         BiocParallel_1.46.0        
    ##  [27] tweenr_2.0.3                parallel_4.6.2             
    ##  [29] R6_2.6.1                    bslib_0.12.0               
    ##  [31] stringi_1.8.9               RColorBrewer_1.1-3         
    ##  [33] parallelly_1.50.0           GenomicRanges_1.64.0       
    ##  [35] jquerylib_0.1.4             Rcpp_1.1.2                 
    ##  [37] Seqinfo_1.2.0               SummarizedExperiment_1.42.0
    ##  [39] knitr_1.52                  future.apply_1.21.0        
    ##  [41] iNEXT_3.0.2                 IRanges_2.46.0             
    ##  [43] Matrix_1.7-6                splines_4.6.2              
    ##  [45] tidyselect_1.2.1            stringdist_0.9.17          
    ##  [47] abind_1.4-8                 yaml_2.3.12                
    ##  [49] viridis_0.6.5               codetools_0.2-20           
    ##  [51] listenv_1.1.0               lattice_0.23-1             
    ##  [53] tibble_3.3.1                plyr_1.8.9                 
    ##  [55] Biobase_2.72.0              withr_3.0.3                
    ##  [57] S7_1.0.1                    evaluate_1.0.5             
    ##  [59] future_1.83.0               desc_1.4.3                 
    ##  [61] survival_3.8-12             polyclip_1.10-7            
    ##  [63] pillar_1.11.1               MatrixGenerics_1.24.0      
    ##  [65] stats4_4.6.2                generics_0.1.4             
    ##  [67] sp_2.2-4                    S4Vectors_0.50.3           
    ##  [69] scales_1.4.0                globals_0.20.0             
    ##  [71] immApex_1.7.2               glue_1.8.1                 
    ##  [73] tools_4.6.2                 data.table_1.18.6.1        
    ##  [75] SparseM_1.84-2              fs_2.1.0                   
    ##  [77] graphlayouts_1.3.0          dotCall64_1.2              
    ##  [79] tidygraph_1.3.1             grid_4.6.2                 
    ##  [81] tidyr_1.3.2                 SingleCellExperiment_1.34.0
    ##  [83] ggforce_0.6.0               cli_3.6.6                  
    ##  [85] textshaping_1.1.0           spam_2.11-4                
    ##  [87] S4Arrays_1.12.1             viridisLite_0.4.3          
    ##  [89] ggdendro_0.2.0              dplyr_1.2.1                
    ##  [91] gtable_0.3.6                sass_0.5.0                 
    ##  [93] digest_0.6.39               progressr_1.1.0            
    ##  [95] BiocGenerics_0.58.1         SparseArray_1.12.3         
    ##  [97] ggrepel_0.9.8               rjson_0.2.23               
    ##  [99] htmlwidgets_1.6.4           SeuratObject_5.4.0         
    ## [101] farver_2.1.2                memoise_2.0.1              
    ## [103] htmltools_0.5.9             pkgdown_2.2.1              
    ## [105] lifecycle_1.0.5             MASS_7.3-66
