# Normalized HLA calls

Returns the long-form table of HLA calls: one row per sample, locus and
copy. See the \`call_type\` column to distinguish resolved alleles from
serologic calls, ambiguity lists, NMDP codes, absent genes and untyped
slots.

## Usage

``` r
hlaCalls(x, ...)

# S3 method for class 'hla_genotype'
hlaCalls(x, ...)

# S3 method for class 'hla_pairs'
hlaCalls(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

## Value

A \`data.table\` with columns \`sample_id\`, \`locus\`, \`copy\`,
\`allele\`, \`allele_raw\`, \`call_type\`, \`resolution\`,
\`candidates\` and \`locus_src\`.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*02:01"))
hlaCalls(geno)
#>    sample_id  locus  copy  allele allele_raw call_type resolution candidates
#>       <char> <char> <int>  <char>     <char>    <char>      <int>     <list>
#> 1:   sample1      A     1 A*01:01    A*01:01    allele          2    A*01:01
#> 2:   sample1      A     2 A*02:01    A*02:01    allele          2    A*02:01
#>    locus_src
#>       <char>
#> 1:       A_1
#> 2:       A_2
```
