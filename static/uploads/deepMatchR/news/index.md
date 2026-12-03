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

### New: nomenclature verbs

- [`hlaResolution()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaResolution.md)
  truncates allele names to 1-4 fields. The suffix goes with the fields
  that carried it, so `A*01:01:01:02N` at two fields is `A*01:01`, not
  `A*01:01N`. The `hla_genotype` method also rewrites `allele_raw`, so
  the wide view cannot still be carrying the resolution you asked to
  drop.

- [`validateAllele()`](https://www.borch.dev/uploads/deepMatchR/reference/validateAllele.md)
  checks names against IPD-IMGT/HLA and reports one of seven states:
  `current`, `deleted` (with the replacement name and the committee’s
  stated reason), `low_resolution` (well formed and a field-aligned
  prefix of real alleles, which is how most laboratories report),
  `group`, `code`, `unknown`, `malformed`. A name withdrawn without a
  replacement was reserved and never assigned, and that is reported as
  its own thing rather than as unknown.

- [`toPGroup()`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md)
  and
  [`toGGroup()`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md)
  map names onto the two IMGT equivalence classes. The resolution each
  needs is a property of the nomenclature, and the package asserts it
  against the shipped tables rather than assuming it: no two-field stem
  spans two P-groups (0 of 8080), while a two-field stem can span up to
  nine G-groups and no three-field stem spans two (0 of 10424). So
  [`toGGroup()`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md)
  on a name covering several G-groups returns `NA` with the count,
  instead of picking one.

- Three new datasets back these: `deepMatchR_wmda_groups` (P- and
  G-group membership), `deepMatchR_wmda_alleles` (47,424 current names)
  and `deepMatchR_wmda_deleted` (198 withdrawn names with replacements).
  [`updateWmdaData()`](https://www.borch.dev/uploads/deepMatchR/reference/updateWmdaData.md)
  now refreshes them too, into a cache file of their own so that a cache
  written by an earlier version keeps serving serology.

### New: MAC codes and HML

- [`updateMACData()`](https://www.borch.dev/uploads/deepMatchR/reference/updateMACData.md)
  downloads and caches the NMDP multiple-allele code registry, and
  [`expandMAC()`](https://www.borch.dev/uploads/deepMatchR/reference/expandMAC.md)
  resolves a code such as `A*01:AB` into the alleles it stands for. The
  registry is a 50 MB download published under NMDP’s own terms, so it
  is cached rather than bundled, and
  [`expandMAC()`](https://www.borch.dev/uploads/deepMatchR/reference/expandMAC.md)
  says so rather than failing obscurely when it is absent.

- The two kinds of code expand differently and both are handled. A code
  whose subtype list holds second fields fills the field it occupies, so
  `A*01:AB` gives `A*01:01` and `A*01:02`. A code whose list holds
  complete designations replaces both fields, so `DRB1*13:BM` gives
  `DRB1*13:05`, `DRB1*13:06` and `DRB1*14:05` – those codes exist to
  span antigen groups, and forcing the written first field back on would
  drop members.

- Expansions are filtered against the current allele list, because a
  code’s membership is fixed when the code is issued while the set of
  alleles that exist keeps changing. `n_dropped` counts the members that
  no longer name an allele.

- [`expandMAC()`](https://www.borch.dev/uploads/deepMatchR/reference/expandMAC.md)
  on an `hla_genotype` fills the `candidates` of its `nmdp_code` calls
  and retypes them `ambiguity_list`. A code the registry could not
  resolve stays `nmdp_code`, which is the honest label.

- [`loadHLA()`](https://www.borch.dev/uploads/deepMatchR/reference/loadHLA.md)
  reads HML, the NMDP’s XML container, as format `"hml"`. Both
  allele-assignment spellings are handled: an inline `<glstring>`, and
  `<haploid>` elements, which is where MAC codes turn up in practice. A
  `<glstring uri="...">` names a GL Service resource rather than
  carrying the typing; it is reported and skipped, because reading a
  file should not call out to a network service. Needs `xml2`, which is
  in Suggests.

### New: structure-aware mismatch

- [`hlaPockets()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaPockets.md)
  gives the positions forming each peptide-binding pocket in IMGT
  mature-protein numbering – the same numbering
  [`alleleResidues()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleResidues.md)
  produces. Class I pockets A-F come from Nguyen, Szeto & Gras (2021)
  Table 1; class II P1/P4/P6/P7/P9/P10 come from Sarri et al. (2018),
  split by chain, since a class II alpha position and a class II beta
  position are different coordinate systems.

- [`pocketMismatch()`](https://www.borch.dev/uploads/deepMatchR/reference/pocketMismatch.md)
  counts, per pair and per pocket, the pocket positions carrying a
  residue the other side does not. Directional, and set-based: a
  heterozygote carrying both of the other side’s residues is not
  mismatched, and a position either side could not be read is counted in
  `n_uncomparable` rather than scored as a match. Pockets share walls,
  so one substitution at class I position 9 counts in both B and C – it
  really does reshape both.

- Only loci the sources covered have a table. A locus without one is
  named in the `uncovered_loci` attribute rather than being scored
  against the classical class I table.

- **No solvent-accessibility table ships, and none is computed.** The
  roadmap asked for eplets weighted by solvent accessibility; ASA is a
  property of a structure rather than of a position – it differs between
  alleles, and between the free and peptide-bound molecule – so a table
  of numbers pinned to positions would look authoritative and be a guess
  for every allele but the one it was measured on. Pocket membership is
  categorical, published per position, and is what is there instead.

- Two discrepancies in the sources are carried openly rather than
  quietly resolved. Class I pocket F includes position 116, which the
  source’s text lists and its Table 1 omits;
  [`hlaPockets()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaPockets.md)
  documents how to drop it. Class II alpha position 76 is recorded under
  P9, as the source’s list gives it, though the sentence after it says
  P10.

### Changed: toSerology() splits

- `resolve_splits` is deprecated and ignored, and warns when passed. It
  never had an effect: `rel_dna_ser.txt` already assigns the split
  antigen wherever WMDA determines one, so the broad-to-split search had
  nothing to find – the lookup it scanned is unique by allele and
  already held the split.

- About 10% of alleles genuinely come back with a broad-level antigen
  (A9, A10, A19, A28, B5, B12, B14, B15, B16, B17, B21, B22, B40, B70,
  Cw3, DQ1, DQ3, DR2, DR3, DR6). That is WMDA declining to commit to a
  split for that allele, and it is reported as WMDA states it rather
  than guessed at from the allele family number.

- `level = c("as_assigned", "broad")` replaces it, going the direction
  the data supports: every split has exactly one broad, so DR15 rolls up
  to DR2 and B51 to B5. That is the level historical PRA records are
  written at.

### Fixed: a test that called out to the network

- `test-updateWmdaData.R` made a live request for IPD release 3.55.0 on
  every suite run, warned about the resulting 404, and asserted only
  that the outcome was either success or failure – true of every
  possible outcome. The download branch is now tested offline with a
  mocked fetch, which actually checks that a new version re-reads every
  file, rewrites the cache and records the version.

### New: evolutionary divergence

- [`hlaDivergence()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDivergence.md)
  gives HLA evolutionary divergence – the Grantham distance between the
  two alleles a person carries, averaged over the antigen-binding
  domain. Per locus, by class, or as one number per sample.
- The Grantham matrix is the published table rather than a recomputation
  from Grantham’s formula. Recomputing from the amino-acid property
  values reproduces the table to within one unit for most pairs but not
  all, so a recomputed matrix would not be the one the HED literature
  and other implementations use.
- Cross-validated against `hlabud::hla_divergence()`. Over eleven pairs
  spanning A, B, C, DRB1 and DQB1, the Grantham sums agree exactly: for
  `A*01:01` against `A*02:01` both arrive at 1901 over the 182 class I
  antigen-binding-domain positions. The reported numbers differ because
  the denominators do. `hlabud` divides by the full width of the IMGT
  alignment – 384 columns for A, which includes the leader peptide and
  everything out to position 350 – and keeps that denominator even when
  its `positions` argument restricts the sum, so its restricted answers
  are not per-site means of the restricted domain.
  [`hlaDivergence()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDivergence.md)
  divides by the number of positions it actually compared, which is the
  published definition of HED as a per-site mean over the
  peptide-binding domain. Rescaling `hlabud`’s restricted answer to the
  compared positions reproduces
  [`hlaDivergence()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDivergence.md)
  to every printed digit on all eleven pairs.
- A locus with one resolved allele and an unreported second slot returns
  `NA`, not 0. Assuming homozygosity there reports the minimum of the
  whole scale, so an incompletely typed sample would read as the most
  conserved one in the cohort; the `status` column names those samples.
  `n_compared` reports how many positions went into each average, since
  partial IMGT entries cover fewer of them.

### New: DPB1 T-cell-epitope permissiveness

- [`dpb1TCE()`](https://www.borch.dev/uploads/deepMatchR/reference/dpb1TCE.md)
  assigns DPB1 alleles to TCE immunogenicity groups and classifies a
  recipient/donor mismatch as permissive, non-permissive GvH or
  non-permissive HvG. A DPB1-identical pair is reported as `"matched"`
  rather than permissive, since there is no mismatch to be permissive
  about.
- Group assignments come from IPD-IMGT/HLA’s own reference file,
  `tce/dpb_tce.csv`, bundled as `deepMatchR_dpb1_tce` (release 3.66.0).
  They are not derivable from the allele name or from the sequence by
  any publicly specified rule, so nothing is inferred – an allele absent
  from the table comes back `NA` and says so. The table is stored at
  two-field grain because the assignment is constant within a protein,
  which the build script checks rather than assumes.
- Null alleles express no protein and have no group. The `N` suffix is
  read from the full allele name *before* truncation, because
  `DPB1*04:01:01:24N` truncates to `DPB1*04:01` – a perfectly good group
  3 protein – and that collision is real in the current release.
- Version 2.0 of the algorithm is what is implemented; the IPD worked
  example for that version is in the test suite. Versions 2.1 and 3.0
  keep the same group assignments but refine directionality using
  immunopeptidome divergence and the group 3 core / non-core split,
  which is not publicly specified in reproducible form. The core
  annotation is returned as data so it can be applied by hand.

### New: population genetics

- [`alleleFrequency()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleFrequency.md)
  tabulates allele frequencies with Wilson score intervals – not Wald,
  because a Wald interval on a frequency of 0.3% runs below zero. The
  denominator is chromosomes actually observed, reported as
  `n_chromosomes`, so a half-typed cohort gives smaller counts rather
  than frequencies biased toward whatever was reported.
- [`hweTest()`](https://www.borch.dev/uploads/deepMatchR/reference/hweTest.md)
  tests Hardy-Weinberg proportions. The default is a Monte Carlo exact
  test on Levene’s conditional probability of the genotype array, which
  is the right choice for a locus with 50 alleles and 1,275 genotype
  classes; `method = "chisq"` is available and says so when its expected
  counts have collapsed.
- [`hlaHaplotypes()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaHaplotypes.md)
  estimates two-locus haplotype frequencies by EM, since phase is not
  observed and a double heterozygote is consistent with two haplotype
  pairs.
  [`hlaLD()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaLD.md)
  builds linkage disequilibrium on top: Cramer’s V (`wn`) and Hedrick’s
  multi-allelic D’, both defined for many alleles rather than two, with
  per-haplotype D, D’ and r-squared under `detail = TRUE`.
- The LD measures run over the complete grid of allele combinations, not
  only the haplotypes that were observed. A combination estimated at
  zero is a haplotype that should have occurred and did not, which is
  where negative disequilibrium lives.

### New: association testing

- [`hlaAssociation()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaAssociation.md)
  scans features against an outcome and returns a tidy table:
  `level = "allele"` for allele dosage (no sequence data needed),
  `level = "residue"` for fine mapping over the dosage matrix, and
  `level = "position"` for a multi-degree-of-freedom omnibus test per
  position. Continuous, binary and
  [`survival::Surv`](https://rdrr.io/pkg/survival/man/Surv.html)
  outcomes, with covariates from a data.frame or from
  [`hlaMeta()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaMeta.md).
- Residue dosages at one position sum to the typed copy number, so the
  omnibus test holds out the most common residue as a reference rather
  than fitting a singular model.
- A likelihood ratio statistic is clamped at zero. The null model is
  nested in the full one, so `2 * (logLik_full - logLik_null)` cannot be
  negative mathematically, but for a feature with no effect it is
  floating-point noise around zero and lands on either side of it
  depending on the BLAS – the same null control gave `1.4e-14` on one
  platform and `0` on another. A statistic within tolerance of zero is
  reported as zero, and one genuinely below it as `NA` with no p-value,
  rather than passing a negative value to
  [`pchisq()`](https://rdrr.io/r/stats/Chisquare.html).
- `min_count` requires a floor on both sides of a feature – carriers and
  non-carriers – and skipped features are counted on the result rather
  than dropped quietly. Every row reports the `n` it was fit on, which
  differs across features whenever typing is incomplete.

### New: the antibody layer

- [`virtualCrossmatch()`](https://www.borch.dev/uploads/deepMatchR/reference/virtualCrossmatch.md)
  takes a recipient’s single-antigen bead result and a donor’s typing
  and reports each donor allele as `"unacceptable"`, `"acceptable"` or
  `"not on panel"`. The third status is the point: a panel carries about
  a hundred alleles and a donor can be typed for one that is not among
  them, so a donor with no unacceptable alleles but some untested ones
  is predicted `"indeterminate"`, never `"negative"`.
- [`calculateCPRA()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateCPRA.md)
  computes cPRA from a list of unacceptable antigens and a reference
  frequency table –
  [`alleleFrequency()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleFrequency.md)
  output works directly, which is how you get a cPRA against your own
  donor pool. It assumes linkage equilibrium between loci and documents
  that the OPTN calculator uses haplotype frequencies and will differ;
  unacceptable antigens the frequency table does not know are reported
  rather than dropped, since dropping them understates the figure.
- [`deconvoluteEplets()`](https://www.borch.dev/uploads/deepMatchR/reference/deconvoluteEplets.md)
  asks the HLAMatchmaker question backwards: for every eplet on the
  panel, how well its presence separates positive beads from negative
  ones, with sensitivity, specificity and a one-sided Fisher exact
  p-value. On the bundled class I example the top hits are 82LR, 80I,
  41T and 80TLR – the Bw4-associated eplets.
- [`sabQC()`](https://www.borch.dev/uploads/deepMatchR/reference/sabQC.md)
  flags beads with too few events to trust and beads at the top of the
  assay’s range. Prozone cannot be detected from one run, because a
  suppressed bead simply looks negative, so the `prozone` flag is `NA`
  unless an EDTA-treated or diluted repeat of the same serum is supplied
  as `treated`.

### Fixed: sample order in the calls table

- [`hlaSamples()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaSamples.md)
  and everything built on it returned samples sorted as strings, so
  `"sample10"` came before `"sample2"` and the order was not the
  input’s. Anything supplying a vector of per-sample values alongside
  the object – an outcome for
  [`hlaAssociation()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaAssociation.md),
  for instance – would have been silently misaligned. Samples now keep
  the order they arrived in.
- `.truncateAllele()` parsed every row rather than every distinct
  allele, which made a pass over the 680,000-row eplet registry take 20
  seconds instead of under one. The registry itself is now cached after
  its first load.

### New: residue numbering, dosage and position variability

- [`alleleResidues()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleResidues.md)
  puts every allele of a locus into IMGT mature-protein numbering –
  position 1 is the first residue after the signal peptide, which is the
  numbering the eplet registry, the published pocket definitions and the
  HLA literature all use. It is the primitive the two verbs below sit
  on, and it is useful on its own when you want the residues rather than
  an encoding of them.
- Numbering is derived locally rather than downloaded. Each allele is
  aligned to its locus’s IMGT reference allele with the `pwalign`
  machinery the package already carries, and positions are read off the
  reference. That keeps `immReferent` the only route to IMGT: deepMatchR
  gains no second downloader and no second cache that could disagree
  with it about the release. The trade-off is that residues an allele
  inserts relative to the reference are dropped, because IMGT names
  those with letter suffixes (`104A`) this coordinate system cannot
  express; no such insertion occurs in the antigen-binding domain of any
  classical locus.
- The derivation is checked rather than asserted. Eplet names in
  `deepMatchR_eplets` encode a position and the residue expected there,
  so the bundled registry is an independent test of the coordinate
  system: agreement is 99.7-100% across HLA-A, -B, -C, -DRB1/3/4/5,
  -DQA1, -DQB1, -DPA1 and -DPB1, and the residual rows are ones whose
  allele name no longer matches the protein it had in the registry’s
  IMGT release. A shifted coordinate system would put that figure near
  zero. The per-locus signal-peptide length is verified against the
  reference allele’s mature-start motif on every load, so a future IMGT
  release that moved it would fail loudly instead of renumbering
  everything by one.
- Partial IMGT entries are placed by the alignment rather than by an
  offset, which matters more than it sounds: well over a quarter of the
  protein entries for the classical loci are translations of exon 2
  alone or exons 2-3 alone, and those begin at mature residue 2, because
  the first codon of the mature class I protein straddles the exon 1/2
  boundary. Positions such an entry does not cover come back `NA` rather
  than as a residue shifted out of frame.
- [`hlaDosage()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDosage.md)
  encodes a genotype object as the number of copies carrying each amino
  acid at each position – features named `DRB1_86_G` – which is the
  numeric representation per-position association testing, fine mapping
  and PCA of allele space all want and an allele name cannot provide.
  `encoding` switches between copy counts and presence, `domain`
  defaults to the antigen-binding domain, and the returned matrix
  carries a `features` data.frame and the per-locus dosage denominator
  as attributes.
- Dosage counts *typed* copies, and says so. A locus with one resolved
  call and an untyped second slot has a denominator of 1, recorded in
  the `n_typed` attribute; `copies = "two"` applies the homozygous
  assumption that most labs report under, but you have to ask for it. A
  locus typed and found genuinely absent is 0 at every residue rather
  than `NA`, since the gene really carries none – the distinction the
  calls table was built to hold.
- [`positionVariability()`](https://www.borch.dev/uploads/deepMatchR/reference/positionVariability.md)
  reports Shannon entropy, the Wu-Kabat variability coefficient and the
  residue count per position, over an allele vector or over a cohort.
  Both measures are given because they disagree usefully: entropy ranks
  a position with two common residues highly, Wu-Kabat ranks one with a
  dominant residue and many rare ones highly. `weight` chooses between
  counting every typed copy in the cohort and counting each distinct
  allele once.

### New: match grades

- [`matchGrade()`](https://www.borch.dev/uploads/deepMatchR/reference/matchGrade.md)
  reports the “X of N” grade donor selection runs on – 6/6 and 8/8 in
  solid organ, 8/8, 10/10 and 12/12 in haematopoietic cell transplant –
  with `panel` naming the conventional loci and `level` switching
  between allele and antigen (serologic) comparison. The default
  resolution is two fields, because a clinical allele-level grade is a
  two-field grade and comparing four-field typings verbatim would score
  `A*02:01:01:01` against `A*02:01:01:02` as a mismatch.
- The grade counts matched slots, while the `mm_hvg` and `mm_gvh`
  columns beside it count distinct foreign alleles per direction. That
  separation is the point: a recipient homozygous for `A*01:01` against
  a donor carrying `A*01:01` and `A*02:01` is one matched slot of two,
  one mismatch to the recipient and none to the donor. Counting slots in
  both directions would report one either way and lose the one-way
  mismatch that decides a transplant.
- DRB3/4/5 are handled from their copy number rather than from column
  count, which is what the calls table was built for. A gene one side
  carries and the other genuinely lacks is one slot compared and a
  mismatch in that side’s direction; a gene both sides lack contributes
  to neither numerator nor denominator, so a shared absence is not
  credited as a match; and a locus that was never on the panel stays out
  of the result entirely.
- `denominator = "observed"` lets an incompletely typed locus lower the
  denominator instead of silently scoring as mismatched, while `"panel"`
  fixes two slots per locus for the conventional reading of “8/8”.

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

- An internal numbering check called
  [`set.seed()`](https://rdrr.io/r/base/Random.html) directly, so
  sampling alleles for the check reset the caller’s RNG stream. It now
  goes through the same save-and-restore helper
  [`simulateCohort()`](https://www.borch.dev/uploads/deepMatchR/reference/simulateCohort.md)
  uses, which puts `.Random.seed` back on exit.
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
- [`updateWmdaData()`](https://www.borch.dev/uploads/deepMatchR/reference/updateWmdaData.md)
  produced non-serologic results for most class I and DRB1 alleles.
  `rel_dna_ser.txt` does not always name an antigen: for roughly half of
  those alleles it gives a four-digit allele-level code instead, so
  `A*02:01` is reported as `0201` rather than `2`, and the old parser
  pasted that onto the locus prefix to yield “A0201”. The codes are now
  rolled up to their antigen using the fourth field of
  `rel_ser_ser.txt`, which the parser had been ignoring. The roll-up has
  to be a lookup rather than string surgery, because the leading digits
  are not the antigen – `4013` is B47, `1502` is B75 and `4802` is B72.
  Codes WMDA does not list, which is all of DPB1, fall back to the
  leading digits with zero-padding removed.
- `.parseSerSer()` joined broad-to-split relationships with `|` while
  the bundled `deepMatchR_wmda_splits` table and `rel_ser_ser.txt`
  itself use `/`, so `resolve_splits = TRUE` could not read its own
  downloaded data. Both sides now use `/`.
- The
  [`updateWmdaData()`](https://www.borch.dev/uploads/deepMatchR/reference/updateWmdaData.md)
  and
  [`clearWmdaCache()`](https://www.borch.dev/uploads/deepMatchR/reference/clearWmdaCache.md)
  examples wrote to and deleted the real user cache.
  `R CMD check --as-cran` runs `\donttest` examples, so checking the
  package downloaded fresh WMDA data into
  [`tools::R_user_dir()`](https://rdrr.io/r/tools/userdir.html) and
  every later
  [`toSerology()`](https://www.borch.dev/uploads/deepMatchR/reference/toSerology.md)
  call in that session – the test suite included – read it instead of
  the bundled tables. Both examples are now `\dontrun`.

### Dependencies and packaging

- `immReferent` now carries a minimum version of 1.1.1, the release that
  adds IPD-IMGT/HLA alignment retrieval (`getIMGTAlignment()`,
  `loadIMGTAlignment()` and `refreshIMGTAlignment()`). Nothing here
  calls that API yet – the position-level verbs still run on the
  package’s own IMGT numbering – but the floor is what migrating them
  onto IMGT-canonical alignment coordinates will require, and an older
  `immReferent` cannot provide it.

- `Imports` drops to 13 from 17. `dplyr` is gone – it was used by one
  function, and `data.table` was already a hard dependency, so carrying
  both made no sense (the five vignettes dropped it too); this removes
  the largest transitive tree in the package. `basilisk`, `reticulate`,
  `patchwork` and `readxl` move to `Suggests` behind runtime checks, so
  a managed Python environment is no longer forced on users who never
  touch the mhcnuggets backend.

- `rappdirs` is replaced by base
  [`tools::R_user_dir()`](https://rdrr.io/r/tools/userdir.html), which
  is what Bioconductor expects for a cache location. `pracma` and
  `mockery` are dropped; neither was used.

- `biocViews` corrected: `Sequencing` does not apply to this package,
  and `LinkageDisequilibrium` was added, since
  [`hlaLD()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaLD.md)
  computes D’, r-squared and multi-allelic Wn.

- `LazyData` is off, as Bioconductor asks. The datasets in `data/` are
  therefore not bound in the package namespace, so a bare
  `deepMatchR_eplets` or a
  [`deepMatchR::deepMatchR_eplets`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_eplets.md)
  no longer resolves. A new internal helper looks in the namespace first
  and falls back to
  [`utils::data()`](https://rdrr.io/r/utils/data.html), and the seven
  call sites that relied on lazy loading now go through it, caching the
  result for the session –
  [`utils::data()`](https://rdrr.io/r/utils/data.html) re-reads the
  `.rda` on every call, and `deepMatchR_eplets` is 683,612 rows, so an
  uncached helper would have turned a free namespace lookup into
  repeated disk reads. User code reaches the datasets with
  [`data()`](https://rdrr.io/r/utils/data.html), which is what their
  help pages have always documented, and each dataset’s help page now
  carries a runnable example showing it.

- The declared R dependency moves from 4.1.0 to 4.6.0, which is what the
  targeted Bioconductor release builds against.

- [`system()`](https://rdrr.io/r/base/system.html) becomes
  [`system2()`](https://rdrr.io/r/base/system2.html) in the netMHCpan
  backend. The arguments go as a vector instead of one shell string, so
  a backend path containing a space no longer needs hand-quoting, and
  the output redirection that used to be part of the command line is now
  `stdout`/`stderr`.

- The MHCnuggets loop no longer assigns across frames with `<<-` from
  inside a [`tryCatch()`](https://rdrr.io/r/base/conditions.html) error
  handler, and no longer calls
  [`rbind()`](https://rdrr.io/r/base/cbind.html) once per allele – each
  allele yields a data.frame and they are bound once.

- Tabs removed from `DESCRIPTION` and from the MAC registry
  documentation, [`sapply()`](https://rdrr.io/r/base/lapply.html)
  replaced with [`vapply()`](https://rdrr.io/r/base/lapply.html), and
  the eight `1:n` sequences replaced with
  [`seq_len()`](https://rdrr.io/r/base/seq.html)/[`seq_along()`](https://rdrr.io/r/base/seq.html).

Three BiocCheck findings are deliberately left as they are:

- The remaining [`set.seed()`](https://rdrr.io/r/base/Random.html) is
  inside the helper that saves `.Random.seed` and restores it on exit.
  Removing the call would remove reproducible simulation; the helper is
  the fix for the thing the check warns about.
- `\dontrun` is kept for
  [`updateWmdaData()`](https://www.borch.dev/uploads/deepMatchR/reference/updateWmdaData.md),
  [`clearWmdaCache()`](https://www.borch.dev/uploads/deepMatchR/reference/clearWmdaCache.md)
  and
  [`predictMHCnuggets()`](https://www.borch.dev/uploads/deepMatchR/reference/predictMHCnuggets.md).
  `\donttest` examples are run by the Bioconductor build, and these
  three download reference data into the user cache, delete that cache,
  and provision a Python environment respectively.
- [`paste0()`](https://rdrr.io/r/base/paste.html) inside a condition
  signal is kept where it builds a conditional message fragment, as in
  `if (skipped > 0L) paste0("; skipped ", skipped)`. The `...` of
  [`message()`](https://rdrr.io/r/base/message.html) cannot express a
  fragment that is sometimes absent.

Packaging and documentation:

- `Title` and `Description` rewritten. The title was “Deep Learning
  Models for HLA Matching”, which described the package the mhcnuggets
  backend was once the centre of; that backend is now one optional,
  `Suggests`-gated peptide binding engine among several, and the package
  is a histocompatibility toolkit. The description named only mismatch
  quantification, in silico patients and “interaction with common tools
  in HLA”, which has not covered what the package does for several
  releases’ worth of work. `README.md` and `_pkgdown.yml` now carry the
  same line, so the package states one name for itself in all three
  places.
- The two figure-bearing vignettes set `fig.retina = 1`. `rmarkdown`
  defaults it to 2, which renders every raster at double resolution and
  roughly quadruples the base64 bytes embedded in the self-contained
  HTML. The antibody article alone was 3.4 MB of the source tarball’s
  5.7 MB, over Bioconductor’s 5 MB guidance for the whole package; at 1
  it is 1.9 MB.
- The vignettes cover serologic conversion, the accessor interface and
  GL String parsing, none of which had narrative documentation – 27 of
  73 exports appeared in no vignette.
  [`plotSAB()`](https://www.borch.dev/uploads/deepMatchR/reference/plotAntibodies.md),
  [`plotPRA()`](https://www.borch.dev/uploads/deepMatchR/reference/plotAntibodies.md),
  [`serologyAUC()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateAUC.md)
  and
  [`cregAUC()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateAUC.md)
  are documented as the argument-pinning wrappers they are.
