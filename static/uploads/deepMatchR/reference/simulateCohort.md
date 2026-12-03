# Simulate a cohort of in silico HLA genotypes

Draws \`n\` individuals by sampling two alleles per locus from a
frequency table, independently per copy, which is Hardy-Weinberg
sampling: homozygotes appear at the expected rate rather than being
inserted by hand.

The simulator exists so that the rest of the package can be exercised,
taught and tested without a network connection and without patient data.
Allele frequencies are the one input it cannot invent responsibly, so
there are two modes, and which one you are in matters:

## Usage

``` r
simulateCohort(
  n = 10,
  loci = c("A", "B", "C", "DRB1", "DQB1"),
  frequencies = NULL,
  n_alleles = 20,
  shape = 1,
  missing_rate = 0,
  ambiguity_rate = 0,
  return = c("genotype", "data.frame", "pairs"),
  seed = NULL,
  verbose = TRUE
)
```

## Arguments

- n:

  Number of individuals.

- loci:

  Character vector of loci to simulate.

- frequencies:

  Optional allele frequencies. Either a data frame with columns
  \`locus\`, \`allele\` and (optionally) \`freq\`, or a named list of
  named numeric vectors, one per locus. Frequencies are normalized per
  locus and need not sum to 1. When \`NULL\`, the default draw described
  above is used.

- n_alleles:

  Size of the per-locus allele pool for the default draw. Ignored when
  \`frequencies\` is supplied. Small pools make a cohort with a lot of
  sharing; large pools make one with almost none.

- shape:

  Zipf exponent for the default draw. \`0\` is uniform.

- missing_rate:

  Proportion of allele slots to blank out, becoming \`untyped\` calls.
  Useful for testing how a verb handles incomplete typing.

- ambiguity_rate:

  Proportion of allele slots to turn into a two-candidate ambiguity
  string, becoming \`ambiguity_list\` calls. Applied to slots that
  survived \`missing_rate\`.

- return:

  \`"genotype"\` (default) for an \`hla_genotype\`, \`"data.frame"\` for
  the wide table, or \`"pairs"\` for an \`hla_pairs\` object built by
  pairing the individuals off as unrelated recipient-donor pairs.

- seed:

  Optional integer. Set for a reproducible cohort; the caller's random
  number state is restored afterwards, so this does not disturb a
  surrounding simulation.

- verbose:

  Logical; report what was drawn.

## Value

An \`hla_genotype\`, a wide \`data.frame\`, or an \`hla_pairs\` object.
For the genotype, \`provenance\$frequencies\` holds the table actually
drawn from, so a cohort can be reproduced or extended.

## Default frequencies are structural, not epidemiological

With \`frequencies = NULL\` the simulator samples a pool of
\`n_alleles\` real alleles per locus and weights them by a Zipf
distribution. The result is \*structurally\* realistic: a skewed
frequency spectrum, alleles shared between individuals, homozygotes at
the Hardy-Weinberg rate, and – when DRB3/4/5 are requested – copy
numbers that follow the DR haplotype groups. It is \*\*not\*\*
population-realistic. Which alleles come out common is an artifact of
the draw, so no allele identity in the output carries any
epidemiological meaning. Do not read allele frequencies, risk or
match-probability conclusions off a default cohort.

For a population-realistic cohort, pass real frequencies in
\`frequencies\`, for example from a published reference set for the
population you care about. The simulator then draws from exactly what
you gave it.

## DRB3, DRB4 and DRB5

These are not drawn independently. A DRB1 haplotype carries at most one
secondary DRB gene, fixed by its allele group (DR51 -\> DRB5, DR52 -\>
DRB3, DR53 -\> DRB4, and DRB1\*01/\*08/\*10 carry none), so a person has
0, 1 or 2 copies of each. Copies that do not exist are written as the
\`DRBX\*NNNN\` absence sentinel, which \[hlaCalls()\] records as
\`call_type = "absent"\` – a different statement from "not typed".
Simulating any of DRB3/4/5 therefore requires DRB1 in \`loci\`.

## See also

\[loadHLA()\] to read real typing data, \[pairHLA()\] to assemble pairs,
\[matchLoad()\] to score a cohort.

## Examples

``` r
# A small cohort, reproducible
cohort <- simulateCohort(n = 6, seed = 1, verbose = FALSE)
hlaLoci(cohort)
#> [1] "A"    "B"    "C"    "DRB1" "DQB1"
hlaSamples(cohort)
#> [1] "sim01" "sim02" "sim03" "sim04" "sim05" "sim06"

# Eplet load works on it with no network access, which is the point
pairs <- simulateCohort(n = 4, loci = c("A", "B"), seed = 2,
                        return = "pairs", verbose = FALSE)
matchLoad(pairs, metric = "eplet", verbose = FALSE)
#>   pair_id recipient_id donor_id direction metric locus value
#> 1  pair01        sim01    sim02       HvG  eplet     A     5
#> 2  pair01        sim01    sim02       HvG  eplet     B     2
#> 3  pair02        sim03    sim04       HvG  eplet     A     5
#> 4  pair02        sim03    sim04       HvG  eplet     B     0

# Incomplete typing and ambiguity, for testing how a verb copes
messy <- simulateCohort(n = 5, missing_rate = 0.1, ambiguity_rate = 0.1,
                        seed = 3, verbose = FALSE)
table(hlaCalls(messy)$call_type)
#> 
#>         allele ambiguity_list        untyped 
#>             38              6              6 

# DRB3/4/5 copy number follows the DR haplotype groups: 0, 1 and 2 copies
# all occur, and a person can carry two different secondary DRB genes
dr <- simulateCohort(n = 6, loci = c("DRB1", "DRB3", "DRB4", "DRB5"),
                     seed = 1, verbose = FALSE)
copyNumber(dr)
#>       DRB1 DRB3 DRB4 DRB5
#> sim01    2    0    0    2
#> sim02    2    0    0    0
#> sim03    2    2    0    0
#> sim04    2    1    0    1
#> sim05    2    1    0    1
#> sim06    2    1    1    0

# Your own frequencies: the simulator draws from exactly these
freq <- data.frame(
  locus  = c("A", "A", "B", "B"),
  allele = c("A*01:01", "A*02:01", "B*07:02", "B*08:01"),
  freq   = c(0.7, 0.3, 0.5, 0.5)
)
hlaAlleles(simulateCohort(n = 4, loci = c("A", "B"),
                          frequencies = freq, seed = 5, verbose = FALSE))
#>       A_1       A_2       B_1       B_2      
#> sim01 "A*01:01" "A*01:01" "B*07:02" "B*08:01"
#> sim02 "A*01:01" "A*02:01" "B*08:01" "B*07:02"
#> sim03 "A*02:01" "A*01:01" "B*08:01" "B*08:01"
#> sim04 "A*01:01" "A*02:01" "B*08:01" "B*08:01"
```
