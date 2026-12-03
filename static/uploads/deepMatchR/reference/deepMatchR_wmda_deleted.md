# Withdrawn IPD-IMGT/HLA Allele Names

Allele names IPD-IMGT/HLA has withdrawn, with the replacement name where
one was issued and the committee's stated reason. Backs the \`deleted\`
verdict of
[`validateAllele`](https://www.borch.dev/uploads/deepMatchR/reference/validateAllele.md).

## Usage

``` r
data(deepMatchR_wmda_deleted)
```

## Format

A data.table with the following columns:

- locus:

  \`character\`. HLA locus without the asterisk.

- allele:

  \`character\`. The withdrawn name, without the locus prefix.

- assigned:

  \`character\`. Date the name was assigned, \`YYYYMMDD\`.

- deleted:

  \`character\`. Date the name was withdrawn, \`YYYYMMDD\`.

- replaced_by:

  \`character\`. The name that supersedes it, or \`NA\`.

- reason:

  \`character\`. IMGT's description of the change, e.g. \`"Sequence
  renamed"\`, \`"Never assigned"\`.

## Source

\`hla_nom.txt\` from the IPD-IMGT/HLA GitHub repository
(<https://github.com/ANHIG/IMGTHLA/tree/Latest/wmda>), built by
\`data-raw/build-nomenclature.R\`.

## Details

A withdrawn name with no replacement was reserved and released without
ever naming a sequence – \`reason\` is then \`"Never assigned"\` or
\`"Assigned in error"\`. That is a different state from a renamed
allele, and the two are distinguished rather than both reported as
unknown.

Old typings are long-lived: a name withdrawn in 2001 can still be the
only record of a donor typed that year, so the replacement is often the
only way to bring an archive forward.

## See also

[`validateAllele`](https://www.borch.dev/uploads/deepMatchR/reference/validateAllele.md),
[`deepMatchR_wmda_alleles`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_wmda_alleles.md)

## Examples

``` r
data(deepMatchR_wmda_deleted)
dim(deepMatchR_wmda_deleted)
#> [1] 198   6
head(deepMatchR_wmda_deleted, 3)
#> Key: <locus, allele>
#>     locus allele assigned  deleted  replaced_by
#>    <char> <char>   <char>   <char>       <char>
#> 1:      A  0105N 19990216 20010717 01:04:01:01N
#> 2:      A 01:34N 20090131 20110325    01:01:38L
#> 3:      A 020116 20070731 20070928       02:134
#>                                 reason
#>                                 <char>
#> 1:                  Sequence identical
#> 2: Shown to be expressed at low levels
#> 3:                    Sequence renamed
```
