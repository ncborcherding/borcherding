# Score Every Pair With Any Mismatch Metric

Runs a mismatch metric across an \`hla_pairs\` cohort and returns one
tidy table. The metrics themselves are the existing single-pair
functions; this wraps them, applies direction in one place, and keeps
one pair's failure from killing the run.

## Usage

``` r
matchLoad(
  x,
  metric = c("eplet", "aa", "pirche"),
  direction = NULL,
  loci = NULL,
  at_resolution = NULL,
  return = c("per_locus", "total"),
  verbose = TRUE,
  ...
)
```

## Arguments

- x:

  An \`hla_pairs\` object from \[pairHLA()\].

- metric:

  Which load to compute:

  - \`"eplet"\` (default): \[calculateEpletLoad()\]. Offline – it reads
    the bundled eplet registry and needs no sequences.

  - \`"aa"\`: \[calculateMismatchLoad()\]. Retrieves allele sequences,
    so it needs network access on first use.

  - \`"pirche"\`: \[calculatePeptideBindingLoad()\]. Needs sequences and
    a prediction backend, and reports a total only.

- direction:

  \`"HvG"\`, \`"GvH"\`, \`"both"\` or \`"symmetric"\`. \`NULL\`
  (default) uses the direction stored on \`x\`.

- loci:

  Restrict to these loci. \`NULL\` uses every locus the two sides share.

- at_resolution:

  Field depth at which two alleles count as the same when deciding what
  is foreign: \`2\` makes \`A\*01:01:01:01\` and \`A\*01:01\` a match.
  \`NULL\` compares the strings as typed.

- return:

  \`"per_locus"\` (default) or \`"total"\`.

- verbose:

  Logical; report progress for a large cohort.

- ...:

  Passed to the underlying metric function, e.g. \`evidence_level\` for
  eplets or \`filter_charge\` for amino-acid mismatch.

## Value

A \`data.frame\` with \`pair_id\`, \`recipient_id\`, \`donor_id\`,
\`direction\`, \`metric\`, \`value\`, and \`locus\` when \`return =
"per_locus"\`.

## Details

\*\*Direction.\*\* \`"HvG"\` scores the donor alleles the recipient does
not carry, which is the rejection-relevant direction and the solid-organ
default. \`"GvH"\` is the mirror image and the one that matters in stem
cell transplant. \`"both"\` returns both as separate rows.

\`"symmetric"\` means different things to different metrics,
deliberately:

- for \`"aa"\` it applies no restriction, which is exactly what
  \[calculateMismatchLoad()\] computes on its own – the direction-free
  all-cross-pairs sum. This is the one setting that reproduces that
  function's own number;

- for \`"eplet"\` and \`"pirche"\` it is the sum of both directions,
  which for eplets is the size of the symmetric difference of the two
  eplet sets.

\*\*A perfectly matched pair scores 0, not an error.\*\* When direction
leaves no foreign allele at all, the underlying functions have nothing
to compare and refuse; that case is intercepted and reported as 0,
because a 12/12 match is an ordinary result and not a malformed input.

\*\*One bad pair does not stop the cohort.\*\* A pair the metric cannot
score – no shared loci, a missing sequence – yields \`NA\` with a
warning naming it, so a run over hundreds of pairs returns what it could
compute.

\*\*A locus one side was never typed at is \`NA\`, not 0.\*\* The
single-pair functions report 0 there, because they find no alleles to
differ; per locus that is indistinguishable from a perfect match, so it
is reported as unknown instead. This is the one place a \`per_locus\`
result deliberately departs from calling the underlying function
directly. Totals are unaffected.

## See also

\[pairHLA()\] to build the object.

## Examples

``` r
rec <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*02:01",
                          B_1 = "B*07:02", B_2 = "B*08:01"))
don <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*03:01",
                          B_1 = "B*07:02", B_2 = "B*44:02"))
p <- pairHLA(rec, don, verbose = FALSE)

# host-versus-graft eplet load per locus
matchLoad(p, verbose = FALSE)
#>   pair_id recipient_id  donor_id direction metric locus value
#> 1   pair1      sample1 D.sample1       HvG  eplet     A     1
#> 2   pair1      sample1 D.sample1       HvG  eplet     B     4

# both directions, one row each
matchLoad(p, direction = "both", return = "total", verbose = FALSE)
#>   pair_id recipient_id  donor_id direction metric value
#> 1   pair1      sample1 D.sample1       HvG  eplet     5
#> 2   pair1      sample1 D.sample1       GvH  eplet     7
```
