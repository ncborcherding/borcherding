# Mismatched residues by peptide-binding pocket

For each recipient-donor pair, counts how many pocket-forming positions
carry a residue the other side does not. This is the mismatch load of
\[calculateMismatchLoad()\] restricted to the part of the molecule that
holds peptide, which is where a substitution changes what the molecule
can present rather than only how it looks to an antibody.

## Usage

``` r
pocketMismatch(x, ...)

# S3 method for class 'hla_pairs'
pocketMismatch(
  x,
  loci = NULL,
  direction = c("HvG", "GvH", "symmetric"),
  at_resolution = NULL,
  return = c("per_pocket", "summary"),
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_genotype'
pocketMismatch(
  x,
  donor,
  loci = NULL,
  direction = c("HvG", "GvH", "symmetric"),
  at_resolution = NULL,
  return = c("per_pocket", "summary"),
  verbose = TRUE,
  ...
)
```

## Arguments

- x:

  An \`hla_pairs\` object, or an \`hla_genotype\` of recipients with
  \`donor\` supplied.

- ...:

  Passed to methods.

- loci:

  Character vector of loci, or \`NULL\` for every locus in the object
  that has a pocket table.

- direction:

  One of \`"HvG"\`, \`"GvH"\` or \`"symmetric"\`.

- at_resolution:

  Integer 1-4. Truncate alleles before comparing.

- return:

  \`"per_pocket"\` (default) for one row per pair, locus and pocket, or
  \`"summary"\` for one row per pair.

- verbose:

  Logical. Message a summary.

- donor:

  For the \`hla_genotype\` method, the donor object.

## Value

A \`data.frame\`. For \`return = "per_pocket"\`: \`pair_id\`,
\`recipient_id\`, \`donor_id\`, \`locus\`, \`class\`, \`chain\`,
\`pocket\`, \`n_positions\`, \`n_compared\`, \`n_uncomparable\`,
\`n_mismatched\` and \`fraction\`. For \`return = "summary"\`, one row
per pair with the totals and a \`pockets_affected\` count. \`attr(,
"direction")\` and \`attr(, "uncovered_loci")\` are set.

## Details

A position counts as mismatched when the set of residues one side
carries there is not a subset of the other side's. A heterozygote
carrying both residues the other side has is not mismatched at that
position, and a homozygote facing a heterozygote can be mismatched in
one direction and not the other – which is why \`direction\` matters
here as much as it does for eplets.

- \`HvG\`:

  Positions where the donor carries a residue the recipient does not.
  What the recipient's immune system can see as foreign.

- \`GvH\`:

  The reverse, for graft-versus-host.

- \`symmetric\`:

  Positions where the two residue sets differ at all.

A position is only counted when both sides have a residue there.
Positions where either side's typing did not resolve, or where IMGT has
no sequence for the allele, are counted in \`n_uncomparable\` instead of
being scored as matches, because an unknown residue is not a matching
one. \`n_compared\` is the denominator the counts are out of.

Pockets share walls, so a single substitution at class I position 9 is
counted once in pocket B and once in pocket C. That is intended: the
substitution really does reshape both.

Loci with no shipped pocket table are skipped and named in the
\`uncovered_loci\` attribute. See \[hlaPockets()\] for which loci have
one and where the tables come from.

## See also

\[hlaPockets()\], \[calculateMismatchLoad()\], \[matchGrade()\],
\[hlaDivergence()\]

## Examples

``` r
rec <- hlaGeno(data.frame(
  sample_id = "R1",
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02", B_2 = "B*08:01",
  stringsAsFactors = FALSE
))
don <- hlaGeno(data.frame(
  sample_id = "D1",
  A_1 = "A*01:01", A_2 = "A*03:01",
  B_1 = "B*07:02", B_2 = "B*44:02",
  stringsAsFactors = FALSE
))
# \donttest{
# Needs the IMGT/HLA protein set through immReferent.
pocketMismatch(rec, don, verbose = FALSE)
#>    pair_id recipient_id donor_id locus class chain pocket n_positions
#> 1    pair1           R1       D1     A     I  <NA>      A           9
#> 2    pair1           R1       D1     A     I  <NA>      B          10
#> 3    pair1           R1       D1     A     I  <NA>      C           5
#> 4    pair1           R1       D1     A     I  <NA>      D           6
#> 5    pair1           R1       D1     A     I  <NA>      E           5
#> 6    pair1           R1       D1     A     I  <NA>      F          10
#> 7    pair1           R1       D1     B     I  <NA>      A           9
#> 8    pair1           R1       D1     B     I  <NA>      B          10
#> 9    pair1           R1       D1     B     I  <NA>      C           5
#> 10   pair1           R1       D1     B     I  <NA>      D           6
#> 11   pair1           R1       D1     B     I  <NA>      E           5
#> 12   pair1           R1       D1     B     I  <NA>      F          10
#>    n_compared n_uncomparable n_mismatched  fraction
#> 1           9              0            0 0.0000000
#> 2          10              0            1 0.1000000
#> 3           5              0            1 0.2000000
#> 4           6              0            0 0.0000000
#> 5           5              0            1 0.2000000
#> 6          10              0            0 0.0000000
#> 7           9              0            3 0.3333333
#> 8          10              0            4 0.4000000
#> 9           5              0            2 0.4000000
#> 10          6              0            0 0.0000000
#> 11          5              0            1 0.2000000
#> 12         10              0            5 0.5000000
# }
```
