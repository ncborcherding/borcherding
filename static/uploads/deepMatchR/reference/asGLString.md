# Render HLA calls as GL Strings

The inverse of \[parseGLString()\]: produces one GL String per sample,
with loci joined by \`^\`, copies within a locus by \`+\`, and ambiguous
calls by \`/\`.

## Usage

``` r
asGLString(x, sample = NULL, prefix = TRUE)
```

## Arguments

- x:

  An \`hla_genotype\` object, or a calls \`data.table\`.

- sample:

  Optional sample id(s) to restrict to.

- prefix:

  If \`TRUE\` (default) each allele is written with the \`HLA-\` prefix,
  as GL Strings conventionally are.

## Value

A named character vector of GL Strings, one per sample;
\`NA_character\_\` for a sample with no writable call.

## Details

A GL String names alleles, so only calls that have an allele
representation are written. Untyped and absent slots are omitted
silently, since neither has any representation in the grammar. Serologic
calls are omitted with a warning: writing \`HLA-A1\` would be
syntactically valid and would re-parse as a locus named \`A1\`, so the
string would round trip into nonsense. Convert serologic calls to
alleles first if they are needed.

A sample with nothing left to write yields \`NA_character\_\` rather
than an empty string, so a caller can tell an unwritable genotype from
one that happens to be empty.

## See also

\[parseGLString()\]

## Examples

``` r
geno <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02", B_2 = "B*08:01"
))
asGLString(geno)
#>                                           sample1 
#> "HLA-A*01:01+HLA-A*02:01^HLA-B*07:02+HLA-B*08:01" 

# round trip
parseGLString(asGLString(geno))
#>    sample_id  locus  copy  allele allele_raw call_type resolution candidates
#>       <char> <char> <int>  <char>     <char>    <char>      <int>     <list>
#> 1:   sample1      A     1 A*01:01    A*01:01    allele          2    A*01:01
#> 2:   sample1      A     2 A*02:01    A*02:01    allele          2    A*02:01
#> 3:   sample1      B     1 B*07:02    B*07:02    allele          2    B*07:02
#> 4:   sample1      B     2 B*08:01    B*08:01    allele          2    B*08:01
#>    locus_src
#>       <char>
#> 1:  glstring
#> 2:  glstring
#> 3:  glstring
#> 4:  glstring
```
