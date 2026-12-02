# Print a list of loaded calls tables

Print a list of loaded calls tables

## Usage

``` r
# S3 method for class 'hla_calls_list'
print(x, ...)
```

## Arguments

- x:

  An \`hla_calls_list\` as returned by \[loadHLA()\].

- ...:

  Unused.

## Value

Invisibly returns \`x\`.

## Examples

``` r
calls <- loadHLA(data.frame(A_1 = "A*01:01", A_2 = "A*02:01"),
                 verbose = FALSE)
print(calls)
#> HLA calls, as loaded
#> --------------------
#> Inputs: 1 
#> 
#>   input                format=wide      samples=1     calls=2      loci=A
#> 
#> Pass to combineHLA() to build an hla_genotype object.
```
