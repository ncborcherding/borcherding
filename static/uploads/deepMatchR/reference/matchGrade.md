# Antigen and allele match grades

The "X of N" grade that donor selection actually runs on: 6/6 and 8/8 in
solid organ, 8/8, 10/10 and 12/12 in haematopoietic cell transplant. The
grade counts matched \*slots\*; the mismatch counts beside it are
directional, because a homozygous recipient against a heterozygous donor
is a one-way mismatch and the two directions mean different things
clinically.

## Usage

``` r
matchGrade(x, ...)

# S3 method for class 'hla_pairs'
matchGrade(
  x,
  loci = NULL,
  panel = c("auto", "6", "8", "10", "12"),
  level = c("allele", "antigen"),
  at_resolution = 2L,
  denominator = c("observed", "panel"),
  return = c("summary", "per_locus"),
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_genotype'
matchGrade(
  x,
  donor,
  loci = NULL,
  panel = c("auto", "6", "8", "10", "12"),
  level = c("allele", "antigen"),
  at_resolution = 2L,
  denominator = c("observed", "panel"),
  return = c("summary", "per_locus"),
  verbose = TRUE,
  ...
)
```

## Arguments

- x:

  An \`hla_pairs\` object from \[pairHLA()\], or a single-sample
  \`hla_genotype\` acting as the recipient.

- ...:

  Unused.

- loci:

  Loci to grade. \`NULL\` (default) uses every locus present in both
  sides. Ignored unless \`panel\` is \`"auto"\`.

- panel:

  A conventional panel in place of \`loci\`: \`"6"\` is A, B and DRB1,
  \`"8"\` adds C, \`"10"\` adds DQB1 and \`"12"\` adds DPB1. \`"auto"\`
  (default) defers to \`loci\`.

- level:

  \`"allele"\` (default) or \`"antigen"\`.

- at_resolution:

  Field depth at which two alleles count as the same, 1 to 4. Defaults
  to 2. \`NULL\` compares the alleles exactly as typed. Unused when
  \`level = "antigen"\`.

- denominator:

  \`"observed"\` (default) or \`"panel"\`.

- return:

  \`"summary"\` (default), one row per pair, or \`"per_locus"\`.

- verbose:

  If \`TRUE\` (default), report the panel being graded.

- donor:

  When \`x\` is an \`hla_genotype\`, the donor \`hla_genotype\`.

## Value

A data frame. With \`return = "summary"\`, one row per pair carrying
\`matched\`, \`compared\`, \`grade\` (the printable "7/8"), \`mm_hvg\`,
\`mm_gvh\` and \`uncomparable\`. With \`return = "per_locus"\`, one row
per pair and locus carrying \`n_recipient\`, \`n_donor\`, \`matched\`,
\`compared\`, \`mm_hvg\` and \`mm_gvh\`.

## Details

\## What is counted

Three numbers come back per locus, and they answer different questions.

\* \`matched\` counts slots. It is the size of the largest pairing
between the recipient's and the donor's resolved alleles, where each
copy can be used once – so for every distinct allele it adds the smaller
of the two copy numbers. This is the numerator of the grade. \*
\`mm_hvg\` counts the \*distinct\* donor alleles the recipient does not
carry: the material a recipient immune system can see, which is what
matters for rejection and de novo DSA. \* \`mm_gvh\` is the mirror
image, the distinct recipient alleles the donor does not carry, which is
what matters for graft-versus-host disease.

The mismatch counts are over distinct alleles, not slots, and that is
the whole point of reporting them separately. A recipient typed
\`A\*01:01\`, \`A\*01:01\` against a donor typed \`A\*01:01\`,
\`A\*02:01\` is the textbook one-way mismatch: \`matched\` is 1,
\`mm_hvg\` is 1 (the donor's \`A\*02:01\` is foreign to the recipient)
and \`mm_gvh\` is 0 (the recipient carries nothing the donor lacks).
Reverse the two and the directions swap. Counting slots in both
directions would report 1 either way and lose the distinction.

\## DRB3, DRB4 and DRB5

These loci are the reason the grade cannot be a column count. Their copy
number follows the DRB1 haplotypes and runs 0, 1 or 2, so a fixed
denominator is wrong for most people. \[copyNumber()\] already separates
the three states, and this function uses them:

\* both sides typed and the gene genuinely absent – nothing to compare,
and under \`denominator = "observed"\` the locus contributes 0 to both
numerator and denominator rather than a free match; \* one side carrying
the gene and the other not – one slot compared, not matched, and a
mismatch in the direction of the side that carries it; \* a locus that
was never on the panel – absent from the result entirely, which is not
the same as a locus that was typed and came back empty.

\## Choosing a denominator

\`denominator = "observed"\` compares as many slots per locus as the
better typed of the two sides has, so an incompletely typed locus lowers
the denominator instead of silently scoring as mismatched. \`"panel"\`
fixes two slots per locus, which is the conventional reading of "8/8"
and assumes complete two-copy typing at every locus in \`loci\`; under
\`"panel"\` an untyped locus reads as 0 of 2.

\## Level

\`level = "allele"\` compares the alleles themselves, truncated to
\`at_resolution\` fields. The default of two fields is deliberate: a
clinical allele-level grade is a two-field grade, and comparing
four-field typings verbatim would score \`A\*02:01:01:01\` against
\`A\*02:01:01:02\` as a mismatch. \`level = "antigen"\` compares
serologic equivalents via \[toSerology()\], which is the classic 6/6
kidney grade. An allele with no serologic equivalent cannot be compared
at that level; those slots are dropped from the denominator and reported
in \`uncomparable\`.

## See also

\[matchLoad()\] for mismatch load rather than a grade, \[copyNumber()\]
for the DRB3/4/5 states this builds on.

## Examples

``` r
geno <- hlaGeno(data.frame(
  sample_id = c("recipient", "donor"),
  A_1    = c("A*01:01", "A*01:01"),
  A_2    = c("A*01:01", "A*02:01"),
  B_1    = c("B*07:02", "B*07:02"),
  B_2    = c("B*08:01", "B*08:01"),
  DRB1_1 = c("DRB1*03:01", "DRB1*03:01"),
  DRB1_2 = c("DRB1*04:01", "DRB1*04:01"),
  stringsAsFactors = FALSE
))
pairs <- pairHLA(geno, recipient = "recipient", donor = "donor",
                 verbose = FALSE)

# One-way mismatch at A: the grade is 5 of 6, foreign to the recipient only.
matchGrade(pairs, panel = "6", verbose = FALSE)
#>   pair_id recipient_id donor_id grade matched compared mm_hvg mm_gvh
#> 1   pair1    recipient    donor   5/6       5        6      1      0
#>   uncomparable     loci
#> 1            0 A,B,DRB1

matchGrade(pairs, panel = "6", return = "per_locus", verbose = FALSE)
#>   pair_id recipient_id donor_id locus n_recipient n_donor matched compared
#> 1   pair1    recipient    donor     A           2       2       1        2
#> 2   pair1    recipient    donor     B           2       2       2        2
#> 3   pair1    recipient    donor  DRB1           2       2       2        2
#>   mm_hvg mm_gvh uncomparable
#> 1      1      0            0
#> 2      0      0            0
#> 3      0      0            0
```
