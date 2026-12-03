# Check allele names against IPD-IMGT/HLA nomenclature

Reports, for each name, whether IMGT still recognises it. Labs keep
legacy typings for decades and IMGT renames and withdraws names
continually, so a name in an archive is not necessarily a name that
exists now – and when it does not, the replacement is usually recorded.

## Usage

``` r
validateAllele(x, verbose = TRUE)
```

## Arguments

- x:

  Character vector of allele names, or an \`hla_genotype\` whose
  resolved calls will be checked.

- verbose:

  Logical. Message a summary of what was found.

## Value

A \`data.frame\` with one row per input name, in input order:
\`allele\`, \`locus\`, \`status\`, \`replaced_by\`, \`reason\`,
\`n_alleles\`. \`attr(, "imgt_version")\` names the release checked
against.

## Details

\`status\` is one of:

- \`current\`:

  The exact name is in the current allele list.

- \`deleted\`:

  The name was withdrawn. \`replaced_by\` and \`reason\` carry IMGT's
  own account of what happened. A withdrawn name with no replacement was
  reserved and never assigned to a sequence.

- \`low_resolution\`:

  Well formed, not itself an allele name, but a field-aligned prefix of
  at least one current allele – \`"A\*01:01"\`, which is how most
  laboratories report. \`n_alleles\` counts how many current alleles it
  covers.

- \`group\`:

  A P-group or G-group designation, which is a valid thing to report but
  is not an allele.

- \`code\`:

  An NMDP multiple-allele code such as \`"A\*01:AB"\`. Whether it is
  current cannot be decided from nomenclature files.

- \`unknown\`:

  Well formed, but no current or withdrawn name starts with it. Either a
  typo or a locus IMGT does not carry.

- \`malformed\`:

  Not a locus-qualified HLA allele name at all.

A name reported \`current\` is current as of the nomenclature tables in
use, whose release is on the \`imgt_version\` attribute of the result.
Run \[updateWmdaData()\] to check against a newer release.

## See also

\[hlaResolution()\], \[toPGroup()\], \[updateWmdaData()\]

## Examples

``` r
validateAllele(c("A*01:01:01:01", "A*01:01", "A*01:34N", "A*01:AB", "junk"))
#> Checked 5 names against IPD-IMGT/HLA 3.66.0: code=1, current=1, deleted=1, low_resolution=1, malformed=1
#>   1 withdrawn name; see the 'replaced_by' column
#>          allele locus         status replaced_by
#> 1 A*01:01:01:01     A        current        <NA>
#> 2       A*01:01     A low_resolution        <NA>
#> 3      A*01:34N     A        deleted   01:01:38L
#> 4       A*01:AB     A           code        <NA>
#> 5          junk  <NA>      malformed        <NA>
#>                                reason n_alleles
#> 1                                <NA>         1
#> 2                                <NA>       306
#> 3 Shown to be expressed at low levels        NA
#> 4                                <NA>        NA
#> 5                                <NA>        NA
```
