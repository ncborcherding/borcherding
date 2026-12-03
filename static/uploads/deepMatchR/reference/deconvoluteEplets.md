# Which eplets explain a reactivity pattern

Reverse inference on a single-antigen bead result: for every eplet
carried by panel alleles, how well its presence separates the positive
beads from the negative ones. This is the HLAMatchmaker question asked
backwards – not "which eplets does this allele carry" but "which eplets
would account for what this serum actually did".

## Usage

``` r
deconvoluteEplets(
  sab,
  cutoff = 2000,
  evidence_level = c("A1", "A2"),
  min_alleles = 3L,
  top = 20L,
  correction = "BH",
  verbose = TRUE
)
```

## Arguments

- sab:

  A SAB result data.frame, or a path to one.

- cutoff:

  MFI at or above which a bead counts as positive.

- evidence_level:

  Registry evidence levels to keep, or \`NULL\` for all of them. The
  default \`c("A1", "A2")\` keeps the antibody-verified eplets.

- min_alleles:

  Drop eplets carried by fewer than this many panel alleles; with one or
  two alleles the table cannot distinguish the eplet from the allele.

- top:

  Return at most this many eplets, or \`NULL\` for all of them.

- correction:

  Multiple-testing adjustment, any \[stats::p.adjust()\] method, or
  \`"none"\`.

- verbose:

  Emit a summary message.

## Value

A data.frame of \`eplet\`, \`exposition\`, \`n_alleles\`,
\`n_pos_with\`, \`n_pos_total\`, \`n_neg_with\`, \`n_neg_total\`,
\`sensitivity\`, \`specificity\`, \`odds_ratio\`, \`p_value\` and
\`p_adj\`, ordered by p-value.

## Details

Each eplet gets a two-by-two table of beads: positive or negative,
carrying the eplet or not. \`sensitivity\` is the share of positive
beads the eplet covers and \`specificity\` the share of negative beads
it correctly leaves out, and the p-value is the one-sided Fisher exact
test on that table, computed from the hypergeometric distribution.

An eplet that explains a serum completely sits at sensitivity 1 and
specificity 1. In practice the top of the table is a set of eplets that
co-occur on the same alleles and cannot be separated by this panel –
which is information, not a failure: it says what the assay can and
cannot resolve. Nothing here establishes which eplet the antibody
actually binds.

Beads with no MFI are dropped. The registry is restricted to alleles
that are on the panel, so an eplet present only on alleles the panel
does not carry does not appear.

## See also

\[epletAUC()\] for the cut-off sweep over the same data,
\[quantifyEpletMismatch()\] for the forward direction.

## Examples

``` r
data(deepMatchR_example)
res <- deconvoluteEplets(deepMatchR_example[["ClassI_example"]],
                         cutoff = 2000, top = 5, verbose = FALSE)
res
#>   eplet   exposition n_alleles n_pos_with n_pos_total n_neg_with n_neg_total
#> 1  82LR         High        24         23          38          1          59
#> 2   80I         High        17         16          38          1          59
#> 3   41T         High        12         12          38          0          59
#> 4 69TNT Intermediate        34         24          38         10          59
#> 5 80TLR         High         7          7          38          0          59
#>   sensitivity specificity   odds_ratio      p_value        p_adj
#> 1   0.6052632   0.9830508 8.893333e+01 2.659726e-11 1.090488e-09
#> 2   0.4210526   0.9830508 4.218182e+01 3.548649e-07 7.274731e-06
#> 3   0.3157895   1.0000000 1.226365e+17 3.798061e-06 4.253712e-05
#> 4   0.6315789   0.8305085 8.400000e+00 4.149963e-06 4.253712e-05
#> 5   0.1842105   1.0000000 5.999957e+16 9.824085e-04 8.055750e-03
```
