# Change the field resolution of allele names

Truncates allele names to \`fields\` colon-separated fields. This is the
exported form of the truncation every verb does internally for its
\`at_resolution\` argument, for the times you want the names themselves
– writing a two-field export out of four-field typing, or collapsing a
cohort before tabulating frequencies.

Truncation drops the expression suffix along with the fields it belonged
to, because the suffix qualifies the full name: \`"A\*01:01:01:02N"\`
cut to two fields is \`"A\*01:01"\`, not \`"A\*01:01N"\`. A name already
at or below \`fields\` is returned untouched, suffix included.

This only ever removes information. It cannot tell you that
\`"A\*01:01"\` and \`"A\*01:01:01:01"\` are the same typing at different
depths – see \[validateAllele()\] for what a name is, and \[toPGroup()\]
for the equivalence classes that are defined rather than assumed.

## Usage

``` r
hlaResolution(x, fields, ...)

# S3 method for class 'character'
hlaResolution(x, fields, ...)

# S3 method for class 'hla_genotype'
hlaResolution(x, fields, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object or a character vector of allele names.

- fields:

  Integer, 1 to 4. The number of fields to keep.

- ...:

  Passed to methods.

## Value

For a character vector, a character vector of the same length. For an
\`hla_genotype\`, the object with its calls truncated: \`resolution\` is
recomputed, \`allele_raw\` follows so the wide view agrees with the
calls, and calls that never resolved to an allele – serology, NMDP
codes, ambiguity lists – are left as they were.

## See also

\[typingResolution()\] reports the resolution a name already has;
\[validateAllele()\], \[toPGroup()\], \[toGGroup()\]

## Examples

``` r
hlaResolution(c("A*01:01:01:01", "B*07:02:01", "C*07:01"), fields = 2)
#> [1] "A*01:01" "B*07:02" "C*07:01"

# The suffix goes with the fields that carried it.
hlaResolution("A*01:01:01:02N", fields = 2)
#> [1] "A*01:01"

# Already shorter: returned as it came, suffix kept.
hlaResolution("A*01:01N", fields = 3)
#> [1] "A*01:01N"

geno <- hlaGeno(data.frame(A_1 = "A*01:01:01:01", A_2 = "A*02:01:01:01"))
hlaAlleles(hlaResolution(geno, fields = 1))
#>         A_1    A_2   
#> sample1 "A*01" "A*02"
```
