# Getting Started with deepMatchR

## Introduction

Human leukocyte antigen (HLA) molecules are central to both innate and
adaptive immune responses. Characterizing HLA antibodies and typing
plays a pivotal role in bone marrow and solid organ transplantation.

**deepMatchR** provides a collection of tools that use advanced
statistical approaches and deep learning to better characterize HLA
immunogenicity for clinical and research applications.

**Key capabilities include:**

- Sequence-level mismatch quantification (amino acid and eplet)
- Peptide-MHC binding prediction
- Visualization of antibody reactivity data
- Integration with standard HLA nomenclature

For more information, visit the [deepMatchR GitHub
repository](https://github.com/BorchLab/deepMatchR).

### Installation

``` r

# Install from Bioconductor (when available)
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("deepMatchR")

# Or install the development version from GitHub
# remotes::install_github("BorchLab/deepMatchR")
```

### Quick Start

``` r

library(deepMatchR)
library(ggplot2)
```

## Working with HLA Data

### Built-in Example Data

**deepMatchR** includes simulated assay data for learning and testing:

1.  **Class I SAB** - Single Antigen Bead assay results
2.  **Class II SAB** - Single Antigen Bead assay results
3.  **PRA** - Panel Reactive Antibody assay results

``` r

data("deepMatchR_example")
```

#### Data Format Requirements

For downstream analysis, your data must include these columns:

| Column        | Description             | Example            |
|---------------|-------------------------|--------------------|
| `BeadID`      | Unique bead identifier  | 1, 2, 3…           |
| `SpecAbbr`    | Abbreviated specificity | A01, B35           |
| `Specificity` | Full specificity string | “A*01:01, B*07:01” |
| `NormalValue` | Measured MFI value      | 15234              |

``` r

# Class I SAB example
head(deepMatchR_example[[1]], 3)
#>   BeadID         SpecAbbr       Specificity NormalValue  RawData CountValue
#> 1      1  -,-,-,-,-,-,-,-       -,-,-,-,-,-          NA    48.04         77
#> 2      2  -,-,-,-,-,-,-,-       -,-,-,-,-,-          NA 14068.42         78
#> 3      3 A1,-,-,-,-,-,-,- A*01:01,-,-,-,-,-           0    37.41         73

# Class II SAB example
head(deepMatchR_example[[2]], 3)
#>   BeadID          SpecAbbr                      Specificity  RawData
#> 1      1   -,-,-,-,-,-,-,-          -,-,-,-,-,-,-,-,-,-,-,-    15.51
#> 2      2   -,-,-,-,-,-,-,-          -,-,-,-,-,-,-,-,-,-,-,- 13759.52
#> 3      3 DR1,-,-,-,-,-,-,- DRB1*01:01,-,-,-,-,-,-,-,-,-,-,-   131.86
#>   NormalValue CountValue
#> 1          NA        128
#> 2          NA         56
#> 3       75.22        117

# PRA example
head(deepMatchR_example[[3]], 3)
#>     BeadID               SpecAbbr                         Specificity
#> 98       1                                                           
#> 99       2                                                           
#> 100      3 A2,-,B46,-,Bw6,-,Cw1,- A*02:01,A*02:07,B*46:01,-,C*01:02,-
#>     NormalValue RawData CountValue
#> 98           NA   12.13        272
#> 99           NA 9209.35        277
#> 100       551.9  602.17        152
```

### Creating HLA Genotypes

The
[`hlaGeno()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaGeno.md)
function creates standardized genotype objects used throughout the
package.

``` r

# Define recipient and donor genotypes
recipient <- data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02", B_2 = "B*08:01",
  DQA1_1 = "DQA1*02:01", DQA1_2 = "DQA1*05:05",
  DQB1_1 = "DQB1*02:02", DQB1_2 = "DQB1*03:01"
)

donor <- data.frame(
  A_1 = "A*03:01", A_2 = "A*24:02",
  B_1 = "B*44:02", B_2 = "B*51:01",
  DQA1_1 = "DQA1*05:05", DQA1_2 = "DQA1*01:02",
  DQB1_1 = "DQB1*06:02", DQB1_2 = "DQB1*03:01"
)

# Create genotype objects
rgeno <- hlaGeno(recipient)
dgeno <- hlaGeno(donor)
```

### Inspecting a Genotype

Reach for the accessors rather than the object’s internals. They are the
supported interface, and they answer questions the wide layout cannot
express on its own.

``` r

geno <- hlaGeno(data.frame(
  A_1 = "A*01:01",             A_2 = "A*02:01",
  B_1 = "B*07:02",             B_2 = "B*07:02",
  DRB1_1 = "DRB1*15:01/DRB1*15:03", DRB1_2 = "DRB1*04:01",
  stringsAsFactors = FALSE
))

hlaLoci(geno)
#> [1] "A"    "B"    "DRB1"
hlaSamples(geno)
#> [1] "sample1"
```

[`isHomozygous()`](https://www.borch.dev/uploads/deepMatchR/reference/isHomozygous.md)
reports per locus, and distinguishes “the two copies agree” from “we
cannot tell”:

``` r

isHomozygous(geno)
#>             A    B DRB1
#> sample1 FALSE TRUE   NA
```

B is homozygous. DRB1 is `NA` rather than `FALSE`, because one of its
copies is an ambiguity list – the answer is genuinely unknown, and
reporting `FALSE` would be a guess.
[`isAmbiguous()`](https://www.borch.dev/uploads/deepMatchR/reference/isAmbiguous.md)
says which copy is the unresolved one:

``` r

isAmbiguous(geno)
#>           A_1   A_2   B_1   B_2 DRB1_1 DRB1_2
#> sample1 FALSE FALSE FALSE FALSE   TRUE  FALSE
typingResolution(geno)
#>         A_1 A_2 B_1 B_2 DRB1_1 DRB1_2
#> sample1   2   2   2   2      2      2
```

[`typingResolution()`](https://www.borch.dev/uploads/deepMatchR/reference/typingResolution.md)
is per copy too, so a cohort with serologic DQ alongside NGS-typed A, B
and C reports honestly instead of collapsing to one number for the
sample.

### Reading Other Formats

[`loadHLA()`](https://www.borch.dev/uploads/deepMatchR/reference/loadHLA.md)
reads typing files and scores the format rather than guessing at it.
Five formats ship:

``` r

hlaFormats()
#>     format                                                description
#> 1 glstring           GL String, the ASHI/IHIWS genotype list standard
#> 2      hml       HML, the NMDP XML container (needs the xml2 package)
#> 3     long            One row per call, with locus and allele columns
#> 4 serology    Legacy serologic archive with A1/A2/B1/B2 style columns
#> 5     wide One row per sample, <locus>_<copy> columns of allele names
```

`"glstring"` is the ASHI/IHIWS standard and `"hml"` is the NMDP’s XML
container, which carries GL Strings inside it.
[`registerHLAFormat()`](https://www.borch.dev/uploads/deepMatchR/reference/registerHLAFormat.md)
adds a site’s own export without waiting for a package release, which is
worth more than a drawer of half-tested vendor readers for formats that
have no published specification.

### GL Strings

A GL String is the ASHI/IHIWS way of writing a genotype as text, and it
is what HML carries internally. The operators are read in precedence
order: `/` is ambiguity within a copy, `+` joins the copies at a locus,
`^` joins loci, `~` marks phase and `|` separates whole alternative
genotypes.

``` r

gl <- paste0("HLA-A*01:01+HLA-A*02:01^",
             "HLA-B*07:02+HLA-B*44:02^",
             "HLA-DRB1*15:01+HLA-DRB1*04:01")
head(as.data.frame(parseGLString(gl)), 4)
#>   sample_id locus copy  allele allele_raw call_type resolution candidates
#> 1   sample1     A    1 A*01:01    A*01:01    allele          2    A*01:01
#> 2   sample1     A    2 A*02:01    A*02:01    allele          2    A*02:01
#> 3   sample1     B    1 B*07:02    B*07:02    allele          2    B*07:02
#> 4   sample1     B    2 B*44:02    B*44:02    allele          2    B*44:02
#>   locus_src
#> 1  glstring
#> 2  glstring
#> 3  glstring
#> 4  glstring
```

[`asGLString()`](https://www.borch.dev/uploads/deepMatchR/reference/asGLString.md)
goes back the other way, and keeps an ambiguity list intact:

``` r

asGLString(geno)
#>                                                                                        sample1 
#> "HLA-A*01:01+HLA-A*02:01^HLA-B*07:02+HLA-B*07:02^HLA-DRB1*15:01/HLA-DRB1*15:03+HLA-DRB1*04:01"
```

Two of the five operators have no column to live in, because a table
with one row per copy cannot hold them. They are carried as attributes
instead, so nothing is lost silently.

`|` lists alternative whole genotypes. The parse keeps the **first** one
and records how many were offered:

``` r

amb <- parseGLString("HLA-A*01:01+HLA-A*02:01|HLA-A*01:02+HLA-A*02:05")
attr(amb, "n_genotypes")
#> sample1 
#>       2
```

Two genotypes were given and the rows describe the first. Check this
attribute before treating a parsed GL String as a single typing; if you
need the other alternatives, split the string on `|` yourself and parse
each piece.

`~` marks phase, which is kept as haplotype labels in the `phase`
attribute:

``` r

ph <- parseGLString("HLA-A*01:01~HLA-B*07:02+HLA-A*02:01~HLA-B*44:02")
attr(ph, "phase")
#> [1] "h1" "h2" "h1" "h2"
```

The four rows are A and B at two copies each, and `h1`/`h2` say which
haplotype each one came from – so A\*01:01 travels with B\*07:02. The
`copy` column alone could not tell you that, since copy number is a slot
and not a chromosome.

### Allele Names

Names arrive at mixed depths, under retired designations, and as codes.

[`hlaResolution()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaResolution.md)
changes a name’s depth. The expression suffix goes with the fields that
carried it, since the suffix qualifies the full name:

``` r

hlaResolution(c("A*01:01:01:01", "A*01:01:01:02N", "B*07:02"), fields = 2)
#> [1] "A*01:01" "A*01:01" "B*07:02"
```

[`validateAllele()`](https://www.borch.dev/uploads/deepMatchR/reference/validateAllele.md)
says whether IMGT still recognises a name, and what replaced it when it
does not:

``` r

validateAllele(c("A*01:01:01:01", "A*01:01", "A*01:34N", "A*01:AB"),
               verbose = FALSE)
#>          allele locus         status replaced_by
#> 1 A*01:01:01:01     A        current        <NA>
#> 2       A*01:01     A low_resolution        <NA>
#> 3      A*01:34N     A        deleted   01:01:38L
#> 4       A*01:AB     A           code        <NA>
#>                                reason n_alleles
#> 1                                <NA>         1
#> 2                                <NA>       306
#> 3 Shown to be expressed at low levels        NA
#> 4                                <NA>        NA
```

`low_resolution` is not a complaint – it is how most laboratories
report, and `n_alleles` counts how many current alleles the name covers.
A `deleted` name carries the committee’s own account of what happened.

[`toPGroup()`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md)
and
[`toGGroup()`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md)
map a name onto IMGT’s two equivalence classes. They need different
resolutions, and that is a fact about the nomenclature rather than a
limitation here: a two-field name fixes the protein, so it fixes the
P-group, but synonymous variation splits one protein across several
G-groups.

``` r

toPGroup(c("A*01:01", "B*07:02"), verbose = FALSE)
#>    allele locus    group n_candidates
#> 1 A*01:01     A A*01:01P            1
#> 2 B*07:02     B B*07:02P            1
toGGroup(c("A*01:01:01:01", "C*07:01"), verbose = FALSE)
#>          allele locus       group n_candidates
#> 1 A*01:01:01:01     A A*01:01:01G            1
#> 2       C*07:01     C        <NA>            8
```

`C*07:01` covers eight G-groups, so
[`toGGroup()`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md)
reports the count and returns no group rather than picking one.
[`expandMAC()`](https://www.borch.dev/uploads/deepMatchR/reference/expandMAC.md)
resolves NMDP multiple-allele codes once
[`updateMACData()`](https://www.borch.dev/uploads/deepMatchR/reference/updateMACData.md)
has cached the registry; the registry is a 50 MB download published
under NMDP’s own terms, so it is not bundled.

### Simulated Cohorts

When you need example data rather than your own typing – for a test, a
teaching example, or to try a verb before pointing it at real patients –
[`simulateCohort()`](https://www.borch.dev/uploads/deepMatchR/reference/simulateCohort.md)
draws in silico individuals. Two alleles are sampled per locus
independently, which is Hardy-Weinberg sampling, so homozygotes turn up
at the expected rate.

``` r

cohort <- simulateCohort(n = 6, loci = c("A", "B", "DRB1"), seed = 1,
                         verbose = FALSE)
cohort
#> HLA Genotype Data
#> -----------------
#> Loci present: A, B, DRB1 
#> Number of samples: 6 
#> 
#>   sample_id     A_1     A_2     B_1     B_2     DRB1_1     DRB1_2
#> 1     sim01 A*02:49 A*11:36 B*18:97 B*58:85 DRB1*16:78 DRB1*01:22
#> 2     sim02 A*32:18 A*31:74 B*46:85 B*58:85 DRB1*13:86 DRB1*15:33
#> 3     sim03 A*32:18 A*02:49 B*58:85 B*53:63 DRB1*09:24 DRB1*09:24
#> 4     sim04 A*11:05 A*02:49 B*58:85 B*46:50 DRB1*08:88 DRB1*01:22
#> 5     sim05 A*32:18 A*32:18 B*56:57 B*56:57 DRB1*15:20 DRB1*15:33
#> 6     sim06 A*02:49 A*34:28 B*46:85 B*46:85 DRB1*01:22 DRB1*01:22
hlaAlleles(cohort)
#>       A_1       A_2       B_1       B_2       DRB1_1       DRB1_2      
#> sim01 "A*02:49" "A*11:36" "B*18:97" "B*58:85" "DRB1*16:78" "DRB1*01:22"
#> sim02 "A*32:18" "A*31:74" "B*46:85" "B*58:85" "DRB1*13:86" "DRB1*15:33"
#> sim03 "A*32:18" "A*02:49" "B*58:85" "B*53:63" "DRB1*09:24" "DRB1*09:24"
#> sim04 "A*11:05" "A*02:49" "B*58:85" "B*46:50" "DRB1*08:88" "DRB1*01:22"
#> sim05 "A*32:18" "A*32:18" "B*56:57" "B*56:57" "DRB1*15:20" "DRB1*15:33"
#> sim06 "A*02:49" "A*34:28" "B*46:85" "B*46:85" "DRB1*01:22" "DRB1*01:22"
```

The default allele pool is drawn from the eplet registry bundled with
the package, so a simulated cohort can be scored by the eplet functions
with no network access at all:

``` r

pairs <- simulateCohort(n = 4, loci = c("A", "B"), seed = 2,
                        return = "pairs", verbose = FALSE)
matchLoad(pairs, metric = "eplet", verbose = FALSE)
#>   pair_id recipient_id donor_id direction metric locus value
#> 1  pair01        sim01    sim02       HvG  eplet     A     5
#> 2  pair01        sim01    sim02       HvG  eplet     B     2
#> 3  pair02        sim03    sim04       HvG  eplet     A     5
#> 4  pair02        sim03    sim04       HvG  eplet     B     0
```

Two things are worth being clear about. First, the default frequencies
are *structurally* realistic – skewed, with sharing between individuals
– but they are **not** population-realistic, so no allele in a default
cohort means anything epidemiologically. Pass your own table to
`frequencies` for that. Second, DRB3, DRB4 and DRB5 are not drawn
independently: their copy number follows the DR haplotype groups, which
is why a simulated cohort exercises all three states of
[`copyNumber()`](https://www.borch.dev/uploads/deepMatchR/reference/copyNumber.md).

``` r

dr <- simulateCohort(n = 6, loci = c("DRB1", "DRB3", "DRB4", "DRB5"),
                     seed = 1, verbose = FALSE)
copyNumber(dr)
#>       DRB1 DRB3 DRB4 DRB5
#> sim01    2    0    0    2
#> sim02    2    0    0    0
#> sim03    2    2    0    0
#> sim04    2    1    0    1
#> sim05    2    1    0    1
#> sim06    2    1    1    0
```

### Match Grades

[`matchGrade()`](https://www.borch.dev/uploads/deepMatchR/reference/matchGrade.md)
reports the “X of N” grade donor selection actually runs on. `panel`
names the conventional loci – `"6"` is A, B and DRB1, `"8"` adds C,
`"10"` adds DQB1, `"12"` adds DPB1 – and `level` switches between
comparing alleles and comparing serologic equivalents.

``` r

pair_geno <- hlaGeno(data.frame(
  sample_id = c("recipient", "donor"),
  A_1    = c("A*01:01", "A*01:01"),
  A_2    = c("A*01:01", "A*02:01"),
  B_1    = c("B*07:02", "B*07:02"),
  B_2    = c("B*08:01", "B*08:01"),
  DRB1_1 = c("DRB1*03:01", "DRB1*03:01"),
  DRB1_2 = c("DRB1*04:01", "DRB1*04:01"),
  stringsAsFactors = FALSE
))

rd_pair <- pairHLA(pair_geno, recipient = "recipient", donor = "donor",
                   verbose = FALSE)
matchGrade(rd_pair, panel = "6", verbose = FALSE)
#>   pair_id recipient_id donor_id grade matched compared mm_hvg mm_gvh
#> 1   pair1    recipient    donor   5/6       5        6      1      0
#>   uncomparable     loci
#> 1            0 A,B,DRB1
```

That pair is the textbook one-way mismatch, and it shows why the grade
and the mismatch counts are reported separately. The recipient is
homozygous `A*01:01`; the donor carries `A*01:01` and `A*02:01`. One of
the two A slots is matched, so the grade is 5 of 6 – but the donor’s
`A*02:01` is foreign to the recipient while the recipient carries
nothing the donor lacks, so the mismatch exists in the host-versus-graft
direction only. Swap the two and the directions swap with them. A
measure that counted slots in both directions would report one mismatch
either way and lose the distinction that decides a transplant.

``` r

matchGrade(rd_pair, panel = "6", return = "per_locus", verbose = FALSE)
#>   pair_id recipient_id donor_id locus n_recipient n_donor matched compared
#> 1   pair1    recipient    donor     A           2       2       1        2
#> 2   pair1    recipient    donor     B           2       2       2        2
#> 3   pair1    recipient    donor  DRB1           2       2       2        2
#>   mm_hvg mm_gvh uncomparable
#> 1      1      0            0
#> 2      0      0            0
#> 3      0      0            0
```

Antigen-level grading compares serologic equivalents instead of alleles,
which is the classic 6/6 kidney grade. `A*02:01` and `A*02:06` are
different alleles but both are A2:

``` r

split_geno <- hlaGeno(data.frame(
  sample_id = c("recipient", "donor"),
  A_1 = c("A*02:01", "A*02:06"),
  A_2 = c("A*01:01", "A*01:01"),
  stringsAsFactors = FALSE
))
split_pair <- pairHLA(split_geno, recipient = "recipient", donor = "donor",
                      verbose = FALSE)

matchGrade(split_pair, verbose = FALSE)$grade                   # allele level
#> [1] "1/2"
matchGrade(split_pair, level = "antigen", verbose = FALSE)$grade # antigen level
#> [1] "2/2"
```

DRB3, DRB4 and DRB5 are graded from their copy number rather than from a
column count, which is what the calls table was built for. A gene one
side carries and the other genuinely lacks is one slot compared and a
mismatch in that side’s direction; a gene both sides lack contributes to
neither the numerator nor the denominator, so a shared absence is never
credited as a match.

``` r

drb_geno <- hlaGeno(data.frame(
  sample_id = c("recipient", "donor"),
  DRB1_1 = c("DRB1*03:01", "DRB1*01:01"),
  DRB1_2 = c("DRB1*03:01", "DRB1*01:01"),
  DRB3_1 = c("DRB3*01:01", "DRBX*NNNN"),
  DRB3_2 = c("DRB3*01:01", "DRBX*NNNN"),
  stringsAsFactors = FALSE
))
drb_pair <- pairHLA(drb_geno, recipient = "recipient", donor = "donor",
                    verbose = FALSE)

matchGrade(drb_pair, return = "per_locus", verbose = FALSE)
#>   pair_id recipient_id donor_id locus n_recipient n_donor matched compared
#> 1   pair1    recipient    donor  DRB1           2       2       0        2
#> 2   pair1    recipient    donor  DRB3           2       0       0        2
#>   mm_hvg mm_gvh uncomparable
#> 1      1      1            0
#> 2      0      1            0
```

### DPB1 Permissiveness

DPB1 is mismatched in most unrelated-donor transplants, so the grade is
rarely the useful number there.
[`dpb1TCE()`](https://www.borch.dev/uploads/deepMatchR/reference/dpb1TCE.md)
sorts DPB1 alleles into T-cell-epitope immunogenicity groups – 1 the
most immunogenic, 3 the least – and classifies a mismatch by comparing
groups.

``` r

dp_geno <- hlaGeno(data.frame(
  sample_id = c("recipient", "donor"),
  DPB1_1 = c("DPB1*04:01", "DPB1*03:01"),
  DPB1_2 = c("DPB1*04:02", "DPB1*04:01"),
  stringsAsFactors = FALSE
))
dp_pair <- pairHLA(dp_geno, recipient = "recipient", donor = "donor",
                   verbose = FALSE)

dpb1TCE(dp_pair, verbose = FALSE)
#>   pair_id recipient_id donor_id rec_group don_group mismatch     classification
#> 1   pair1    recipient    donor         3         2     TRUE non-permissive HvG
```

The donor carries group 2 against a group 3 recipient, so the recipient
can respond to material the graft carries: non-permissive in the
host-versus-graft direction. See the *Clinical Matching* article for the
full treatment, including why a DPB1-identical pair is reported as
`"matched"` rather than permissive.

## Sequence-Level Analysis

### Retrieving Allele Sequences

The
[`getAlleleSequence()`](https://www.borch.dev/uploads/deepMatchR/reference/getAlleleSequence.md)
function retrieves protein sequences from the IMGT/HLA database.

``` r

# Get the amino acid sequence for A*01:01
a0101_seq <- getAlleleSequence("A*01:01")
```

``` r

# View first 50 amino acids
substr(a0101_seq, 1, 50)
#> [1] "MAVMAPRTLLLLLSGALALTQTWAGSHSMRYFFTSVSRPGRGEPRFIAVG"
```

### Quantifying Amino Acid Mismatches

The
[`quantifyMismatch()`](https://www.borch.dev/uploads/deepMatchR/reference/quantifyMismatch.md)
function compares two protein sequences and counts differences. You can
optionally filter by biophysical properties.

#### Basic Usage

``` r

seq1 <- "YFAMYGEKVAHTHVDTLYVRYHY"
seq2 <- "YFDMYGEKVAHTHVDTLYVRFHY"

# Count all mismatches
quantifyMismatch(seq1, seq2)
#> [1] 2
```

#### Filtering by Biophysical Properties

**deepMatchR** uses these classification models:

- **Charge:** K/R/H = positive; D/E = negative; others = neutral
- **Polarity:** Nonpolar {A,V,L,I,P,M,F,W,G}; Polar
  {S,T,N,Q,Y,C,H,K,R,D,E}

``` r

# Only charge-changing mismatches
quantifyMismatch(seq1, 
                 seq2, 
                 filter_charge = TRUE)
#> [1] 1

# Only polarity-changing mismatches
quantifyMismatch(seq1, 
                 seq2, 
                 filter_polarity = TRUE)
#> [1] 2

# Both charge AND polarity changing
quantifyMismatch(seq1, 
                 seq2, 
                 filter_charge = TRUE, 
                 filter_polarity = TRUE)
#> [1] 1
```

#### Detailed Position-by-Position Analysis

``` r

details <- quantifyMismatch(seq1, 
                            seq2, 
                            return = "detail")
head(details)
#>   alignment_position ref alt is_gap_ref is_gap_alt is_mismatch charge_ref
#> 1                  1   Y   Y      FALSE      FALSE       FALSE        neu
#> 2                  2   F   F      FALSE      FALSE       FALSE        neu
#> 3                  3   A   D      FALSE      FALSE        TRUE        neu
#> 4                  4   M   M      FALSE      FALSE       FALSE        neu
#> 5                  5   Y   Y      FALSE      FALSE       FALSE        neu
#> 6                  6   G   G      FALSE      FALSE       FALSE        neu
#>   charge_alt charge_change polarity_ref polarity_alt polarity_change counted
#> 1        neu         FALSE        polar        polar           FALSE   FALSE
#> 2        neu         FALSE     nonpolar     nonpolar           FALSE   FALSE
#> 3        neg          TRUE     nonpolar        polar            TRUE    TRUE
#> 4        neu         FALSE     nonpolar     nonpolar           FALSE   FALSE
#> 5        neu         FALSE        polar        polar           FALSE   FALSE
#> 6        neu         FALSE     nonpolar     nonpolar           FALSE   FALSE
```

The detail output includes:

- `is_mismatch`: Whether amino acids differ at this position
- `charge_change` / `polarity_change`: Whether that property changed
- `counted`: Whether this position counts toward the final tally

#### Function Reference

| Argument | Default | Description |
|----|----|----|
| `sequence1`, `sequence2` | – | Two protein sequences (same length) |
| `filter_charge` | `NULL` | Filter by charge change (`TRUE`/`FALSE`/`NULL`) |
| `filter_polarity` | `NULL` | Filter by polarity change (`TRUE`/`FALSE`/`NULL`) |
| `return` | `"count"` | Output type: `"count"` or `"detail"` |
| `na_action` | `"exclude"` | Handle unknown residues: `"exclude"`, `"error"`, `"count"` |

### Residues and Positions

Sequence comparison above counts differences between whole alleles. For
work at the level of individual residues – fine mapping, per-position
association testing, anything that has to line up with the eplet
registry – the alleles first have to be put into one coordinate system.

``` r

# IMGT mature-protein numbering: position 1 is the first residue after the
# signal peptide.
alleleResidues(c("DRB1*01:01", "DRB1*04:01", "DRB1*15:01"),
               positions = c(11, 13, 71, 86))
#>            11  13  71  86 
#> DRB1*01:01 "L" "F" "R" "G"
#> DRB1*04:01 "V" "H" "K" "G"
#> DRB1*15:01 "P" "R" "A" "V"
```

[`positionVariability()`](https://www.borch.dev/uploads/deepMatchR/reference/positionVariability.md)
says which positions vary, and
[`hlaDosage()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDosage.md)
turns a genotype object into the numeric matrix modelling wants, with
features named `DRB1_86_G`:

``` r

dr_cohort <- hlaGeno(data.frame(
  DRB1_1 = c("DRB1*15:01", "DRB1*04:01", "DRB1*03:01"),
  DRB1_2 = c("DRB1*15:01", "DRB1*11:01", "DRB1*13:01")
))

hlaDosage(dr_cohort, positions = c(11, 86), verbose = FALSE)
#>         DRB1_11_P DRB1_11_S DRB1_11_V DRB1_86_G DRB1_86_V
#> sample1         2         0         0         0         2
#> sample2         0         1         1         2         0
#> sample3         0         2         0         0         2
#> attr(,"features")
#>   locus position residue
#> 1  DRB1       11       P
#> 2  DRB1       11       S
#> 3  DRB1       11       V
#> 4  DRB1       86       G
#> 5  DRB1       86       V
#> attr(,"n_typed")
#>         DRB1
#> sample1    2
#> sample2    2
#> sample3    2
```

The [Sequence & Mismatch
Analysis](https://www.borch.dev/uploads/deepMatchR/articles/sequence-analysis.md)
article covers the coordinate system, the antigen-binding domain
defaults, and what the dosage denominator means when a locus is only
half typed.

## Donor-Recipient Matching

### Calculating Mismatch Load

The
[`calculateMismatchLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateMismatchLoad.md)
function aggregates amino acid mismatches across HLA loci between a
donor and recipient.

#### Total Mismatch Load

``` r

calculateMismatchLoad(rgeno, 
                      dgeno, 
                      parallel = FALSE)
#> [1] 378
```

#### Per-Locus Breakdown

``` r

per_locus <- calculateMismatchLoad(
  rgeno, dgeno,
  return = "per_locus",
  parallel = FALSE
)
per_locus
#>   locus mismatch_load
#> 1     A            96
#> 2     B           128
#> 3  DQA1            71
#> 4  DQB1            83
```

#### Pairwise Allele Matrix

View mismatches between each recipient-donor allele pair at a specific
locus:

``` r

mB <- calculateMismatchLoad(
  rgeno, dgeno,
  return = "pairwise",
  pairwise_locus = "B",
  parallel = FALSE
)
mB
#>          donor
#> recipient B*44:02 B*51:01
#>   B*07:02      37      33
#>   B*08:01      31      27
```

#### Applying Filters

``` r

# Charge-changing mismatches only
calculateMismatchLoad(rgeno, 
                      dgeno, 
                      filter_charge = TRUE, 
                      parallel = FALSE)
#> [1] 140

# Polarity-changing mismatches only
calculateMismatchLoad(rgeno, 
                      dgeno, 
                      filter_polarity = TRUE, 
                      parallel = FALSE)
#> [1] 138

# Restrict to specific loci
calculateMismatchLoad(rgeno, 
                      dgeno, 
                      loci = "A", 
                      parallel = FALSE)
#> [1] 96
```

#### Function Reference

| Argument | Default | Description |
|----|----|----|
| `recipient`, `donor` | – | HLA genotypes from [`hlaGeno()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaGeno.md); `recipient` may instead be an `hla_pairs` object |
| `loci` | `NULL` | Restrict to specific loci (e.g., `c("A","B")`) |
| `filter_charge`, `filter_polarity` | `NULL` | Biophysical filters |
| `direction` | `"symmetric"` | Which side’s alleles are foreign: `"symmetric"`, `"HvG"`, `"GvH"` |
| `scoring` | `"legacy"` | How they are aggregated: `"legacy"`, `"all_pairs"`, `"min_recipient"` |
| `return` | `"total"` | `"total"`, `"per_locus"`, or `"pairwise"` |
| `pairwise_locus` | `NULL` | Locus for pairwise matrix |
| `parallel` | `TRUE` | Use parallel processing |

## Eplet Analysis

Eplets are short amino acid sequences that form antibody-binding
epitopes on HLA molecules. They are key determinants of HLA
immunogenicity.

### Quantifying Eplet Mismatches

The
[`quantifyEpletMismatch()`](https://www.borch.dev/uploads/deepMatchR/reference/quantifyEpletMismatch.md)
function calculates the number of non-shared eplets between two alleles.

``` r

# Basic eplet comparison (A1/A2 evidence level)
quantifyEpletMismatch("A*01:01", 
                      "A*02:01")
#> [1] 13

# Filter by exposition level
quantifyEpletMismatch("B*07:02", 
                      "B*44:02", 
                      exposition_filter = "High")
#> [1] 6

# Filter by reactivity confirmation
quantifyEpletMismatch("C*07:01", 
                      "C*06:02",
                      evidence_level = NULL,
                      reactivity_filter = "Confirmed")
#> [1] 9
```

### Calculating Eplet Load

The
[`calculateEpletLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateEpletLoad.md)
function calculates total donor-specific eplets across all loci.

#### Total Eplet Load

``` r

calculateEpletLoad(rgeno, 
                   dgeno)
#> [1] 19
```

#### Per-Locus Summary

``` r

per <- calculateEpletLoad(rgeno, 
                          dgeno, 
                          return = "per_locus")
per
#>   locus eplet_load
#> 1     A          4
#> 2     B          6
#> 3  DQA1          1
#> 4  DQB1          8
```

#### Pairwise Allele Matrix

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

#### Applying Evidence and Exposition Filters

``` r

# High-exposition eplets only
calculateEpletLoad(rgeno, 
                   dgeno, 
                   exposition_filter = "High")
#> [1] 15

# Antibody-confirmed eplets only
calculateEpletLoad(rgeno, 
                   dgeno, 
                   reactivity_filter = "Confirmed")
#> [1] 19

# All evidence levels (no filter)
calculateEpletLoad(rgeno, 
                   dgeno, 
                   evidence_level = NULL)
#> [1] 79
```

## Peptide Binding Prediction

### MHCnuggets Integration

The
[`predictMHCnuggets()`](https://www.borch.dev/uploads/deepMatchR/reference/predictMHCnuggets.md)
function provides an R interface to the MHCnuggets deep learning model
for peptide-MHC binding prediction.

> **Note:** This section needs the optional `basilisk` and `reticulate`
> packages and a managed Python environment, so it is skipped where
> those are not installed. It does not run on Windows at all, because of
> TensorFlow/HDF5 path length limits. The `pwm` and `netmhcpan` backends
> of
> [`calculatePeptideBindingLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculatePeptideBindingLoad.md)
> need no Python.

``` r

# Define peptides and allele
peptides <- c("SIINFEKL", "LLFGYPVYV")
allele <- "A*02:01"

# Predict binding affinity (IC50). The environment is built on first use, so
# this is wrapped: a machine that cannot provision it should not fail the
# whole article.
binding_results <- tryCatch(
  predictMHCnuggets(
    peptides = peptides,
    allele = allele,
    mhc_class = "I",
    rank_output = TRUE
  ),
  error = function(e) {
    message("MHCnuggets unavailable: ", conditionMessage(e))
    NULL
  }
)
#> Installing pyenv ...
#> Done! pyenv has been installed to '/home/runner/.local/share/r-reticulate/pyenv/bin/pyenv'.
#> Using Python: /home/runner/.pyenv/versions/3.10.22/bin/python3.10
#> Creating virtual environment '/home/runner/.cache/R/basilisk/1.24.0/deepMatchR/0.99.0/deepmatchrEnv_v2' ...
#> Done!
#> Installing packages: pip, wheel, setuptools
#> Installing packages: 'mhcnuggets==2.4.1', 'tensorflow==2.19.1'
#> Virtual environment '/home/runner/.cache/R/basilisk/1.24.0/deepMatchR/0.99.0/deepmatchrEnv_v2' successfully created.
#> Predicting for 2 peptides
#> Number of peptides skipped/total due to length 0 / 0
#> Building model
#> Closest allele found HLA-A02:01
#> BA_to_HLAp model found, predicting with BA_to_HLAp model...
#> Rank output selected, computing peptide IC50 ranks against human proteome peptides...
#> Writing output files...

if (!is.null(binding_results)) print(binding_results)
#>     peptide    ic50
#> 1  SIINFEKL 5600.06
#> 2 LLFGYPVYV  535.92
```

### Calculating Peptide Binding Load

The
[`calculatePeptideBindingLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculatePeptideBindingLoad.md)
function predicts transplant risk by analyzing peptide-HLA binding
between recipient molecules and donor-derived peptides.

**Workflow:**

1.  **Input processing** - Standardizes recipient/donor allele formats
2.  **Peptide derivation** - Generates mismatched peptides from sequence
    differences
3.  **Binding prediction** - Predicts IC50 using PWM, NetMHCpan, or
    MHCflurry
4.  **Risk calculation** - Aggregates predictions into risk scores

#### Total Risk Score

``` r

total_risk <- calculatePeptideBindingLoad(
  recipient = rgeno,
  donor = dgeno,
  return = "total"
)
print(total_risk)
#> [1] 2366
```

#### Per-Allele Summary

``` r

summary_load <- calculatePeptideBindingLoad(
  recipient = rgeno,
  donor = dgeno,
  return = "summary"
)
print(summary_load)
#>   hla_allele n_peptides n_strong n_weak risk_contribution
#> 1    A*01:01       1085        0    652            350.25
#> 2    A*02:01       1085        0    652            350.25
#> 3    B*07:02       1085        0    582            132.25
#> 4    B*08:01       1085        0    582            132.25
#> 5 DQA1*02:01       1085        0    652            350.25
#> 6 DQA1*05:05       1085        0    652            350.25
#> 7 DQB1*02:02       1085        0    652            350.25
#> 8 DQB1*03:01       1085        0    652            350.25
```

#### Detailed Peptide-Level Results

``` r

detailed_load <- calculatePeptideBindingLoad(
  recipient = rgeno,
  donor = dgeno,
  return = "detail"
)
head(detailed_load)
#>     peptide hla_allele predicted_ic50 binding_level contribution
#> 1 FDSDAASQR    A*01:01          10000    non_binder          0.0
#> 2 DSDAASQRM    A*01:01           2500          weak          0.5
#> 3 SDAASQRME    A*01:01          10000    non_binder          0.0
#> 4 DAASQRMEP    A*01:01           2500          weak          0.5
#> 5 AASQRMEPR    A*01:01           2500          weak          0.5
#> 6 ASQRMEPRA    A*01:01           2500          weak          0.5
```

## Visualizing Antibody Data

### Antibody Plots with `plotAntibodies()`

The
[`plotAntibodies()`](https://www.borch.dev/uploads/deepMatchR/reference/plotAntibodies.md)
function creates publication-quality visualizations of SAB and PRA assay
data.

#### SAB Bar Plot

``` r

plotAntibodies(
  result_file = deepMatchR_example[[1]],
  type = "SAB",
  bead_cutoffs = c(2000, 1000, 500, 250),
  add_table = TRUE,
  palette = "spectral",
  highlight_antigen = c("Bw4")
)
```

![](deepMatchR_files/figure-html/plot-sab-1.png)

#### PRA Bar Plot

``` r

plotAntibodies(
  result_file = deepMatchR_example[[3]],
  type = "PRA",
  class = "I",
  add_table = TRUE,
  palette = "spectral"
)
```

![](deepMatchR_files/figure-html/plot-pra-1.png)

#### Time-Series Trend Plot

Track antibody levels over multiple time points:

``` r

# Simulate longitudinal data
set.seed(123)
# Scale each bead's MFI by a random factor to stand in for a later draw.
scale_mfi <- function(df, lo, hi) {
  df$NormalValue <- df$NormalValue * runif(nrow(df), lo, hi)
  df
}

sab_data_list <- list(
  "01/01/2023" = deepMatchR_example[[1]],
  "02/01/2023" = scale_mfi(deepMatchR_example[[1]], 0.5, 0.8),
  "03/01/2023" = scale_mfi(deepMatchR_example[[1]], 1, 3)
)

plotAntibodies(
  result_file = sab_data_list,
  type = "SAB",
  plot_trend = TRUE,
  highlight_threshold = 5000,
  vline_dates = c("2023-02-15")
)
```

![](deepMatchR_files/figure-html/plot-trend-1.png)

### Eplet Reactivity Analysis with `epletAUC()`

The
[`epletAUC()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateAUC.md)
function calculates the Area Under the Curve (AUC) for eplet reactivity
across multiple MFI thresholds. This provides a more robust measure than
a single cutoff.

#### Visualize Reactivity Curves

``` r

epletAUC(
  result_file = deepMatchR_example[[1]],
  group_by = "evidence",
  evidence_level = c("A1", "A2", "B", "D"),
  plot_results = TRUE,
  cut_min = 250,
  cut_max = 10000,
  cut_step = 250,
  palette = "inferno"
)
```

![](deepMatchR_files/figure-html/eplet-auc-plot-1.png)

#### Get AUC Values as Data

``` r

auc_result <- epletAUC(
  result_file = deepMatchR_example[[1]],
  plot_results = FALSE,
  cut_min = 250,
  cut_max = 10000,
  cut_step = 250
)
head(auc_result)
#>     eplet      AUC total_count   loci  norm_AUC
#>    <char>    <num>       <int> <char>     <num>
#> 1:   82LR 7817.708          24   A; B 0.7817708
#> 2:    80I 7022.059          17   A; B 0.7022059
#> 3:   69AA 5641.667          15      B 0.5641667
#> 4:  163EW 6691.667          15   A; B 0.6691667
#> 5:    41T 9583.333          12      B 0.9583333
#> 6:  65QIA 4761.364          11      B 0.4761364
```

#### Advanced Filtering

``` r

epletAUC(
  result_file = deepMatchR_example[[1]],
  label = FALSE,
  plot_results = TRUE,
  eplet_filter = 10,      # Minimum bead count
  percPos_filter = 1.0    # Minimum positivity threshold
)
```

![](deepMatchR_files/figure-html/eplet-auc-filter-1.png)

### Eplet Visualization with `plotEplets()`

The
[`plotEplets()`](https://www.borch.dev/uploads/deepMatchR/reference/plotEplets.md)
function offers three visualization types for eplet reactivity data.

#### Treemap View

Ideal for an overview of eplet prominence. Tile area represents
importance (positive beads x positivity rate):

``` r

plotEplets(
  result_file = deepMatchR_example[[1]],
  plot_type = "treemap",
  cutoff = 2000,
  evidence_level = c("A1", "A2", "B"),
  percPos_filter = 0.4,
  palette = "spectral"
)
```

![](deepMatchR_files/figure-html/plot-treemap-1.png)

#### Bar Plot

Ranks eplets by positivity rate at a specific threshold:

``` r

plotEplets(
  result_file = deepMatchR_example[[1]],
  plot_type = "bar",
  group_by = "loci",
  cutoff = 2000,
  evidence_level = c("A1", "A2", "B"),
  percPos_filter = 0.4,
  top_eplets = 20,
  palette = "spectral"
)
```

![](deepMatchR_files/figure-html/plot-bar-1.png)

#### AUC Bar Plot

Ranks eplets by performance across multiple thresholds:

``` r

plotEplets(
 result_file = deepMatchR_example[[1]],
  plot_type = "AUC",
  percPos_filter = 0.4,
  group_by = "evidence_level",
  cut_min = 250,
  cut_max = 10000,
  cut_step = 250,
  top_eplets = 20,
  palette = "spectral"
)
```

![](deepMatchR_files/figure-html/plot-auc-bar-1.png)

## The Virtual Crossmatch

[`virtualCrossmatch()`](https://www.borch.dev/uploads/deepMatchR/reference/virtualCrossmatch.md)
puts a recipient’s antibody profile against a donor’s typing and reports
each donor allele as unacceptable, acceptable, or not on the panel.

``` r

candidate <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*24:02",
  B_1 = "B*08:01", B_2 = "B*57:01"
))
virtualCrossmatch(deepMatchR_example[[1]], candidate, cutoff = 2000,
                  verbose = FALSE)
#>   sample_id locus donor_allele       status     mfi n_beads beads
#> 1   sample1     A      A*01:01   acceptable    0.00       1     3
#> 2   sample1     A      A*24:02 unacceptable 6420.88       1    11
#> 3   sample1     B      B*08:01   acceptable    0.00       1    35
#> 4   sample1     B      B*57:01 unacceptable 9422.34       1    72
```

The third status is why the function exists. A panel carries about a
hundred alleles and a donor can be typed for one that is not among them,
so a donor with no unacceptable alleles but some untested ones is
predicted `"indeterminate"` rather than negative.

``` r

virtualCrossmatch(deepMatchR_example[[1]], candidate, level = "donor",
                  verbose = FALSE)
#>   sample_id n_alleles n_unacceptable n_not_on_panel max_mfi prediction
#> 1   sample1         4              2              0 9422.34   positive
```

[`deconvoluteEplets()`](https://www.borch.dev/uploads/deepMatchR/reference/deconvoluteEplets.md)
asks which eplets explain a reactivity pattern,
[`calculateCPRA()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateCPRA.md)
turns unacceptable antigens into a cPRA against a reference frequency
table, and
[`sabQC()`](https://www.borch.dev/uploads/deepMatchR/reference/sabQC.md)
flags the beads you should not read a cutoff off of. The *Clinical
Matching* and *Eplet Analysis* articles cover all three.

## Population Genetics and Association Testing

The same object supports cohort-level work.
[`alleleFrequency()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleFrequency.md)
tabulates frequencies with Wilson score intervals,
[`hweTest()`](https://www.borch.dev/uploads/deepMatchR/reference/hweTest.md)
checks Hardy-Weinberg with a Monte Carlo exact test, and
[`hlaHaplotypes()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaHaplotypes.md)
plus
[`hlaLD()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaLD.md)
give two-locus haplotype frequencies and linkage disequilibrium.

``` r

set.seed(42)
pop <- simulateCohort(n = 150, loci = c("A", "B"), verbose = FALSE)

head(alleleFrequency(pop, loci = "A", verbose = FALSE), 4)
#>   locus  allele count n_chromosomes  frequency   conf_low conf_high
#> 1     A A*25:31    90           300 0.30000000 0.25093966 0.3541175
#> 2     A A*11:61    48           300 0.16000000 0.12285355 0.2057437
#> 3     A A*33:07    26           300 0.08666667 0.05982890 0.1239560
#> 4     A A*33:90    25           300 0.08333333 0.05708087 0.1201216
hlaLD(pop, loci = c("A", "B"), verbose = FALSE)
#>   locus_1 locus_2 n_samples n_haplotypes        wn    dprime    chisq  df
#> 1       A       B       150          119 0.3154398 0.4667963 567.1628 361
#>        p_value
#> 1 2.245347e-11
```

The chi-square here is worth distrusting: 150 samples spread over a
hundred-odd haplotypes leaves most cells near-empty, which inflates the
statistic whether or not the loci are linked. `wn` and `dprime` are the
numbers to read at this sample size.

[`hlaAssociation()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaAssociation.md)
scans features against an outcome – alleles, residues, or whole
positions by an omnibus test – for continuous, binary and time-to-event
outcomes.

``` r

set.seed(7)
outcome <- rbinom(length(hlaSamples(pop)), 1, 0.35)
head(hlaAssociation(pop, outcome, min_count = 10, verbose = FALSE), 4)
#>   locus  allele   n n_carriers   estimate std_error statistic    p_value
#> 1     B B*55:04 150         33 -1.1523715 0.4674572 -2.465192 0.01369400
#> 2     A A*66:20 150         14 -1.3432108 0.7837406 -1.713846 0.08655698
#> 3     A A*33:90 150         25 -0.7137665 0.5028558 -1.419426 0.15577492
#> 4     A A*33:07 150         24  0.5639327 0.4024319  1.401312 0.16112072
#>       p_adj
#> 1 0.2191040
#> 2 0.6444829
#> 3 0.6444829
#> 4 0.6444829
```

And
[`hlaDivergence()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDivergence.md)
measures how far apart the two alleles one person carries are, which is
a per-individual biomarker rather than a cohort summary.

``` r

hlaDivergence(pop[1:4, ], aggregate = "class", verbose = FALSE)
#>   sample_id class n_loci divergence
#> 1    sim001     I      2   3.422652
#> 2    sim002     I      2   7.448091
#> 3    sim003     I      2   8.033242
#> 4    sim004     I      2   9.566298
```

The *Population Genetics & Association Testing* article covers all of
these, including why the Hardy-Weinberg default is an exact test and
what the association scan’s `n` and `min_count` columns are protecting
you from.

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
#> [1] ggplot2_4.0.4     deepMatchR_0.99.0 BiocStyle_2.40.0 
#> 
#> loaded via a namespace (and not attached):
#>  [1] ggfittext_0.10.4       gtable_0.3.6           dir.expiry_1.20.0     
#>  [4] xfun_0.63              bslib_0.12.0           lattice_0.23-1        
#>  [7] vctrs_0.7.3            tools_4.6.2            generics_0.1.4        
#> [10] stats4_4.6.2           parallel_4.6.2         tibble_3.3.1          
#> [13] pkgconfig_2.0.3        Matrix_1.7-6           data.table_1.18.6.1   
#> [16] RColorBrewer_1.1-3     S7_1.0.0               desc_1.4.3            
#> [19] S4Vectors_0.50.3       lifecycle_1.0.5        compiler_4.6.2        
#> [22] farver_2.1.2           textshaping_1.1.0      Biostrings_2.80.2     
#> [25] Seqinfo_1.2.0          htmltools_0.5.9        sass_0.5.0            
#> [28] yaml_2.3.12            pillar_1.11.1          pkgdown_2.2.1         
#> [31] crayon_1.5.3           jquerylib_0.1.4        cachem_1.1.0          
#> [34] basilisk_1.24.0        tidyselect_1.2.1       rvest_1.0.5           
#> [37] digest_0.6.39          stringi_1.8.9          dplyr_1.2.1           
#> [40] bookdown_0.48          labeling_0.4.3         fastmap_1.2.0         
#> [43] grid_4.6.2             treemapify_2.6.1       cli_3.6.6             
#> [46] magrittr_2.0.5         patchwork_1.3.2        withr_3.0.3           
#> [49] filelock_1.0.3         scales_1.4.0           rappdirs_0.3.4        
#> [52] rmarkdown_2.32         pwalign_1.8.0          XVector_0.52.0        
#> [55] httr_1.4.9             otel_0.3.0             reticulate_1.47.0     
#> [58] ragg_1.5.2             png_0.1-9              memoise_2.0.1         
#> [61] evaluate_1.0.5         knitr_1.52             IRanges_2.46.0        
#> [64] immReferent_1.1.1      rlang_1.3.0            Rcpp_1.1.2            
#> [67] glue_1.8.1             BiocManager_1.30.27    xml2_1.6.0            
#> [70] directlabels_2026.8.27 BiocGenerics_0.58.1    jsonlite_2.0.0        
#> [73] R6_2.6.1               systemfonts_1.3.4      fs_2.1.0
```

## Getting Help

If you have questions, suggestions, or encounter issues:

- **GitHub Issues:**
  [github.com/BorchLab/deepMatchR/issues](https://github.com/BorchLab/deepMatchR/issues)
