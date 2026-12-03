# Current IPD-IMGT/HLA Allele Names

Every allele name IPD-IMGT/HLA currently recognises, with the date it
was assigned. Backs the \`current\` and \`low_resolution\` verdicts of
[`validateAllele`](https://www.borch.dev/uploads/deepMatchR/reference/validateAllele.md).

## Usage

``` r
data(deepMatchR_wmda_alleles)
```

## Format

A data.table with the following columns:

- locus:

  \`character\`. HLA locus without the asterisk.

- allele:

  \`character\`. Allele name without the locus prefix, at full
  resolution, e.g. \`"01:01:01:01"\`.

- assigned:

  \`character\`. Date the name was assigned, \`YYYYMMDD\`.

## Source

\`hla_nom.txt\` from the IPD-IMGT/HLA GitHub repository
(<https://github.com/ANHIG/IMGTHLA/tree/Latest/wmda>), built by
\`data-raw/build-nomenclature.R\`.

## Details

Serological specificities also appear in \`hla_nom.txt\` and are
excluded here: they are antigen names, not allele names, and
[`toSerology`](https://www.borch.dev/uploads/deepMatchR/reference/toSerology.md)
is the route to those.

\`attr(, "imgt_version")\` records the release. A name absent from this
table is not necessarily invalid – it may postdate the snapshot – which
is why
[`validateAllele`](https://www.borch.dev/uploads/deepMatchR/reference/validateAllele.md)
reports the release it checked against and
[`updateWmdaData`](https://www.borch.dev/uploads/deepMatchR/reference/updateWmdaData.md)
can refresh it.

## See also

[`validateAllele`](https://www.borch.dev/uploads/deepMatchR/reference/validateAllele.md),
[`deepMatchR_wmda_deleted`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_wmda_deleted.md)

## Examples

``` r
data(deepMatchR_wmda_alleles)
dim(deepMatchR_wmda_alleles)
#> [1] 47424     3
head(deepMatchR_wmda_alleles, 3)
#> Key: <locus, allele>
#>     locus       allele assigned
#>    <char>       <char>   <char>
#> 1:      A  01:01:01:01 19890801
#> 2:      A 01:01:01:02N 20050429
#> 3:      A  01:01:01:03 20160330
```
