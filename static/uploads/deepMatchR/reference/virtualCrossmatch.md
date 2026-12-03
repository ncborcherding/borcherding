# Virtual crossmatch of a recipient's antibody profile against a donor

Takes a recipient's single-antigen bead result and a donor's HLA typing
and reports, allele by allele, whether the recipient carries antibody
against it – the donor-specific antibody assessment that decides whether
an offer can be accepted.

## Usage

``` r
virtualCrossmatch(
  sab,
  donor,
  cutoff = 2000,
  level = c("allele", "donor"),
  loci = NULL,
  verbose = TRUE,
  ...
)
```

## Arguments

- sab:

  The recipient's SAB result: a data.frame with \`BeadID\`,
  \`SpecAbbr\`, \`Specificity\` and \`NormalValue\` columns, or a path
  to a csv or Excel file holding one.

- donor:

  Donor typing: an \`hla_genotype\` object (each sample treated as a
  candidate donor) or a character vector of allele names.

- cutoff:

  MFI at or above which a bead counts as positive.

- level:

  \`"allele"\` (default) for one row per donor allele, or \`"donor"\`
  for one row per donor with the overall prediction.

- loci:

  Restrict to these loci, or \`NULL\` for all of the donor's.

- verbose:

  Emit a summary message.

- ...:

  Unused.

## Value

With \`level = "allele"\`, a data.frame of \`sample_id\`, \`locus\`,
\`donor_allele\`, \`status\`, \`mfi\`, \`n_beads\` and \`beads\`. With
\`level = "donor"\`, a data.frame of \`sample_id\`, \`n_alleles\`,
\`n_unacceptable\`, \`n_not_on_panel\`, \`max_mfi\` and \`prediction\`,
where \`prediction\` is \`"positive"\`, \`"negative"\` or
\`"indeterminate"\`. The cutoff used is on the \`cutoff\` attribute.

## Details

\## The three statuses, and why there are three

\* \`"unacceptable"\` – a bead carrying this allele is at or above
\`cutoff\`. \* \`"acceptable"\` – the allele is on the panel and every
bead carrying it is below \`cutoff\`. \* \`"not on panel"\` – no bead
carries this allele, so nothing was measured.

The third status is the point of the function. A panel carries on the
order of a hundred alleles and a donor can be typed for one that is not
among them; reporting that as acceptable turns an untested allele into a
negative result. A donor with no unacceptable alleles but some untested
ones is predicted \`"indeterminate"\`, not \`"negative"\`.

\## Matching donor alleles to beads

Bead specificities are named at two fields, so donor alleles are
truncated to two fields before matching. A donor typed at one field
(\`"A\*02"\`) cannot be matched to a two-field bead and comes back as
not on panel.

\## Class II beads carry two chains

A DP or DQ bead presents an alpha and a beta chain together, so a
positive bead does not identify which chain the antibody binds. Both
chains on a positive bead are therefore reported as unacceptable. That
is the correct conservative reading for an offer decision, but it means
a DPA1 call can be flagged on the strength of a DPB1-directed antibody.

## See also

\[calculateCPRA()\] for the population-level counterpart,
\[deconvoluteEplets()\] to work out which eplets the reactivity pattern
implies.

## Examples

``` r
data(deepMatchR_example)
sab <- deepMatchR_example[["ClassI_example"]]

donor <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*24:02",
  B_1 = "B*08:01", B_2 = "B*57:01"
))
virtualCrossmatch(sab, donor, verbose = FALSE)
#>   sample_id locus donor_allele       status     mfi n_beads beads
#> 1   sample1     A      A*01:01   acceptable    0.00       1     3
#> 2   sample1     A      A*24:02 unacceptable 6420.88       1    11
#> 3   sample1     B      B*08:01   acceptable    0.00       1    35
#> 4   sample1     B      B*57:01 unacceptable 9422.34       1    72
virtualCrossmatch(sab, donor, level = "donor", verbose = FALSE)
#>   sample_id n_alleles n_unacceptable n_not_on_panel max_mfi prediction
#> 1   sample1         4              2              0 9422.34   positive

# A bare allele vector works too.
virtualCrossmatch(sab, c("A*01:01", "B*08:01"), verbose = FALSE)
#>   sample_id locus donor_allele     status mfi n_beads beads
#> 1      <NA>     A      A*01:01 acceptable   0       1     3
#> 2      <NA>     B      B*08:01 acceptable   0       1    35
```
