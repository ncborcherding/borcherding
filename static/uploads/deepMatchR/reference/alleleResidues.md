# Residues Carried by HLA Alleles at IMGT Positions

Returns the amino acid each allele carries at each requested position,
in IMGT mature-protein numbering – position 1 is the first residue after
the signal peptide, which is the numbering the eplet registry, the
published pocket definitions and the HLA literature all use.

This is the primitive underneath \[hlaDosage()\] and
\[positionVariability()\]. Reach for it directly when you want the
residues themselves rather than an encoding of them.

## Usage

``` r
alleleResidues(
  alleles,
  positions = NULL,
  domain = c("abd", "all"),
  locus = NULL,
  use_cache = TRUE,
  verbose = TRUE
)
```

## Arguments

- alleles:

  Character vector of allele names, at any field depth. Names are
  resolved against IMGT the same way \[getAlleleSequence()\] resolves
  them, so \`"A\*02:01"\` finds the expressed four-field allele.

- positions:

  Integer vector of mature-protein positions. \`NULL\` (the default)
  uses \`domain\`.

- domain:

  Which positions to return when \`positions\` is \`NULL\`. \`"abd"\` is
  the antigen-binding domain – the alpha1 and alpha2 domains of a class
  I heavy chain (1-182), the beta1 domain of a class II beta chain
  (1-94), the alpha1 domain of a class II alpha chain (1-84). \`"all"\`
  is every position the locus reference allele has.

- locus:

  Locus name. \`NULL\` infers it from \`alleles\`, which must then all
  be from one locus, since each locus has its own coordinate system.

- use_cache:

  Logical; whether to use the session caches for the IMGT set and for
  per-allele projections.

- verbose:

  Logical; report alleles that could not be placed.

## Value

A character matrix, one row per input allele and one column per
position, with positions as column names. \`NA\` marks a position the
allele's IMGT entry does not cover – which is common, since many entries
are translations of exon 2 alone. \`"-"\` marks a deletion relative to
the reference allele.

## Details

Numbering is derived by aligning each allele to its locus's IMGT
reference allele and reading positions off the reference, rather than
from IMGT's alignment files. Positions an allele inserts relative to the
reference are dropped: IMGT names those with letter suffixes (\`104A\`),
which this coordinate system cannot express. No such insertion occurs in
the antigen-binding domain of any classical locus.

Requires the IMGT/HLA protein set, which \`immReferent\` downloads and
caches on first use.

## See also

\[hlaDosage()\] to encode these residues for modelling,
\[positionVariability()\] to summarise variability across them,
\[getAlleleSequence()\] for the unaligned sequences.

## Examples

``` r
# \donttest{
# Requires the IMGT/HLA protein set (downloaded and cached by immReferent).
res <- alleleResidues(c("DRB1*01:01", "DRB1*04:01", "DRB1*15:01"),
                      positions = c(11, 13, 57, 71, 86))
#> Creating immReferent cache directory at: /home/runner/.immReferent
res
#>            11  13  57  71  86 
#> DRB1*01:01 "L" "F" "D" "R" "G"
#> DRB1*04:01 "V" "H" "D" "K" "G"
#> DRB1*15:01 "P" "R" "D" "A" "V"

# Position 86 is the classic DRB1 glycine/valine dimorphism.
table(res[, "86"])
#> 
#> G V 
#> 2 1 
# }
```
