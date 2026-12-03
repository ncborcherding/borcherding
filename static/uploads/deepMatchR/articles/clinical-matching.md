# Clinical Matching

## Introduction

This article covers the decisions a histocompatibility lab actually
makes: how well a donor matches, whether a DPB1 mismatch is tolerable,
and whether a recipient’s antibodies rule a donor out.

Nothing here needs network access. The DPB1 T-cell-epitope table and the
example single-antigen bead results are bundled with the package.

``` r

library(deepMatchR)
```

## Match Grades

[`matchGrade()`](https://www.borch.dev/uploads/deepMatchR/reference/matchGrade.md)
reports the “X of N” grade donor selection runs on, with directional
mismatch counts beside it. Those counts are directional because a
homozygous recipient against a heterozygous donor is a one-way mismatch,
and the two directions mean different things clinically.

``` r

recipient <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*08:01", B_2 = "B*44:02",
  C_1 = "C*07:01", C_2 = "C*05:01",
  DRB1_1 = "DRB1*03:01", DRB1_2 = "DRB1*04:01"
))
donor <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*08:01", B_2 = "B*44:03",
  C_1 = "C*07:01", C_2 = "C*05:01",
  DRB1_1 = "DRB1*03:01", DRB1_2 = "DRB1*04:01"
))
pair <- pairHLA(recipient, donor, verbose = FALSE)

matchGrade(pair, verbose = FALSE)
#>   pair_id recipient_id  donor_id grade matched compared mm_hvg mm_gvh
#> 1   pair1      sample1 D.sample1   7/8       7        8      1      1
#>   uncomparable       loci
#> 1            0 A,B,C,DRB1
```

The per-locus view shows where the mismatch sits and which direction it
runs in.

``` r

matchGrade(pair, return = "per_locus", verbose = FALSE)
#>   pair_id recipient_id  donor_id locus n_recipient n_donor matched compared
#> 1   pair1      sample1 D.sample1     A           2       2       2        2
#> 2   pair1      sample1 D.sample1     B           2       2       1        2
#> 3   pair1      sample1 D.sample1     C           2       2       2        2
#> 4   pair1      sample1 D.sample1  DRB1           2       2       2        2
#>   mm_hvg mm_gvh uncomparable
#> 1      0      0            0
#> 2      1      1            0
#> 3      0      0            0
#> 4      0      0            0
```

`level = "antigen"` compares at the serologic antigen level instead,
which is the grade a kidney allocation system uses. `B*44:02` against
`B*44:03` is an allele mismatch but the same antigen, so the two grades
differ.

``` r

matchGrade(pair, verbose = FALSE)$grade
#> [1] "7/8"
matchGrade(pair, level = "antigen", verbose = FALSE)$grade
#> [1] "8/8"
```

## DPB1 Permissiveness

DPB1 is mismatched in most unrelated-donor transplants, so the useful
question is not whether it matches but whether the mismatch is
permissive. The T-cell-epitope algorithm sorts DPB1 alleles into
immunogenicity groups – group 1 the most immunogenic, group 3 the least
– and compares groups rather than alleles.

``` r

dpb1TCE(c("DPB1*09:01", "DPB1*03:01", "DPB1*04:01", "DPB1*02:01"),
        verbose = FALSE)
#>       allele tce_group core
#> 1 DPB1*09:01         1 <NA>
#> 2 DPB1*03:01         2 <NA>
#> 3 DPB1*04:01         3 core
#> 4 DPB1*02:01         3 core
```

Each side of a pair reduces to its most immunogenic group, which is the
lower of its two alleles’ numbers.

``` r

dp <- hlaGeno(data.frame(
  DPB1_1 = c("DPB1*04:01", "DPB1*03:01"),
  DPB1_2 = c("DPB1*04:02", "DPB1*04:01")
))
dpb1TCE(dp, verbose = FALSE)
#>   sample_id   allele_1   allele_2 group_1 group_2 core_1 core_2 tce_group
#> 1   sample1 DPB1*04:01 DPB1*04:02       3       3   core   core         3
#> 2   sample2 DPB1*03:01 DPB1*04:01       2       3   <NA>   core         2
```

Then the classification. The donor here carries group 2 against a group
3 recipient, so the recipient can respond to material the graft carries:
a non-permissive mismatch in the host-versus-graft direction.

``` r

dp_pair <- pairHLA(dp, recipient = "sample1", donor = "sample2",
                   verbose = FALSE)
dpb1TCE(dp_pair, verbose = FALSE)
#>   pair_id recipient_id donor_id rec_group don_group mismatch     classification
#> 1   pair1      sample1  sample2         3         2     TRUE non-permissive HvG
```

Reversing the roles reverses the direction, and a mismatch within one
group is permissive:

``` r

within_group <- hlaGeno(data.frame(
  DPB1_1 = c("DPB1*04:01", "DPB1*02:01"),
  DPB1_2 = c("DPB1*04:02", "DPB1*05:01")
))
dpb1TCE(pairHLA(within_group, recipient = "sample1", donor = "sample2",
                verbose = FALSE),
        verbose = FALSE)
#>   pair_id recipient_id donor_id rec_group don_group mismatch classification
#> 1   pair1      sample1  sample2         3         3     TRUE     permissive
```

Two things to know about the scope. The group assignments come from
IPD-IMGT/HLA’s own reference file and are never inferred, so an allele
newer than the bundled table returns `NA` rather than a guess. And what
is implemented is version 2.0 of the algorithm: versions 2.1 and 3.0
keep the same groups but refine directionality in ways that are not
publicly specified in reproducible form. The group 3 core / non-core
annotation from version 3.0 is returned as data so you can apply it
yourself.

## Virtual Crossmatch

[`virtualCrossmatch()`](https://www.borch.dev/uploads/deepMatchR/reference/virtualCrossmatch.md)
takes a recipient’s single-antigen bead result and a donor’s typing and
reports, allele by allele, whether the recipient carries antibody
against it.

``` r

data(deepMatchR_example)
sab <- deepMatchR_example[["ClassI_example"]]

candidate <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*24:02",
  B_1 = "B*08:01", B_2 = "B*57:01"
))
virtualCrossmatch(sab, candidate, cutoff = 2000, verbose = FALSE)
#>   sample_id locus donor_allele       status     mfi n_beads beads
#> 1   sample1     A      A*01:01   acceptable    0.00       1     3
#> 2   sample1     A      A*24:02 unacceptable 6420.88       1    11
#> 3   sample1     B      B*08:01   acceptable    0.00       1    35
#> 4   sample1     B      B*57:01 unacceptable 9422.34       1    72
```

There are three statuses, not two, and the third is the point of the
function.

- `"unacceptable"` – a bead carrying this allele is at or above the
  cutoff.
- `"acceptable"` – the allele is on the panel and every bead below the
  cutoff.
- `"not on panel"` – no bead carries it, so nothing was measured.

A panel carries about a hundred alleles and a donor can easily be typed
for one that is not among them. Calling that acceptable would turn an
untested allele into a negative result, so a donor with no unacceptable
alleles but some untested ones is predicted `"indeterminate"`:

``` r

virtualCrossmatch(sab, candidate, level = "donor", verbose = FALSE)
#>   sample_id n_alleles n_unacceptable n_not_on_panel max_mfi prediction
#> 1   sample1         4              2              0 9422.34   positive

# A donor typed at a locus this class I panel does not cover.
with_dr <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*03:01",
  DRB1_1 = "DRB1*03:01", DRB1_2 = "DRB1*04:01"
))
virtualCrossmatch(sab, with_dr, level = "donor", verbose = FALSE)
#>   sample_id n_alleles n_unacceptable n_not_on_panel max_mfi    prediction
#> 1   sample1         4              0              2       0 indeterminate
```

Screening a list of candidates is the same call on a multi-sample
object:

``` r

candidates <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*24:02", "A*03:01"),
  A_2 = c("A*03:01", "A*01:01", "A*03:01")
))
virtualCrossmatch(sab, candidates, level = "donor", verbose = FALSE)
#>   sample_id n_alleles n_unacceptable n_not_on_panel max_mfi prediction
#> 1   sample1         2              0              0    0.00   negative
#> 2   sample2         2              1              0 6420.88   positive
#> 3   sample3         1              0              0    0.00   negative
```

## cPRA

[`calculateCPRA()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateCPRA.md)
turns a list of unacceptable antigens into the proportion of donors a
recipient would be incompatible with. It needs a reference frequency
table, and
[`alleleFrequency()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleFrequency.md)
output is exactly the right shape – which means you can compute a cPRA
against your own donor pool rather than a national reference population.

``` r

freq <- data.frame(
  locus = c("A", "A", "A", "B", "B"),
  allele = c("A*01:01", "A*02:01", "A*03:01", "B*07:02", "B*08:01"),
  frequency = c(0.2, 0.3, 0.5, 0.6, 0.4)
)

cpra <- calculateCPRA(c("A*01:01", "B*08:01"), freq, verbose = FALSE)
cpra
#> [1] 0.7696
#> attr(,"by_locus")
#>   locus n_unacceptable freq_unacceptable p_compatible
#> 1     A              1               0.2         0.64
#> 2     B              1               0.4         0.36
#> attr(,"unmatched")
#> character(0)
attr(cpra, "by_locus")
#>   locus n_unacceptable freq_unacceptable p_compatible
#> 1     A              1               0.2         0.64
#> 2     B              1               0.4         0.36
```

A
[`virtualCrossmatch()`](https://www.borch.dev/uploads/deepMatchR/reference/virtualCrossmatch.md)
result can go straight in:

``` r

xm <- virtualCrossmatch(sab, candidate, verbose = FALSE)
pool <- alleleFrequency(
  hlaGeno(data.frame(
    A_1 = c("A*01:01", "A*24:02", "A*03:01", "A*02:01"),
    A_2 = c("A*02:01", "A*02:01", "A*24:02", "A*02:01")
  )),
  verbose = FALSE
)
calculateCPRA(xm, pool, loci = "A", verbose = FALSE)
#> [1] 0.4375
#> attr(,"by_locus")
#>   locus n_unacceptable freq_unacceptable p_compatible
#> 1     A              1              0.25       0.5625
#> attr(,"unmatched")
#> [1] "B*57:01"
```

Two caveats are worth stating plainly. The formula multiplies across
loci, which assumes they are independent – and HLA loci are not, so the
OPTN calculator’s haplotype-frequency method will give a different,
usually higher, number. And an unacceptable antigen missing from the
frequency table contributes nothing, so the result is a lower bound;
those antigens are reported rather than dropped.

## Assay Quality Control

[`sabQC()`](https://www.borch.dev/uploads/deepMatchR/reference/sabQC.md)
flags the beads you should not be reading a cutoff off of.

``` r

qc <- sabQC(sab, cutoff = 2000, verbose = FALSE)
attr(qc, "summary")
#>   n_beads n_positive n_low_count n_saturated n_prozone median_mfi  max_mfi
#> 1      99         38           0           4        NA     153.63 25277.71
head(qc[qc$saturated, c("bead", "specificity", "mfi", "count")])
#>    bead       specificity      mfi count
#> 43   44 -,-,B*15:12,-,-,- 23137.42    60
#> 56   57 -,-,B*44:02,-,-,- 24341.80    64
#> 57   58 -,-,B*44:03,-,-,- 25277.71    67
#> 58   59 -,-,B*45:01,-,-,- 23599.98    58
```

Prozone – complement interference suppressing a high-titre antibody –
cannot be detected from a single run, because the suppressed bead just
looks negative. It is found by comparing the untreated run with an
EDTA-treated or diluted repeat of the same serum: a bead whose MFI
*rises* on treatment was suppressed. Without that second run the flag is
`NA` rather than a guess.

``` r

# A synthetic treated run where one bead was suppressed.
treated <- sab
treated$NormalValue[treated$Specificity == "A*01:01,-,-,-,-,-"] <- 9000

qc2 <- sabQC(sab, treated = treated, cutoff = 2000, verbose = FALSE)
qc2[which(qc2$prozone), c("bead", "specificity", "mfi", "mfi_treated")]
#>   bead       specificity mfi mfi_treated
#> 3    3 A*01:01,-,-,-,-,-   0        9000
```

## Serologic Equivalents

Clinical archives predate molecular typing. A registry record from the
1990s carries `A2, B7, DR15`, not allele names, and a modern analysis
that wants to include those records has to move between the two
vocabularies.
[`toSerology()`](https://www.borch.dev/uploads/deepMatchR/reference/toSerology.md)
goes one way and
[`fromSerology()`](https://www.borch.dev/uploads/deepMatchR/reference/fromSerology.md)
the other, both driven by the WMDA `rel_dna_ser.txt` assignments.

### Alleles to antigens

``` r

geno <- hlaGeno(data.frame(
  A_1 = "A*01:01",    A_2 = "A*02:01",
  B_1 = "B*07:02",    B_2 = "B*44:02",
  DRB1_1 = "DRB1*15:01", DRB1_2 = "DRB1*04:01",
  stringsAsFactors = FALSE
))

toSerology(geno, return = "data.frame")
#>       allele locus allele_2f serology serology_full
#> 1    A*01:01     A     01:01        1            A1
#> 2    A*02:01     A     02:01        2            A2
#> 3    B*07:02     B     07:02        7            B7
#> 4    B*44:02     B     44:02       44           B44
#> 5 DRB1*15:01  DRB1     15:01       15          DR15
#> 6 DRB1*04:01  DRB1     04:01        4           DR4
```

The `serology` column is the numeric antigen and `serology_full` the
conventional label. Note that WMDA assigns the **split** wherever it is
willing to commit to one: `B*44:02` comes back as B44, not as the B12
broad it sits under.

### Broads and splits

Whether you want the split or the broad depends on the question. A
crossmatch-history comparison usually wants the split, because that is
what the antibody was defined against; a comparison against a legacy
record that only ever recorded broads has to roll up to match it.
`level = "broad"` does that:

``` r

toSerology(geno, return = "data.frame", level = "broad")
#>       allele locus allele_2f serology serology_full
#> 1    A*01:01     A     01:01        1            A1
#> 2    A*02:01     A     02:01        2            A2
#> 3    B*07:02     B     07:02        7            B7
#> 4    B*44:02     B     44:02       12           B12
#> 5 DRB1*15:01  DRB1     15:01        2           DR2
#> 6 DRB1*04:01  DRB1     04:01        4           DR4
```

`B44` becomes `B12` and `DR15` becomes `DR2`. `A1` and `A2` are
unchanged, because they are broads already – not every antigen has a
split, and the roll-up is a no-op where none exists.

About a tenth of alleles carry a broad assignment in the first place,
because WMDA declines to split them. For those, `"as_assigned"` and
`"broad"` return the same thing, and the broad is the honest answer
rather than a loss of information.

### Antigens back to alleles

Going the other way is one-to-many, and the fan-out is large. An antigen
names every allele that carries it:

``` r

lengths(fromSerology(c("A2", "A9", "B7"), expand = "splits", verbose = FALSE))
#>   A2   A9   B7 
#> 1137  735  504
```

A2 covers over a thousand alleles. A9 covers more than seven hundred,
and none of them are named `A*09:...` – A9 is a broad whose splits are
A23 and A24, so `expand = "splits"` resolves it to the A\*23 and A\*24
alleles. That is the behaviour you want when reading a legacy record:
the record said A9, and the alleles it could have meant are the A23 and
A24 ones.

This is a candidate set, not a typing. Use it to ask whether a legacy
record is *compatible* with a molecular one, not to assign an allele to
an old record.

## Function Reference

### matchGrade()

| Argument      | Description                                    |
|---------------|------------------------------------------------|
| `x`           | An `hla_pairs` or `hla_genotype` object        |
| `panel`       | `"6"`, `"8"`, `"10"`, `"12"` or a locus vector |
| `level`       | `"allele"` (default) or `"antigen"`            |
| `denominator` | `"observed"` (default) or `"panel"`            |
| `return`      | `"summary"` (default) or `"per_locus"`         |

### dpb1TCE()

| Argument        | Description                                        |
|-----------------|----------------------------------------------------|
| `x`             | Allele names, an `hla_genotype`, or an `hla_pairs` |
| `at_resolution` | Field count to truncate to before comparing        |
| `verbose`       | Report alleles with no assignment                  |

### virtualCrossmatch()

| Argument | Description                                   |
|----------|-----------------------------------------------|
| `sab`    | The recipient’s SAB result, or a path to one  |
| `donor`  | An `hla_genotype` or a vector of allele names |
| `cutoff` | MFI at or above which a bead is positive      |
| `level`  | `"allele"` (default) or `"donor"`             |
| `loci`   | Restrict to these loci                        |

### calculateCPRA()

| Argument | Description |
|----|----|
| `unacceptable` | Allele names, or a [`virtualCrossmatch()`](https://www.borch.dev/uploads/deepMatchR/reference/virtualCrossmatch.md) result |
| `frequencies` | `locus` / `allele` / `frequency` data.frame |
| `loci` | Restrict the calculation to these loci |
| `at_resolution` | Field count to truncate to before matching |

### sabQC()

| Argument        | Description                                         |
|-----------------|-----------------------------------------------------|
| `sab`           | A SAB result, or a path to one                      |
| `treated`       | An EDTA-treated or diluted repeat, enabling prozone |
| `min_count`     | Minimum bead events for a reliable MFI              |
| `saturation`    | MFI at the top of the assay’s range                 |
| `prozone_ratio` | Fold rise on treatment that flags prozone           |

### toSerology()

| Argument    | Description                                              |
|-------------|----------------------------------------------------------|
| `x`         | An `hla_genotype`, or a character vector of allele names |
| `locus`     | Restrict the conversion to these loci                    |
| `return`    | `"serology"`, `"data.frame"` or `"genotype"`             |
| `na_action` | What to do with an allele that has no assignment         |
| `level`     | `"as_assigned"` keeps WMDA’s split; `"broad"` rolls up   |

### fromSerology()

| Argument | Description |
|----|----|
| `x` | Serologic antigens, e.g. `"A2"` or `"DR15"` |
| `expand` | `"splits"` resolves a broad to its splits; `"exact"` and `"broad"` do not |
| `return` | `"alleles"`, `"data.frame"` or `"genotype"` |
| `na_action` | What to do with an antigen that matches nothing |

## Session Info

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
