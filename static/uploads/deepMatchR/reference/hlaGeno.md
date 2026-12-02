# Create an hla_genotype object

Creates a new \`hla_genotype\` object from a data frame of HLA calls.
The object is a list containing the genotype data and a record of the
loci present.

## Usage

``` r
hlaGeno(df)
```

## Arguments

- df:

  A data frame where rows are individuals and columns represent HLA
  alleles (e.g., A_1, A_2, B_1, B_2, ...). Columns that are not allele
  slots are kept as per-sample metadata rather than read as loci.

## Value

An object of class \`hla_genotype\`.

## Details

Loci are read with \[.isLocusColumn()\], not by cutting each column name
at its first underscore. The older inference turned a \`sample_id\`
column into a locus called \`sample\` and an \`age\` column into one
called \`age\`, and the downstream functions then treated those values
as alleles.

\`df\` is stored verbatim, and a normalized long form of the calls is
derived from it. Use the accessors – \[hlaLoci()\], \[hlaAlleles()\],
\[hlaMeta()\], \[hlaCalls()\] – rather than reaching into the object.

## See also

\[loadHLA()\] and \[combineHLA()\] for reading typing data from files,
GL Strings or serologic archives.

## Examples

``` r
# Create a genotype from a data frame
recipient <- data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02", B_2 = "B*08:01"
)
geno <- hlaGeno(recipient)
print(geno)
#> HLA Genotype Data
#> -----------------
#> Loci present: A, B 
#> Number of samples: 1 
#> 
#>       A_1     A_2     B_1     B_2
#> 1 A*01:01 A*02:01 B*07:02 B*08:01

# Read it back through the accessors
hlaLoci(geno)
#> [1] "A" "B"
hlaAlleles(geno)
#>         A_1       A_2       B_1       B_2      
#> sample1 "A*01:01" "A*02:01" "B*07:02" "B*08:01"

# Covariates ride along as metadata; they are not loci
with_age <- hlaGeno(data.frame(A_1 = "A*01:01", age = 50))
hlaLoci(with_age)
#> [1] "A"
hlaMeta(with_age)
#>   age
#> 1  50
```
