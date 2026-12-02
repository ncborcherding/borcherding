# Assemble loaded HLA calls into one genotype object

Combines the calls tables returned by \[loadHLA()\] into a single
\`hla_genotype\` object holding every sample.

## Usage

``` r
combineHLA(
  x,
  ...,
  on_conflict = c("prefix", "error", "first"),
  loci = NULL,
  metadata = NULL,
  imgt_version = NULL,
  verbose = TRUE
)
```

## Arguments

- x:

  An \`hla_calls_list\` from \[loadHLA()\], a single calls table, or a
  list of calls tables.

- ...:

  Further calls tables or lists of them, appended to \`x\`.

- on_conflict:

  One of \`"prefix"\`, \`"error"\` or \`"first"\`. See Details.

- loci:

  Optional character vector restricting and ordering the locus panel.

- metadata:

  Optional per-sample covariate data frame. Matched to samples by a
  sample identifier column when it has one, otherwise by row order.

- imgt_version:

  Optional IMGT/HLA release string recorded on the object.

- verbose:

  Logical. Message merges and conflict resolutions.

## Value

An \`hla_genotype\` object.

## Details

Inputs are merged, not concatenated blindly. When two inputs share a
sample identifier the loci are compared:

\* If the shared sample's locus / copy keys are disjoint - the usual
case when one file carries class I and another class II - the rows are
merged into one sample, which is what the identifier was asserting. \*
If they overlap, the same sample has been typed twice and
\`on_conflict\` decides: \`"prefix"\` (the default) keeps both by
prefixing each identifier with its input name, \`"error"\` stops, and
\`"first"\` keeps the earlier input and drops the conflicting rows.

This matters because the alternative - silently merging - fuses two
people who happen to be numbered \`1\` in two different files into one
impossible genotype, and nothing downstream can detect it.

## See also

\[loadHLA()\], \[hlaCalls()\], \[hlaSamples()\]

## Examples

``` r
classI <- data.frame(
  sample_id = c("P1", "P2"),
  A_1 = c("A*01:01", "A*02:01"), A_2 = c("A*03:01", "A*02:01")
)
classII <- data.frame(
  sample_id = c("P1", "P2"),
  DRB1_1 = c("DRB1*03:01", "DRB1*15:01"),
  DRB1_2 = c("DRB1*04:01", "DRB1*07:01")
)

geno <- combineHLA(loadHLA(list(I = classI, II = classII), verbose = FALSE),
                   verbose = FALSE)
hlaSamples(geno)
#> [1] "P1" "P2"
hlaLoci(geno)
#> [1] "A"    "DRB1"
```
