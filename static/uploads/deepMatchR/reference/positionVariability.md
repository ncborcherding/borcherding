# Amino Acid Variability per IMGT Position

Summarises how variable each IMGT position is across a set of alleles:
Shannon entropy, the Wu-Kabat variability coefficient, and the number of
distinct residues observed. Use it to find the positions worth testing
or encoding, and to restrict \[hlaDosage()\] to them.

## Usage

``` r
positionVariability(x, ...)

# S3 method for class 'character'
positionVariability(
  x,
  loci = NULL,
  positions = NULL,
  domain = c("abd", "all"),
  at_resolution = NULL,
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_genotype'
positionVariability(
  x,
  loci = NULL,
  positions = NULL,
  domain = c("abd", "all"),
  weight = c("copies", "alleles"),
  at_resolution = NULL,
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_pairs'
positionVariability(x, ...)
```

## Arguments

- x:

  A character vector of allele names, an \`hla_genotype\`, or an
  \`hla_pairs\` object.

- ...:

  Unused.

- loci:

  Loci to summarise. \`NULL\` uses every locus present that can be
  numbered.

- positions:

  Integer vector of mature-protein positions. \`NULL\` uses \`domain\`.

- domain:

  Which positions to use when \`positions\` is \`NULL\`; see
  \[alleleResidues()\].

- at_resolution:

  Optional field depth (1-4) to truncate alleles to before looking up
  sequences.

- verbose:

  Logical; report dropped loci and unplaced alleles.

- weight:

  How to weight alleles. \`"copies"\` counts every typed copy in the
  cohort, so variability reflects the population actually sampled;
  \`"alleles"\` counts each distinct allele once, so it describes the
  locus rather than the cohort. A character vector of alleles is always
  \`"alleles"\`.

## Value

A data.frame, one row per locus and position:

- \`locus\`, \`position\`:

  The position, in mature-protein numbering.

- \`n\`:

  Sequences counted at this position.

- \`n_residues\`:

  Distinct residues observed.

- \`entropy\`:

  Shannon entropy in bits.

- \`entropy_norm\`:

  Entropy as a fraction of \`log2(n_residues)\`, so 0 is a single
  residue and 1 is a flat distribution over those observed. \`NA\` when
  only one residue occurs.

- \`wu_kabat\`:

  The Wu-Kabat variability coefficient, \`n \* k / f\`, where \`k\` is
  the number of distinct residues and \`f\` the count of the most
  common. 1 at an invariant position.

- \`consensus\`, \`consensus_freq\`:

  The most common residue and its frequency.

Rows are ordered by locus, then position. Positions no allele covers are
dropped.

## Details

Entropy and Wu-Kabat answer different questions and are both reported
because they disagree usefully. Entropy is driven by how evenly the
residues are spread, so a position with two common residues scores high.
Wu-Kabat is driven by how many distinct residues appear relative to the
most common one, so a position with one dominant residue and many rare
ones scores high. A position that both rank highly is variable by any
reading.

With \`weight = "copies"\` the counts are cohort allele counts, so
entropy is the entropy of the sampled population; with \`weight =
"alleles"\` every distinct allele counts once, which describes the locus
and is comparable across cohorts.

## See also

\[hlaDosage()\], \[alleleResidues()\].

## Examples

``` r
# \donttest{
# Requires the IMGT/HLA protein set (downloaded and cached by immReferent).
v <- positionVariability(
  c("DRB1*01:01", "DRB1*03:01", "DRB1*04:01", "DRB1*07:01",
    "DRB1*11:01", "DRB1*13:01", "DRB1*15:01"),
  positions = c(9, 11, 13, 26, 28, 30, 57, 71, 74, 86)
)
v[order(-v$entropy), ]
#>    locus position n n_residues   entropy entropy_norm  wu_kabat consensus
#> 2   DRB1       11 7          5 2.1280853    0.9165164 11.666667         S
#> 3   DRB1       13 7          5 2.1280853    0.9165164 11.666667         S
#> 8   DRB1       71 7          4 1.8423710    0.9211855  9.333333         R
#> 4   DRB1       26 7          3 1.1488349    0.7248341  4.200000         F
#> 6   DRB1       30 7          3 1.1488349    0.7248341  4.200000         Y
#> 9   DRB1       74 7          3 1.1488349    0.7248341  4.200000         A
#> 1   DRB1        9 7          2 0.9852281    0.9852281  3.500000         E
#> 10  DRB1       86 7          2 0.9852281    0.9852281  3.500000         G
#> 5   DRB1       28 7          2 0.8631206    0.8631206  2.800000         D
#> 7   DRB1       57 7          2 0.5916728    0.5916728  2.333333         D
#>    consensus_freq
#> 2       0.4285714
#> 3       0.4285714
#> 8       0.4285714
#> 4       0.7142857
#> 6       0.7142857
#> 9       0.7142857
#> 1       0.5714286
#> 10      0.5714286
#> 5       0.7142857
#> 7       0.8571429
# }
```
