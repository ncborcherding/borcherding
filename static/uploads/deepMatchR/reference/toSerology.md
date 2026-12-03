# Convert HLA Alleles to Serological Equivalents

Converts HLA alleles in IMGT/HLA nomenclature (e.g., "A\*01:01") to
their serological equivalents (e.g., "A1") using WMDA standard
nomenclature.

## Usage

``` r
toSerology(
  x,
  locus = NULL,
  resolve_splits = TRUE,
  return = c("serology", "genotype", "data.frame"),
  na_action = c("NA", "warn", "error"),
  level = c("as_assigned", "broad")
)
```

## Arguments

- x:

  Character vector of HLA alleles OR an `hla_genotype` object.

- locus:

  Optional character. Override locus detection for ambiguous cases.

- resolve_splits:

  Deprecated and ignored. It never had an effect: the WMDA assignment is
  already the split antigen wherever WMDA determines one. See Details.
  Passing it warns once.

- return:

  Character. Output format:

  - `"serology"` (default): Returns character vector of serology strings

  - `"genotype"`: Returns hla_genotype with `*_ser_*` columns added

  - `"data.frame"`: Returns data.frame with allele, locus, serology
    columns

- na_action:

  Character. How to handle alleles without serology mapping:

  - `"NA"` (default): Return NA for unknown alleles

  - `"warn"`: Return NA and issue a warning

  - `"error"`: Stop with an error

- level:

  Character. Which level of the serological hierarchy to report:

  - `"as_assigned"` (default): WMDA's own assignment, which is the split
    antigen wherever WMDA determines one

  - `"broad"`: roll a split up to its broad antigen (e.g. DR15 -\> DR2,
    B51 -\> B5), leaving antigens that are not splits of anything
    untouched

## Value

Depends on `return` parameter. See above.

## Details

This function uses the WMDA (World Marrow Donor Association)
nomenclature files to map HLA alleles to their serological equivalents.
The mapping considers:

- Unambiguous assignments (highest priority)

- Possible assignments

- Assumed assignments

- Expert assignments

**Splits and broads.** `rel_dna_ser.txt` already assigns the split
antigen wherever WMDA determines one: `DRB1*15:01` maps to DR15, not to
DR2. So there is nothing for a broad-to-split step to do, which is why
`resolve_splits` is deprecated – in the shipped tables it was provably a
no-op, because the lookup it searched is unique by allele and already
held the split.

About 10% of alleles do come back with a broad-level antigen – A9, A10,
A19, A28, B5, B12, B14, B15, B16, B17, B21, B22, B40, B70, Cw3, DQ1,
DQ3, DR2, DR3 and DR6 all appear. That is WMDA declining to commit to a
split for that allele, not a gap this package can fill: inferring one
from the allele family number would be a guess dressed as a lookup. Such
an antigen is reported as WMDA states it.

`level = "broad"` goes the other way, which the data does support: every
split has exactly one broad, so DR15 rolls up to DR2 and B51 to B5. That
is the level historical PRA records and older archives are written at.

P-group notation (e.g., "A\*01:01P") is automatically resolved to the
reference allele.

## Examples

``` r
# Single allele conversion
toSerology("A*01:01")
#> [1] "A1"

# Vector of alleles
toSerology(c("A*01:01", "B*07:02", "DRB1*03:01"))
#> [1] "A1"   "B7"   "DR17"

# Get detailed data.frame
toSerology(c("A*01:01", "B*07:02"), return = "data.frame")
#>    allele locus allele_2f serology serology_full
#> 1 A*01:01     A     01:01        1            A1
#> 2 B*07:02     B     07:02        7            B7

# With hla_genotype object
geno <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02", B_2 = "B*08:01",
  stringsAsFactors = FALSE
))
toSerology(geno, return = "serology")
#> A*01:01 A*02:01 B*07:02 B*08:01 
#>    "A1"    "A2"    "B7"    "B8" 
toSerology(geno, return = "genotype")
#> HLA Genotype Data
#> -----------------
#> Loci present: A, B 
#> Number of samples: 1 
#> 
#>       A_1     A_2     B_1     B_2 A_ser_1 A_ser_2 B_ser_1 B_ser_2
#> 1 A*01:01 A*02:01 B*07:02 B*08:01      A1      A2      B7      B8
```
