# Population Genetics & Association Testing

## Introduction

HLA loci are not ordinary genetic markers. They are hyper-polymorphic,
they sit in strong linkage disequilibrium with each other, and typing
data arrives incomplete in ways that change a denominator. Each of those
facts shows up as a deliberate choice in the functions below, and each
choice is worth knowing about before you read a p-value off one of them.

``` r

library(deepMatchR)
```

We will work with a simulated cohort, so nothing in this article needs
network access.

``` r

set.seed(42)
cohort <- simulateCohort(n = 200, loci = c("A", "B", "DRB1"), verbose = FALSE)
cohort
#> HLA Genotype Data
#> -----------------
#> Loci present: A, B, DRB1 
#> Number of samples: 200 
#> 
#>   sample_id     A_1     A_2     B_1     B_2     DRB1_1     DRB1_2
#> 1    sim001 A*66:20 A*33:90 B*39:72 B*27:70 DRB1*11:72 DRB1*15:21
#> 2    sim002 A*25:31 A*25:31 B*49:03 B*44:82 DRB1*08:11 DRB1*01:34
#> 3    sim003 A*11:61 A*25:31 B*58:73 B*18:21 DRB1*14:54 DRB1*15:21
#> 4    sim004 A*33:83 A*68:32 B*39:72 B*46:05 DRB1*15:65 DRB1*08:11
#> 5    sim005 A*33:62 A*11:61 B*38:02 B*55:04 DRB1*01:43 DRB1*04:73
#> 6    sim006 A*33:07 A*25:31 B*27:70 B*14:22 DRB1*09:29 DRB1*09:29
```

## Allele Frequencies

``` r

freq <- alleleFrequency(cohort, loci = "A", verbose = FALSE)
head(freq, 8)
#>   locus  allele count n_chromosomes frequency   conf_low  conf_high
#> 1     A A*25:31   113           400    0.2825 0.24061027 0.32852758
#> 2     A A*11:61    65           400    0.1625 0.12958741 0.20183339
#> 3     A A*33:90    39           400    0.0975 0.07214512 0.13051228
#> 4     A A*33:07    31           400    0.0775 0.05513293 0.10790495
#> 5     A A*66:20    21           400    0.0525 0.03459153 0.07892198
#> 6     A A*01:63    18           400    0.0450 0.02865146 0.07000473
#> 7     A A*33:83    15           400    0.0375 0.02285503 0.06094384
#> 8     A A*33:62    12           400    0.0300 0.01724302 0.05169854
```

Two details matter here.

The interval is a Wilson score interval, not a Wald one. Most HLA allele
frequencies are small, and a Wald interval on a count of 2 out of 400
chromosomes extends below zero – reporting a negative frequency bound is
worse than reporting a slightly conservative one.

``` r

# Even the rarest alleles have a lower bound above zero.
tail(freq[, c("allele", "count", "frequency", "conf_low", "conf_high")], 4)
#>     allele count frequency    conf_low  conf_high
#> 17 A*68:46     7    0.0175 0.008502291 0.03567707
#> 18 A*02:89     6    0.0150 0.006892292 0.03233463
#> 19 A*68:32     5    0.0125 0.005350751 0.02892374
#> 20 A*31:30     2    0.0050 0.001372253 0.01804492
```

And the denominator is chromosomes actually observed, which is why
`n_chromosomes` is a column rather than something you are expected to
infer. A sample with one resolved allele at a locus contributes one
chromosome; a sample with none contributes nothing.

``` r

partial <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*02:01", "A*02:01"),
  A_2 = c("A*02:01", NA, NA)
))
alleleFrequency(partial, verbose = FALSE)
#>   locus  allele count n_chromosomes frequency   conf_low conf_high
#> 1     A A*02:01     3             4      0.75 0.30064184 0.9544127
#> 2     A A*01:01     1             4      0.25 0.04558726 0.6993582
```

Four resolved calls, not six. Changing the resolution changes the grain:

``` r

alleleFrequency(cohort, loci = "A", at_resolution = 1L, verbose = FALSE)
#>    locus allele count n_chromosomes frequency    conf_low  conf_high
#> 1      A   A*25   120           400    0.3000 0.257167672 0.34663725
#> 2      A   A*33    97           400    0.2425 0.203076410 0.28682242
#> 3      A   A*11    72           400    0.1800 0.145450315 0.22063755
#> 4      A   A*01    29           400    0.0725 0.050950518 0.10218249
#> 5      A   A*66    21           400    0.0525 0.034591528 0.07892198
#> 6      A   A*68    20           400    0.0500 0.032597430 0.07596364
#> 7      A   A*26    14           400    0.0350 0.020961294 0.05788514
#> 8      A   A*30    11           400    0.0275 0.015423636 0.04856548
#> 9      A   A*23     8           400    0.0200 0.010168387 0.03896342
#> 10     A   A*02     6           400    0.0150 0.006892292 0.03233463
#> 11     A   A*31     2           400    0.0050 0.001372253 0.01804492
```

## Hardy-Weinberg Equilibrium

``` r

hweTest(cohort, n_sim = 2000, seed = 1, verbose = FALSE)
#>   locus n_samples n_alleles obs_het   exp_het statistic df   p_value method
#> 1     A       200        20   0.895 0.8691103        NA NA 0.3013493  exact
#> 2     B       200        20   0.865 0.8668296        NA NA 0.1769115  exact
#> 3  DRB1       200        20   0.850 0.8732957        NA NA 0.1404298  exact
```

The default is a Monte Carlo exact test, and the reason is arithmetic. A
locus with `k` observed alleles has `k(k+1)/2` genotype classes: at 50
alleles that is 1,275 classes for a couple of hundred samples, so almost
every expected count is well below one and the chi-square approximation
has nothing left to stand on. The exact test instead conditions on the
observed allele counts and asks how unusual the observed genotype array
is among arrays with the same counts.

The chi-square test is available, and says when it should not be
trusted:

``` r

many_alleles <- hlaGeno(data.frame(
  A_1 = paste0("A*", sprintf("%02d", 1:10), ":01"),
  A_2 = paste0("A*", sprintf("%02d", 11:20), ":01")
))
hweTest(many_alleles, method = "chisq")
#>   locus n_samples n_alleles obs_het exp_het statistic  df   p_value method
#> 1     A        10        20       1       1       190 190 0.4863557  chisq
```

Observed and expected heterozygosity come back alongside the p-value,
which is usually the more informative pair. `exp_het` is Nei’s unbiased
estimator, so a small cohort is not reported as more homozygous than it
is. Only samples with two resolved alleles can form a genotype, so
`n_samples` will sit below the cohort size whenever typing is
incomplete.

## Haplotypes and Linkage Disequilibrium

Phase is not observed in typing data: a sample heterozygous at both loci
is consistent with two different haplotype pairs, so two-locus haplotype
frequencies have to be estimated rather than counted.
[`hlaHaplotypes()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaHaplotypes.md)
does that by EM.

``` r

hap <- hlaHaplotypes(cohort, loci = c("A", "B"), verbose = FALSE)
head(hap, 8)
#>   locus_1 allele_1 locus_2 allele_2  frequency
#> 1       A  A*25:31       B  B*39:72 0.07527446
#> 2       A  A*11:61       B  B*39:72 0.06050825
#> 3       A  A*33:90       B  B*39:72 0.05826576
#> 4       A  A*25:31       B  B*27:70 0.04916500
#> 5       A  A*25:31       B  B*55:04 0.04744596
#> 6       A  A*25:31       B  B*49:03 0.03921679
#> 7       A  A*66:20       B  B*39:72 0.02846812
#> 8       A  A*11:61       B  B*55:04 0.02673467
attr(hap, "n_samples")
#> [1] 200
```

A case where the answer is checkable: make every sample homozygous at
one locus and phase is determined, so EM has to agree with plain
counting.

``` r

known_phase <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*02:01", "A*01:01", "A*03:01"),
  A_2 = c("A*02:01", "A*02:01", "A*03:01", "A*03:01"),
  B_1 = c("B*07:02", "B*07:02", "B*08:01", "B*08:01"),
  B_2 = c("B*07:02", "B*07:02", "B*08:01", "B*08:01")
))
hlaHaplotypes(known_phase, loci = c("A", "B"), verbose = FALSE)
#>   locus_1 allele_1 locus_2 allele_2 frequency
#> 1       A  A*02:01       B  B*07:02     0.375
#> 2       A  A*03:01       B  B*08:01     0.375
#> 3       A  A*01:01       B  B*07:02     0.125
#> 4       A  A*01:01       B  B*08:01     0.125
```

[`hlaLD()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaLD.md)
builds the disequilibrium measures on top, for every pair among the
requested loci.

``` r

hlaLD(cohort, verbose = FALSE)
#>   locus_1 locus_2 n_samples n_haplotypes        wn    dprime    chisq  df
#> 1       A       B       200          138 0.2865304 0.4671366 623.9576 361
#> 2       A    DRB1       200          136 0.2640656 0.4459168 529.9528 361
#> 3       B    DRB1       200          136 0.2857352 0.4305993 620.4989 361
#>        p_value
#> 1 2.497180e-16
#> 2 1.564404e-08
#> 3 5.228267e-16
```

`r2` and `D'` are defined for a *pair of alleles*. With 30 alleles at
one locus and 50 at the other there are 1,500 such pairs, so a single
number per locus pair has to be a summary. Two are given:

- `wn` is Cramer’s V on the haplotype table – 0 at equilibrium, 1 when
  one locus determines the other. This is the measure to compare across
  locus pairs with different allele counts.
- `dprime` is Hedrick’s multi-allelic D’: the allele-pair values
  weighted by the product of their marginal frequencies, so it lands on
  the scale people already have intuitions for.

For *which* alleles travel together – usually the interesting question –
use `detail = TRUE`:

``` r

detail <- hlaLD(cohort, loci = c("A", "B"), detail = TRUE, verbose = FALSE)
head(detail[order(-abs(detail$d)), ], 8)
#>    locus_1 allele_1 locus_2 allele_2   frequency   expected           d
#> 3        A  A*33:90       B  B*39:72 0.058265764 0.02900625  0.02925951
#> 4        A  A*25:31       B  B*27:70 0.049165000 0.02542500  0.02374000
#> 9        A  A*33:07       B  B*55:04 0.024501243 0.01085000  0.01365124
#> 6        A  A*25:31       B  B*49:03 0.039216785 0.02613125  0.01308554
#> 7        A  A*66:20       B  B*39:72 0.028468118 0.01561875  0.01284937
#> 2        A  A*11:61       B  B*39:72 0.060508245 0.04834375  0.01216450
#> 13       A  A*33:07       B  B*39:72 0.012737480 0.02305625 -0.01031877
#> 64       A  A*11:61       B  B*27:70 0.004559838 0.01462500 -0.01006516
#>        dprime          r2
#> 3   0.4271852 0.046553153
#> 4   0.3676345 0.033949797
#> 9   0.2048199 0.021649599
#> 6   0.1971641 0.010063621
#> 7   0.3483984 0.015881506
#> 2   0.1065600 0.005202555
#> 13 -0.4475476 0.007126142
#> 64 -0.6882162 0.009089070
```

A perfect-linkage sanity check, where every measure should be 1:

``` r

linked <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*01:01", "A*02:01", "A*02:01"),
  A_2 = c("A*02:01", "A*01:01", "A*02:01", "A*02:01"),
  B_1 = c("B*08:01", "B*08:01", "B*44:02", "B*44:02"),
  B_2 = c("B*44:02", "B*08:01", "B*44:02", "B*44:02")
))
hlaLD(linked, loci = c("A", "B"), verbose = FALSE)
#>   locus_1 locus_2 n_samples n_haplotypes wn dprime chisq df     p_value
#> 1       A       B         4            2  1      1     8  1 0.004677735
```

Note that the measures run over the complete grid of allele
combinations, not only the haplotypes that were seen. A combination
estimated at zero is not missing data – it is a haplotype that should
have occurred and did not, which is exactly where negative
disequilibrium lives.

## Evolutionary Divergence

HLA evolutionary divergence (HED) is a per-individual measure: the
Grantham distance between the two alleles a person carries, averaged
over the antigen-binding domain. A homozygote is the floor at zero; the
further apart the two molecules are, the wider the peptide repertoire
the person can present. It has become a biomarker in transplant outcome
and in checkpoint-inhibitor response.

``` r

pts <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*02:01", "A*02:01"),
  A_2 = c("A*02:01", "A*02:01", "A*03:01"),
  B_1 = c("B*07:02", "B*08:01", "B*07:02"),
  B_2 = c("B*44:02", "B*08:01", "B*07:02")
))
hlaDivergence(pts, verbose = FALSE)
#>   sample_id locus allele_1 allele_2       status n_compared divergence
#> 1   sample1     A  A*01:01  A*02:01 heterozygous        182   10.44505
#> 2   sample2     A  A*02:01  A*02:01   homozygous        182    0.00000
#> 3   sample3     A  A*02:01  A*03:01 heterozygous        182    6.39011
#> 4   sample1     B  B*07:02  B*44:02 heterozygous        182   14.21978
#> 5   sample2     B  B*08:01  B*08:01   homozygous        182    0.00000
#> 6   sample3     B  B*07:02  B*07:02   homozygous        182    0.00000
```

`n_compared` is the number of positions that actually went into each
average, and it is returned rather than hidden because many IMGT protein
entries are translations of exon 2 alone. Comparing two samples whose
`n_compared` differ widely is comparing two different averages.

The class-wide and overall summaries are what the literature usually
reports:

``` r

hlaDivergence(pts, aggregate = "class", verbose = FALSE)
#>   sample_id class n_loci divergence
#> 1   sample1     I      2  12.332418
#> 2   sample2     I      2   0.000000
#> 3   sample3     I      2   3.195055
hlaDivergence(pts, aggregate = "mean", verbose = FALSE)
#>   sample_id n_loci divergence
#> 1   sample1      2  12.332418
#> 2   sample2      2   0.000000
#> 3   sample3      2   3.195055
```

Two alleles can be compared directly, which is the primitive underneath:

``` r

hlaDivergence(c("B*07:02", "B*44:02"), verbose = FALSE)
#> [1] 14.21978
hlaDivergence(c("B*07:02", "B*07:05"), verbose = FALSE)
#> [1] 0.1263736
hlaDivergence(c("B*07:02", "B*07:02"), verbose = FALSE)
#> [1] 0
```

One behaviour to be aware of: a locus with one resolved allele and an
unreported second slot returns `NA`, not 0. Treating the missing slot as
a copy of the reported one would put that sample at the bottom of the
scale – the most conserved individual in the cohort – purely because of
a gap in its typing. The `status` column names those samples.

``` r

hlaDivergence(partial, verbose = FALSE)
#>   sample_id locus allele_1 allele_2       status n_compared divergence
#> 1   sample1     A  A*01:01  A*02:01 heterozygous        182   10.44505
#> 2   sample2     A  A*02:01     <NA>   incomplete          0         NA
#> 3   sample3     A  A*02:01     <NA>   incomplete          0         NA
```

## Association Testing

[`hlaAssociation()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaAssociation.md)
scans features against an outcome. Start at the allele level, which
needs no sequence data at all.

``` r

set.seed(7)
outcome <- rbinom(length(hlaSamples(cohort)), 1, 0.35)
head(hlaAssociation(cohort, outcome, min_count = 10, verbose = FALSE), 6)
#>   locus  allele   n n_carriers   estimate std_error statistic    p_value
#> 1     A A*11:61 200         61 -0.7076006 0.3137812 -2.255077 0.02412852
#> 2     B B*27:70 200         34  0.7552963 0.3550071  2.127553 0.03337420
#> 3     B B*13:80 200         17 -1.1531623 0.6537964 -1.763794 0.07776664
#> 4     A A*33:07 200         30  0.5914796 0.3809779  1.552530 0.12053550
#> 5     B B*44:88 200         14  0.8157495 0.5609870  1.454133 0.14590955
#> 6     B B*49:03 200         34 -0.5389956 0.3766358 -1.431079 0.15240757
#>       p_adj
#> 1 0.5673614
#> 2 0.5673614
#> 3 0.7434533
#> 4 0.7434533
#> 5 0.7434533
#> 6 0.7434533
```

The outcome’s type picks the model: numeric is linear regression,
logical or 0/1 is logistic, and a
[`survival::Surv`](https://rdrr.io/pkg/survival/man/Surv.html) object is
Cox proportional hazards. Covariates come from a data.frame or from the
object’s own metadata.

``` r

hlaMeta(cohort) <- data.frame(
  age = round(rnorm(length(hlaSamples(cohort)), 50, 12)),
  row.names = hlaSamples(cohort)
)
head(hlaAssociation(cohort, outcome, covariates = "age", min_count = 10,
                    verbose = FALSE), 4)
#>   locus  allele   n n_carriers   estimate std_error statistic    p_value
#> 1     A A*11:61 200         61 -0.7061219 0.3139077 -2.249457 0.02448341
#> 2     B B*27:70 200         34  0.7635417 0.3567336  2.140370 0.03232491
#> 3     B B*13:80 200         17 -1.1972010 0.6569734 -1.822298 0.06840983
#> 4     A A*33:07 200         30  0.6191301 0.3833456  1.615070 0.10629550
#>       p_adj
#> 1 0.5495235
#> 2 0.5495235
#> 3 0.7301930
#> 4 0.7301930
```

An outcome vector is taken in the object’s sample order. If you are at
all unsure of that order, name it or put it in the metadata – both are
matched by sample id:

``` r

names(outcome) <- hlaSamples(cohort)
head(hlaAssociation(cohort, outcome, min_count = 10, verbose = FALSE), 3)
#>   locus  allele   n n_carriers   estimate std_error statistic    p_value
#> 1     A A*11:61 200         61 -0.7076006 0.3137812 -2.255077 0.02412852
#> 2     B B*27:70 200         34  0.7552963 0.3550071  2.127553 0.03337420
#> 3     B B*13:80 200         17 -1.1531623 0.6537964 -1.763794 0.07776664
#>       p_adj
#> 1 0.5673614
#> 2 0.5673614
#> 3 0.7434533
```

### Fine Mapping

`level = "residue"` moves from alleles to amino acids, over the dosage
matrix
[`hlaDosage()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDosage.md)
builds. When several alleles share the residue that drives an
association, the residue term is the one that replicates.

``` r

head(hlaAssociation(cohort, outcome, level = "residue", loci = "DRB1",
                    positions = c(11, 13, 57, 71, 86), min_count = 10,
                    verbose = FALSE), 6)
#>   locus position residue   n n_carriers   estimate std_error  statistic
#> 1  DRB1       57       D 200        125 -0.3090533 0.2202234 -1.4033624
#> 2  DRB1       57       S 200         26  0.4220891 0.4000353  1.0551298
#> 3  DRB1       71       K 200         16 -0.3466246 0.5601128 -0.6188479
#> 4  DRB1       57       A 200         30  0.2362920 0.4010057  0.5892485
#> 5  DRB1       11       S 200        127  0.1209262 0.2207756  0.5477336
#> 6  DRB1       11       P 200         76 -0.1332264 0.2624360 -0.5076528
#>     p_value     p_adj
#> 1 0.1605088 0.8713079
#> 2 0.2913660 0.8713079
#> 3 0.5360166 0.8713079
#> 4 0.5556946 0.8713079
#> 5 0.5838748 0.8713079
#> 6 0.6116968 0.8713079
```

`level = "position"` asks whether a position matters at all, by
likelihood ratio against a model with no residue terms. Residue dosages
at one position are collinear – they sum to the typed copy number – so
the most common residue is held out as a reference and the test carries
`df` equal to the number of remaining residues.

``` r

hlaAssociation(cohort, outcome, level = "position", loci = "DRB1",
               positions = c(11, 13, 57, 71, 86), min_count = 10,
               verbose = FALSE)
#>   locus position   n n_residues statistic df   p_value     p_adj
#> 1  DRB1       57 200          4 2.9868128  3 0.3936629 0.9861482
#> 2  DRB1       86 200          2 0.1245071  1 0.7241967 0.9861482
#> 3  DRB1       71 200          3 0.5868234  2 0.7457151 0.9861482
#> 4  DRB1       11 200          5 0.3977610  4 0.9826598 0.9861482
#> 5  DRB1       13 200          6 0.6389971  5 0.9861482 0.9861482
```

### Reading the Output Honestly

Three columns exist to stop a scan from flattering itself.

`n_carriers` and the `min_count` floor: a feature a handful of samples
carry produces a large estimate with a standard error to match, and
scanning thousands of those is how a scan manufactures a hit. Features
below the floor are skipped and counted:

``` r

res <- hlaAssociation(cohort, outcome, min_count = 10, verbose = FALSE)
attr(res, "n_skipped")
#> [1] 26
attr(res, "family")
#> [1] "binomial"
```

`n`: incomplete typing means different features were fit on different
subsets, because a sample whose locus did not resolve drops out of that
locus’s models only. Rows with very different `n` are different
analyses.

`p_adj`: the number of tests is the number of features, which you did
not choose. The adjustment runs over every feature tested, not over the
rows you happen to look at.

## Function Reference

### alleleFrequency()

| Argument        | Description                                  |
|-----------------|----------------------------------------------|
| `x`             | An `hla_genotype` or `hla_pairs` object      |
| `loci`          | Loci to tabulate                             |
| `at_resolution` | Field count to truncate to before counting   |
| `conf_level`    | Coverage of the Wilson interval              |
| `min_count`     | Drop alleles seen fewer than this many times |

### hweTest()

| Argument | Description                                |
|----------|--------------------------------------------|
| `method` | `"exact"` (default) or `"chisq"`           |
| `n_sim`  | Permutations for the exact test            |
| `seed`   | Makes the Monte Carlo p-value reproducible |

### hlaHaplotypes()

| Argument          | Description                                          |
|-------------------|------------------------------------------------------|
| `loci`            | Exactly two loci                                     |
| `tol`, `max_iter` | EM convergence tolerance and cap                     |
| `min_freq`        | Drop haplotypes below this frequency from the output |

### hlaLD()

| Argument | Description                                      |
|----------|--------------------------------------------------|
| `loci`   | Every pair among these loci is scored            |
| `detail` | One row per haplotype rather than per locus pair |

### hlaDivergence()

| Argument    | Description                               |
|-------------|-------------------------------------------|
| `metric`    | `"grantham"` (default) or `"hamming"`     |
| `domain`    | `"abd"` (default) or `"all"`              |
| `aggregate` | `"none"` (default), `"class"` or `"mean"` |

### hlaAssociation()

| Argument | Description |
|----|----|
| `outcome` | Vector, named vector, [`hlaMeta()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaMeta.md) column name, or `Surv` |
| `level` | `"allele"` (default), `"residue"` or `"position"` |
| `covariates` | A data.frame, or [`hlaMeta()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaMeta.md) column names |
| `test` | `"wald"` (default) or `"lrt"` |
| `min_count` | Minimum samples on each side of a feature |
| `correction` | Any [`p.adjust()`](https://rdrr.io/r/stats/p.adjust.html) method, or `"none"` |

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
