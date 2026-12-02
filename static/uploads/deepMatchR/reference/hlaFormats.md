# List the input formats loadHLA() can read

List the input formats loadHLA() can read

## Usage

``` r
hlaFormats()
```

## Value

A \`data.frame\` with one row per registered format and columns
\`format\` and \`description\`.

## See also

\[loadHLA()\], \[registerHLAFormat()\]

## Examples

``` r
hlaFormats()
#>     format                                                description
#> 1 glstring           GL String, the ASHI/IHIWS genotype list standard
#> 2     long            One row per call, with locus and allele columns
#> 3 serology    Legacy serologic archive with A1/A2/B1/B2 style columns
#> 4     wide One row per sample, <locus>_<copy> columns of allele names
```
