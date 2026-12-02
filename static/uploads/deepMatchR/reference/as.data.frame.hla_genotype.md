# Coerce a genotype object to a data frame

Coerce a genotype object to a data frame

## Usage

``` r
# S3 method for class 'hla_genotype'
as.data.frame(
  x,
  row.names = NULL,
  optional = FALSE,
  format = c("wide", "long"),
  ...
)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- row.names:

  Unused; present for signature compatibility.

- optional:

  Unused; present for signature compatibility.

- format:

  \`"wide"\` for one row per sample with \`\<locus\>\_\<copy\>\`
  columns, or \`"long"\` for the normalized calls table.

- ...:

  Unused.

## Value

A \`data.frame\`.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*02:01"))
as.data.frame(geno)
#>   sample_id     A_1     A_2
#> 1   sample1 A*01:01 A*02:01
as.data.frame(geno, format = "long")
#>   sample_id locus copy  allele allele_raw call_type resolution locus_src
#> 1   sample1     A    1 A*01:01    A*01:01    allele          2       A_1
#> 2   sample1     A    2 A*02:01    A*02:01    allele          2       A_2
```
