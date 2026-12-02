# Loci present in a genotype object

Replaces direct use of \`\$locus_present\`. Unlike the inference that
field was built with, non-allele columns such as \`sample_id\` or
\`age\` never produce a spurious locus.

## Usage

``` r
hlaLoci(x, ...)

# S3 method for class 'hla_genotype'
hlaLoci(x, ...)

# S3 method for class 'hla_pairs'
hlaLoci(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

## Value

Character vector of loci.

## Examples

``` r
geno <- hlaGeno(data.frame(sample_id = "s1", A_1 = "A*01:01", age = 50))
hlaLoci(geno)
#> [1] "A"
```
