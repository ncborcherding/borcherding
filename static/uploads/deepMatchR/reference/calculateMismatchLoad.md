# Calculate Mismatch Load Between Donor and Recipient Genotypes

Computes amino-acid mismatch burden between donor and recipient across
HLA loci by calling \`quantifyMismatch()\` on each recipient–donor
allele pair per locus. Can return (1) a single total, (2) a per-locus
summary table, or (3) a pairwise recipient-vs-donor allele matrix for
one locus.

## Usage

``` r
calculateMismatchLoad(recipient, ...)

# Default S3 method
calculateMismatchLoad(recipient, ...)

# S3 method for class 'hla_pairs'
calculateMismatchLoad(recipient, ...)

# S3 method for class 'hla_genotype'
calculateMismatchLoad(
  recipient,
  donor,
  loci = NULL,
  filter_charge = NULL,
  filter_polarity = NULL,
  na_action = c("exclude", "error", "count"),
  direction = c("symmetric", "HvG", "GvH"),
  scoring = c("legacy", "all_pairs", "min_recipient"),
  return = c("total", "per_locus", "pairwise"),
  pairwise_locus = NULL,
  parallel = TRUE,
  n_cores = 2,
  ...
)
```

## Arguments

- recipient:

  An \`hla_genotype\` object for the recipient, or an \`hla_pairs\`
  object to score a whole cohort through \[matchLoad()\].

- ...:

  Passed to the method, or to \[matchLoad()\] for an \`hla_pairs\`
  object.

- donor:

  An \`hla_genotype\` object for the donor. Not used when \`recipient\`
  is an \`hla_pairs\` object.

- loci:

  Character vector of loci to include (e.g., c("A","B","C")), or NULL to
  use all shared loci.

- filter_charge:

  NULL/TRUE/FALSE. Passed to \[quantifyMismatch()\].

- filter_polarity:

  NULL/TRUE/FALSE. Passed to \[quantifyMismatch()\].

- na_action:

  One of "exclude" (default), "error", "count". Passed through.

- direction:

  Which side's alleles are treated as foreign: \`"symmetric"\` (default)
  applies no restriction, \`"HvG"\` keeps the donor alleles the
  recipient does not carry, \`"GvH"\` the mirror image.

- scoring:

  How the foreign alleles are scored against the other side:
  \`"legacy"\` (default), \`"all_pairs"\` or \`"min_recipient"\`. See
  Details.

- return:

  What to return: "total" (default), "per_locus", or "pairwise".

- pairwise_locus:

  When \`return = "pairwise"\`, the locus to visualize (e.g., "A", "B",
  "C"). Ignored otherwise.

- parallel:

  Logical, whether to use parallel processing

- n_cores:

  Number of cores for parallel processing

## Value

\- If \`return = "total"\`: single integer total mismatch load. - If
\`return = "per_locus"\`: data.frame with columns \`locus\`,
\`mismatch_load\`. - If \`return = "pairwise"\`: numeric matrix of
pairwise counts (rows = recipient alleles, columns = donor alleles) for
\`pairwise_locus\`.

## Details

\*\*The defaults reproduce every earlier result.\*\* \`direction =
"symmetric"\` with \`scoring = "legacy"\` is exactly what this function
computed before either argument existed, so nothing already published
moves.

\`direction\` chooses the source set; \`scoring\` chooses how each
source allele is scored against the target side. The two are
independent.

- \`"legacy"\`:

  Every source-by-target allele pair at the locus, summed, with pairs of
  identical alleles dropped. Note what this means at a heterozygous
  locus: each donor allele is compared against \*both\* recipient
  alleles and both comparisons are added, so two of the four comparisons
  are between alleles that were never going to meet.

- \`"all_pairs"\`:

  The same, without dropping identical pairs. The count is the same,
  because \[quantifyMismatch()\] counts only positions where the two
  residues differ and a sequence compared with itself has none. The one
  visible difference is \`na_action = "error"\`: the self-comparison is
  still inspected, so an unknown residue in a shared allele raises an
  error that \`"legacy"\` never reaches. Choose it when you want every
  allele the two sides carry to be checked.

- \`"min_recipient"\`:

  Each source allele scored against the \*most similar\* target allele
  only, and those minima summed. With \`direction = "HvG"\` this is the
  published definition of amino-acid mismatch load: donor alleles absent
  from the recipient, each measured against the closest thing the
  recipient already has.

\`"legacy"\` is the default and the name says why: it exists so the
default can change in a later release without silently changing anyone's
numbers. \`scoring\` has no effect when \`return = "pairwise"\`, which
is per-pair by definition; \`direction\` there restricts which alleles
appear, and the values are unchanged because an amino-acid difference
between two sequences is symmetric.

## Examples

``` r
# Toy genotypes
recipient <- data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02", B_2 = "B*08:01"
)
donor <- data.frame(
  A_1 = "A*01:01", A_2 = "A*03:01",
  B_1 = "B*44:02", B_2 = "B*51:01"
)
rgeno <- hlaGeno(recipient)
dgeno <- hlaGeno(donor)

# 1) Total load (all loci, all mismatches)
calculateMismatchLoad(rgeno, dgeno)
#> [1] 199

# 2) Per-locus summary
calculateMismatchLoad(rgeno, 
                      dgeno, 
                      return = "per_locus")
#>   locus mismatch_load
#> 1     A            71
#> 2     B           128

# 3) Pairwise matrix for B locus
mB <- calculateMismatchLoad(rgeno, 
                            dgeno, 
                            return = "pairwise", 
                            pairwise_locus = "B")
mB
#>          donor
#> recipient B*44:02 B*51:01
#>   B*07:02      37      33
#>   B*08:01      31      27

# 4) Apply biophysical filters
# charge-changing only
calculateMismatchLoad(rgeno, 
                      dgeno, 
                      filter_charge = TRUE)               
#> [1] 75

# polarity-changing only
calculateMismatchLoad(rgeno, 
                      dgeno, 
                      filter_polarity = TRUE)             
#> [1] 66

# Both polarity and charge-changing
calculateMismatchLoad(rgeno, 
                      dgeno, 
                      filter_charge = TRUE, 
                      filter_polarity = TRUE) 
#> [1] 26

# 5) Host-versus-graft only: the donor alleles the recipient does not carry,
#    each scored against the closest allele the recipient already has
calculateMismatchLoad(rgeno,
                      dgeno,
                      direction = "HvG",
                      scoring = "min_recipient")
#> [1] 73

# 6) The same, graft-versus-host
calculateMismatchLoad(rgeno,
                      dgeno,
                      direction = "GvH",
                      scoring = "min_recipient")
#> [1] 83
```
