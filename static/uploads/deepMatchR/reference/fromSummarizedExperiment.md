# Rebuild a genotype object from a SummarizedExperiment

The inverse of \[asSummarizedExperiment()\], for a container that
carries the \`locus\` and \`copy\` columns in its \`rowData\`. Anything
else cannot be read as HLA calls and is refused rather than guessed at.

## Usage

``` r
fromSummarizedExperiment(se)
```

## Arguments

- se:

  A \`SummarizedExperiment\`.

## Value

An \`hla_genotype\` object.

## Details

The \`allele_raw\` assay is preferred when present, because it is the
input as it arrived and everything else in the schema is derived from
it. With only the \`allele\` assay the serologic, absent and untyped
distinctions that \`allele_raw\` carries are gone, and those calls come
back as \`untyped\`.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*02:01"))
back <- fromSummarizedExperiment(asSummarizedExperiment(geno))
hlaAlleles(back)
#>         A_1       A_2      
#> sample1 "A*01:01" "A*02:01"
```
