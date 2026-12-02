# Assemble Recipient-Donor Pairs

Builds an \`hla_pairs\` object: one pooled \[hlaGeno()\]-style genotype
holding every recipient and donor as a sample, plus an edge list saying
which faces which. \[matchLoad()\] then runs any mismatch metric across
the whole cohort.

## Usage

``` r
pairHLA(
  x,
  pairs = NULL,
  recipient = NULL,
  donor = NULL,
  pair_meta = NULL,
  direction = c("HvG", "GvH", "both", "symmetric"),
  verbose = TRUE
)
```

## Arguments

- x:

  An \`hla_genotype\` object. Either the pooled object holding both
  sides, or the recipient object when \`pairs\` is itself a genotype.

- pairs:

  One of:

  - an \`hla_genotype\` of donors, paired against \`x\` by position;

  - a data frame of edges with recipient and donor id columns
    (\`recipient_id\`/\`donor_id\`, or \`recipient\`/\`donor\`),
    optionally with \`pair_id\`, \`relationship\`, \`candidate_rank\`
    and \`graft\`;

  - \`NULL\`, with \`recipient\` and \`donor\` given instead.

- recipient, donor:

  Character vectors of sample ids in \`x\`, same length, or one of them
  length 1 to be reused against the other.

- pair_meta:

  Optional data frame of per-pair covariates, one row per edge.

- direction:

  Default direction for \[matchLoad()\]: \`"HvG"\`, \`"GvH"\`,
  \`"both"\` or \`"symmetric"\`. Stored on the object, overridable per
  call.

- verbose:

  Logical; report what was assembled.

## Value

An object of class \`hla_pairs\`, a list with \`genotypes\` (the pooled
\`hla_genotype\`), \`pairs\` (the edge table), \`pair_meta\` and
\`direction\`.

## Details

When two genotype objects are given, sample identifiers that appear in
both are prefixed \`R.\` and \`D.\` so the pooled object can tell them
apart. Ids that are already unique are left alone, so a cohort that
numbers recipients and donors separately keeps the names it arrived
with.

Pairing two objects by position reuses a side of length 1, which is the
one case where recycling is unambiguous: one donor against many
candidate recipients, or one recipient against many offered donors. Any
other length mismatch is an error rather than a recycle.

## See also

\[matchLoad()\] to score the pairs, \[combineHLA()\] which does the
pooling.

## Examples

``` r
rec <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*02:01",
                          B_1 = "B*07:02", B_2 = "B*08:01"))
don <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*03:01",
                          B_1 = "B*07:02", B_2 = "B*44:02"))
p <- pairHLA(rec, don, verbose = FALSE)
p
#> HLA Pairs
#>   Pairs:    1
#>   Samples:  2
#>   Loci:     A, B
#>   Direction: HvG
#>   First pair(s):
#>     pair1: sample1 <- D.sample1
#> Pass to matchLoad()
```
