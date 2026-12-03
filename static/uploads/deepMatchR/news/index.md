# Changelog

## deepMatchR 0.99.0

First release submitted to Bioconductor. The notes below describe the
object and I/O layer added on top of the original metric functions, and
the behaviour changes that came with it.

### New: the genotype object and its accessors

- `hla_genotype` objects now carry a normalized long table of calls, one
  row per (sample, locus, copy), alongside the wide `$data` view they
  always had. The long form can express three things the wide form
  cannot: a homozygote against an unreported second allele, DRB3/4/5
  copy number (not on the panel / typed with no result / typed and
  genuinely absent), and per-row typing resolution, so serologic DQ next
  to NGS A/B/C is a normal object rather than a special case.
- A single private constructor builds every `hla_genotype`, so the class
  can gain fields without a path that quietly drops them.
- New accessors:
  [`hlaCalls()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaCalls.md),
  [`hlaMeta()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaMeta.md),
  [`hlaLoci()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaLoci.md),
  [`hlaSamples()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaSamples.md),
  [`hlaAlleles()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaAlleles.md),
  [`imgtVersion()`](https://www.borch.dev/uploads/deepMatchR/reference/imgtVersion.md),
  [`typingResolution()`](https://www.borch.dev/uploads/deepMatchR/reference/typingResolution.md),
  [`isHomozygous()`](https://www.borch.dev/uploads/deepMatchR/reference/isHomozygous.md),
  [`copyNumber()`](https://www.borch.dev/uploads/deepMatchR/reference/copyNumber.md),
  [`isAmbiguous()`](https://www.borch.dev/uploads/deepMatchR/reference/isAmbiguous.md),
  and `[` / `print` / `dim` / `dimnames` methods. Each reads the calls
  table when it is present and parses the wide view when it is not, so
  they work on objects built by earlier versions. Documentation and
  examples use accessors throughout; `$`-access still works but is no
  longer part of the documented interface.

### New: loading and combining

- [`loadHLA()`](https://www.borch.dev/uploads/deepMatchR/reference/loadHLA.md)
  and
  [`combineHLA()`](https://www.borch.dev/uploads/deepMatchR/reference/combineHLA.md)
  give the package a canonical load step and a canonical combine step.
  [`loadHLA()`](https://www.borch.dev/uploads/deepMatchR/reference/loadHLA.md)
  reads a directory, file paths, a data frame or a named list, and
  `format = NULL` scores the candidate formats and either names a unique
  winner or errors listing the ranked candidates – it never guesses
  silently.
- Formats in this release: `"wide"`, `"long"`, `"glstring"` and
  `"serology"`.
  [`registerHLAFormat()`](https://www.borch.dev/uploads/deepMatchR/reference/registerHLAFormat.md)
  lets a site add its own LIS export without waiting for a package
  release;
  [`hlaFormats()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaFormats.md)
  and
  [`detectHLAFormat()`](https://www.borch.dev/uploads/deepMatchR/reference/detectHLAFormat.md)
  expose the registry.
- [`parseGLString()`](https://www.borch.dev/uploads/deepMatchR/reference/parseGLString.md)
  and
  [`asGLString()`](https://www.borch.dev/uploads/deepMatchR/reference/asGLString.md)
  implement the ASHI/IHIWS GL String standard in base R. A documented
  limit: a row-per-copy table cannot losslessly hold genotype-list
  disjunction (`|`) or phase (`~`), so the verbatim string is kept on
  the object and
  [`isAmbiguous()`](https://www.borch.dev/uploads/deepMatchR/reference/isAmbiguous.md)
  reports the ambiguity.
- [`fromSerology()`](https://www.borch.dev/uploads/deepMatchR/reference/fromSerology.md)
  reverses the serology mapping, turning legacy antigen archives into
  allele candidate sets. Two reference-data limits are reported rather
  than silently returning nothing: WMDA carries no serologic assignments
  for DPB1, and a broad-only assignment cannot be narrowed to its
  splits.

### New: simulated cohorts

- [`simulateCohort()`](https://www.borch.dev/uploads/deepMatchR/reference/simulateCohort.md)
  generates in silico individuals from an allele frequency table,
  closing a feature the DESCRIPTION has promised since the first version
  without anything implementing it. Two alleles are drawn per locus
  independently, which is Hardy-Weinberg sampling, so homozygotes appear
  at the expected rate rather than being inserted by hand.
- The default allele universe is drawn from `deepMatchR_eplets`, which
  means a simulated cohort is scorable by
  [`calculateEpletLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateEpletLoad.md)
  and
  [`matchLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/matchLoad.md)
  with no network access – the network-free, PHI-free fixture the rest
  of the package needed.
- Default frequencies are **structurally** realistic, not population
  realistic: the frequency spectrum is skewed, alleles are shared
  between individuals and homozygotes appear at the right rate, but
  which alleles come out common is an artifact of the draw and carries
  no epidemiological meaning. Pass real frequencies in `frequencies` for
  a population-realistic cohort.
  [`?simulateCohort`](https://www.borch.dev/uploads/deepMatchR/reference/simulateCohort.md)
  says this at length, because it is the one thing about the function
  that could be misread into a wrong conclusion.
- DRB3, DRB4 and DRB5 are not drawn independently. Their copy number
  follows the DR haplotype groups – DR51 with DRB1*15 and* 16, DR52 with
  DRB1*03,* 11, *12,* 13 and *14, DR53 with DRB1*04, *07 and* 09, and
  nothing for DRB1*01,* 08 and \*10 – so a cohort exercises all three
  copy-number states (0, 1, 2) and the difference between “absent” and
  “not typed”.
- `missing_rate` and `ambiguity_rate` degrade a proportion of the slots
  into `untyped` and `ambiguity_list` calls, for testing how a verb
  copes with incomplete or ambiguous typing. Genes known to be absent
  are never degraded; an absence is a result, not an empty slot.
- `seed` makes a cohort reproducible and restores the caller’s random
  number state afterwards, so a seeded fixture inside a larger
  simulation does not shift that simulation’s stream.

### New: pairs, cohorts and Bioconductor containers

- [`pairHLA()`](https://www.borch.dev/uploads/deepMatchR/reference/pairHLA.md)
  builds an `hla_pairs` object: one pooled genotype holding recipients
  and donors as samples, plus an edge list. One donor against 40
  candidate recipients costs 41 sample rows, not 80.
- [`matchLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/matchLoad.md)
  scores a whole cohort with `metric = "aa"`, `"eplet"` or `"pirche"`
  and returns one tidy table. A perfectly matched pair scores 0, an
  unscorable pair gives `NA` with a warning, and a locus one side was
  never typed at gives `NA` rather than 0.
- [`asSummarizedExperiment()`](https://www.borch.dev/uploads/deepMatchR/reference/asSummarizedExperiment.md)
  and
  [`fromSummarizedExperiment()`](https://www.borch.dev/uploads/deepMatchR/reference/fromSummarizedExperiment.md),
  plus `as()` methods in both directions. Slots are rows and samples are
  columns. `SummarizedExperiment` is the right container because residue
  dosage, eplet presence and binding scores all live on the same
  samples; `MultiAssayExperiment` would cost a large dependency and buy
  nothing.

### Behaviour changes

- **The pairwise load functions no longer analyze only the first row.**
  [`calculateMismatchLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateMismatchLoad.md),
  [`calculateEpletLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateEpletLoad.md)
  and
  [`calculatePeptideBindingLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculatePeptideBindingLoad.md)
  documented their input as a frame of individuals but hard-coded row 1,
  so a 500-sample object returned a plausible number computed from one
  sample. They now error. If you relied on the old behaviour, subset to
  one sample explicitly.
- **Locus inference no longer invents loci from non-allele columns.** A
  `sample_id` column used to produce a locus named `"sample"`. Allele
  columns are now recognized by an explicit pattern, shared by every
  function that reads them – previously three functions disagreed with
  each other about DRB3/4/5, about the serologic columns
  [`toSerology()`](https://www.borch.dev/uploads/deepMatchR/reference/toSerology.md)
  itself appends, and about covariate columns.
- **Allele matching against IMGT is anchored.**
  [`getAlleleSequence()`](https://www.borch.dev/uploads/deepMatchR/reference/getAlleleSequence.md)
  matched allele names as substrings and took whichever record came
  first in file order, so `"A*01:01"` could match `"A*01:010"`. Matching
  is now field-anchored and prefers a fully expressed allele over a null
  allele.
- [`calculateEpletLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateEpletLoad.md)
  and
  [`calculateMismatchLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateMismatchLoad.md)
  are now S3 generics with methods for `hla_genotype` and `hla_pairs`.
  Their first two arguments are `recipient` and `donor` (was
  `recipient_geno` and `donor_geno`), matching
  [`calculatePeptideBindingLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculatePeptideBindingLoad.md);
  neither was ever called by name in the shipped tests, vignettes or
  examples.
- [`calculateEpletLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateEpletLoad.md)
  gains `direction`, defaulting to `"HvG"` because
  `setdiff(donor, recipient)` is what the function always computed. No
  previously reported eplet load changes.
- [`calculateMismatchLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateMismatchLoad.md)
  gains `direction` and `scoring`. The defaults, `"symmetric"` and
  `"legacy"`, reproduce the previous numbers exactly.
  `scoring = "min_recipient"` with `direction = "HvG"` is the published
  definition – donor alleles absent from the recipient, each scored
  against the most similar recipient allele – and is the likely default
  at 1.0; the argument exists so that change can happen without silently
  moving anyone’s results.

### Fixes

- The session sequence cache was a no-op. `memoise()` returns a new
  closure with its own empty cache, and the wrapper was being built
  inside the calling function, so the whole IMGT set was reloaded for
  every allele. The cache now lives at namespace level and
  [`clearSequenceCache()`](https://www.borch.dev/uploads/deepMatchR/reference/clearSequenceCache.md)
  reports what it emptied.
- A single bad allele in
  [`batchGetSequences()`](https://www.borch.dev/uploads/deepMatchR/reference/batchGetSequences.md)
  warned and continued on macOS but aborted the whole batch on Windows,
  and aborted everywhere below the parallel threshold. Both paths now
  warn and return the rest.
- [`calculatePeptideBindingLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculatePeptideBindingLoad.md)
  read every column of the wide frame, so a spreadsheet carrying `age`
  and `outcome` handed those values to the binding predictor as if they
  were alleles. It now reads the calls.
- `toSerology(return = "genotype")` hand-rolled the object and would
  have dropped any field added to the class. It routes through the
  constructor.

### Dependencies and packaging

- `Imports` drops to 13 from 17. `dplyr` is gone – it was used by one
  function, and `data.table` was already a hard dependency, so carrying
  both made no sense; this removes the largest transitive tree in the
  package. `basilisk`, `reticulate`, `patchwork` and `readxl` move to
  `Suggests` behind runtime checks, so a managed Python environment is
  no longer forced on users who never touch the mhcnuggets backend.
- `rappdirs` is replaced by base
  [`tools::R_user_dir()`](https://rdrr.io/r/tools/userdir.html), which
  is what Bioconductor expects for a cache location. `pracma` and
  `mockery` are dropped; neither was used.
- `biocViews` corrected: `Sequencing` does not apply to this package.
