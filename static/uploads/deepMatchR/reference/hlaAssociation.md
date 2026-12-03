# Association testing of HLA features against an outcome

Scans HLA features against an outcome one at a time and returns a tidy
table: allele-level association, residue-level fine mapping, or a
multi-degree-of-freedom omnibus test per position. Continuous, binary
and time-to-event outcomes are all supported, with covariates.

## Usage

``` r
hlaAssociation(x, ...)

# S3 method for class 'hla_genotype'
hlaAssociation(
  x,
  outcome,
  level = c("allele", "residue", "position"),
  loci = NULL,
  positions = NULL,
  domain = c("abd", "all"),
  covariates = NULL,
  at_resolution = NULL,
  test = c("wald", "lrt"),
  min_count = 5L,
  correction = "BH",
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_pairs'
hlaAssociation(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` or \`hla_pairs\` object.

- ...:

  Passed between methods.

- outcome:

  A vector with one value per sample in the object's order, a vector
  named by sample id, the name of a column of \`hlaMeta(x)\`, or a
  \`survival::Surv\` object. Numeric outcomes are fit by linear
  regression, logical / two-level / 0-1 outcomes by logistic regression.

- level:

  \`"allele"\` (default), \`"residue"\` or \`"position"\`.

- loci:

  Loci to scan, or \`NULL\` for all of them.

- positions:

  Positions to scan, for the residue and position levels.

- domain:

  \`"abd"\` (default) or \`"all"\`, for the residue and position levels.

- covariates:

  A data.frame of covariates aligned to the samples, or a character
  vector naming columns of \`hlaMeta(x)\`. \`NULL\` for none.

- at_resolution:

  Truncate allele names to this many fields first.

- test:

  \`"wald"\` (default) for the coefficient's own z or t statistic, or
  \`"lrt"\` for a likelihood ratio test against the covariate-only
  model. \`level = "position"\` is always a likelihood ratio test.

- min_count:

  Minimum number of samples on each side of a feature.

- correction:

  Multiple-testing adjustment, any method \[stats::p.adjust()\] accepts,
  or \`"none"\`.

- verbose:

  Emit progress and skip counts.

## Value

A data.frame ordered by p-value. For \`level = "allele"\`: \`locus\`,
\`allele\`, \`n\`, \`n_carriers\`, \`estimate\`, \`std_error\`,
\`statistic\`, \`p_value\`, \`p_adj\`. For \`level = "residue"\`:
\`locus\`, \`position\`, \`residue\` and the same statistics. For
\`level = "position"\`: \`locus\`, \`position\`, \`n\`, \`n_residues\`,
\`statistic\`, \`df\`, \`p_value\`, \`p_adj\`. The model family used is
on the \`family\` attribute, and the number of features skipped by the
count floor on \`n_skipped\`.

## Details

\## The three levels

\* \`level = "allele"\` tests copies of each allele. This is the scan to
run first, and it needs no sequence data. \* \`level = "residue"\` tests
copies of each amino acid at each position, from \[hlaDosage()\]. This
is fine mapping: when several alleles share the residue that drives an
association, the residue term is the one that replicates. \* \`level =
"position"\` tests each position as a whole, by likelihood ratio against
a model with no residue terms. Residue dosages at one position are
collinear – they sum to the typed copy number – so one residue is held
out as the reference and the test carries \`df\` equal to the number of
remaining residues. Use it when the question is "does this position
matter?" rather than "which residue at it?".

\## The count floor

A feature only a handful of samples carry gives a large estimate with a
standard error to match, and scanning thousands of those is how a scan
manufactures a hit. \`min_count\` requires at least that many samples on
both sides of a feature – carriers and non-carriers – and skipped
features are reported in the message rather than silently dropped. The
default of 5 is a floor, not a recommendation.

\## What \`n\` means

Incomplete typing means different features are fit on different subsets:
a sample whose locus did not resolve is \`NA\` for that locus's features
and drops out of those models only. \`n\` is the number of samples that
went into each row, and comparing rows with very different \`n\` is
comparing different analyses.

\## Time-to-event outcomes

Pass a \`survival::Surv\` object as \`outcome\` and the models become
Cox proportional hazards fits, with \`estimate\` on the log-hazard
scale. \`survival\` is a suggested package, so this path requires it to
be installed.

## See also

\[hlaDosage()\] for the residue matrix this scans, \[alleleFrequency()\]
for the counts behind the allele level.

## Examples

``` r
set.seed(1)
geno <- simulateCohort(n = 80, loci = c("A", "B"), verbose = FALSE)
outcome <- rbinom(80, 1, 0.4)

# Allele level needs no sequence data.
head(hlaAssociation(geno, outcome, min_count = 3, verbose = FALSE))
#>   locus  allele  n n_carriers   estimate std_error statistic    p_value
#> 1     B B*07:41 80          5  1.9042375 1.1432367  1.665655 0.09578225
#> 2     A A*01:47 80          5  1.7522032 1.0854995  1.614191 0.10648607
#> 3     B B*18:97 80         23 -0.8655632 0.5442512 -1.590374 0.11175045
#> 4     A A*24:29 80         10  0.9315582 0.6912709  1.347602 0.17778636
#> 5     A A*34:28 80          7 -1.4880771 1.1057730 -1.345735 0.17838810
#> 6     B B*46:85 80          7 -1.4880771 1.1057730 -1.345735 0.17838810
#>       p_adj
#> 1 0.5839376
#> 2 0.5839376
#> 3 0.5839376
#> 4 0.5839376
#> 5 0.5839376
#> 6 0.5839376

# \donttest{
# Residue level does: it requires the IMGT/HLA protein set.
head(hlaAssociation(geno, outcome, level = "residue", positions = c(9, 45),
                    min_count = 3, verbose = FALSE))
#>   locus position residue  n n_carriers   estimate std_error statistic
#> 1     B       45       T 80         74 -0.8364205 0.3887797 -2.151399
#> 2     B       45       K 80          8  1.6691571 0.8525645  1.957808
#> 3     A        9       S 80         20  0.8785085 0.4729872  1.857362
#> 4     B       45       E 80         25  0.6032490 0.4380264  1.377198
#> 5     A        9       F 80         53 -0.4069009 0.3621836 -1.123466
#> 6     B        9       H 80         34 -0.4661601 0.4177680 -1.115835
#>      p_value     p_adj
#> 1 0.03144468 0.2108656
#> 2 0.05025260 0.2108656
#> 3 0.06325969 0.2108656
#> 4 0.16845110 0.3778469
#> 5 0.26123965 0.3778469
#> 6 0.26449283 0.3778469
# }
```
