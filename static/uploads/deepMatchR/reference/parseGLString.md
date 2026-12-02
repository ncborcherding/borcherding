# Parse a GL String into normalized HLA calls

Converts one or more GL Strings into the long-form calls table used
throughout the package.

## Usage

``` r
parseGLString(gl, sample_id = NULL)
```

## Arguments

- gl:

  Character vector of GL Strings, one per sample. Names, if present, are
  used as sample identifiers.

- sample_id:

  Optional character vector of sample identifiers, overriding any names
  on \`gl\`. Defaults to \`sample1..n\`.

## Value

A \`data.table\` of calls with the package's standard columns, carrying
\`n_genotypes\` and \`phase\` attributes.

## Details

Genotype-level ambiguity (\`\|\`) cannot be represented in a table with
one row per locus copy. The first alternative is used and the number of
alternatives is returned as the \`n_genotypes\` attribute, so a caller
can detect that information was set aside. Phase (\`~\`) is likewise not
a column; phase group membership is returned as the \`phase\` attribute,
indexed to the rows of the result.

## See also

\[asGLString()\]

## Examples

``` r
gl <- "HLA-A*01:01+HLA-A*02:01^HLA-B*07:02+HLA-B*08:01"
parseGLString(gl)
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

# an ambiguous copy becomes a candidate list
parseGLString("HLA-A*01:01/HLA-A*01:02+HLA-A*02:01")
#>    sample_id  locus  copy  allele      allele_raw      call_type resolution
#>       <char> <char> <int>  <char>          <char>         <char>      <int>
#> 1:   sample1      A     1    <NA> A*01:01/A*01:02 ambiguity_list          2
#> 2:   sample1      A     2 A*02:01         A*02:01         allele          2
#>         candidates locus_src
#>             <list>    <char>
#> 1: A*01:01,A*01:02  glstring
#> 2:         A*02:01  glstring
```
