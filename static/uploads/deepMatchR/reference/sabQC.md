# Quality control for a single-antigen bead run

Per-bead flags and a run-level summary for a SAB result: beads with too
few events to trust, beads at the top of the assay's range, and – when
an EDTA-treated or diluted repeat of the same serum is supplied – beads
whose signal rises on treatment, which is the signature of prozone.

## Usage

``` r
sabQC(
  sab,
  treated = NULL,
  cutoff = 2000,
  min_count = 30L,
  saturation = 20000,
  prozone_ratio = 2,
  verbose = TRUE
)
```

## Arguments

- sab:

  A SAB result data.frame, or a path to one.

- treated:

  Optionally, the same serum run after EDTA treatment or dilution, in
  the same format. Enables the prozone flag.

- cutoff:

  MFI at or above which a bead counts as positive.

- min_count:

  Minimum \`CountValue\` for a bead to be considered reliable.

- saturation:

  MFI at or above which a bead is treated as at the top of the assay's
  range.

- prozone_ratio:

  How many times higher the treated MFI must be before a bead is flagged
  as prozone.

- verbose:

  Emit the run-level summary as a message.

## Value

A data.frame with one row per bead: \`bead\`, \`specificity\`, \`mfi\`,
\`raw\`, \`count\`, \`positive\`, \`low_count\`, \`saturated\`,
\`mfi_treated\` and \`prozone\`. The run-level summary is on the
\`summary\` attribute.

## Details

\## What prozone needs

Prozone – complement interference suppressing the signal of a high-titre
antibody – cannot be detected from a single run, because the suppressed
bead simply looks negative. It is identified by comparing the untreated
run with an EDTA-treated or diluted repeat of the same serum: a bead
whose MFI \*rises\* on treatment was suppressed. Pass that second run as
\`treated\` and the \`prozone\` flag becomes available; without it the
flag is \`NA\` and the function says so, rather than guessing from one
run.

\## Low bead counts

\`CountValue\` is the number of beads of that region the instrument
actually read. Below roughly 30 the MFI is an average over too few
events to be stable, so those beads are flagged – an MFI from 8 beads
should not be compared to a cutoff as though it were from 80. The column
is optional in a SAB export; when it is absent the flag is \`NA\`.

## See also

\[plotAntibodies()\] to look at the same data, \[deconvoluteEplets()\]
for the specificity question.

## Examples

``` r
data(deepMatchR_example)
qc <- sabQC(deepMatchR_example[["ClassI_example"]], verbose = FALSE)
head(qc)
#>   bead       specificity    mfi      raw count positive low_count saturated
#> 1    1       -,-,-,-,-,-     NA    48.04    77    FALSE     FALSE     FALSE
#> 2    2       -,-,-,-,-,-     NA 14068.42    78    FALSE     FALSE     FALSE
#> 3    3 A*01:01,-,-,-,-,-   0.00    37.41    73    FALSE     FALSE     FALSE
#> 4    4 A*02:01,-,-,-,-,- 153.63   215.17    60    FALSE     FALSE     FALSE
#> 5    5 A*02:03,-,-,-,-,- 127.24   180.22    85    FALSE     FALSE     FALSE
#> 6    6 A*02:06,-,-,-,-,- 154.39   222.93    66    FALSE     FALSE     FALSE
#>   mfi_treated prozone
#> 1          NA      NA
#> 2          NA      NA
#> 3          NA      NA
#> 4          NA      NA
#> 5          NA      NA
#> 6          NA      NA
attr(qc, "summary")
#>   n_beads n_positive n_low_count n_saturated n_prozone median_mfi  max_mfi
#> 1      99         38           0           4        NA     153.63 25277.71
```
