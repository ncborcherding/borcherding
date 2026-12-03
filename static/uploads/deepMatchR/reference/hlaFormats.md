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
#> 2      hml       HML, the NMDP XML container (needs the xml2 package)
#> 3     long            One row per call, with locus and allele columns
#> 4 serology    Legacy serologic archive with A1/A2/B1/B2 style columns
#> 5     wide One row per sample, <locus>_<copy> columns of allele names
```
