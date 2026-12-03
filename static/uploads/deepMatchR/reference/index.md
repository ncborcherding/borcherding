# Package index

## HLA Import & Export

Read typing data into a genotype object, and write it back out

- [`loadHLA()`](https://www.borch.dev/uploads/deepMatchR/reference/loadHLA.md)
  : Read HLA typing data into the normalized calls schema
- [`combineHLA()`](https://www.borch.dev/uploads/deepMatchR/reference/combineHLA.md)
  : Assemble loaded HLA calls into one genotype object
- [`print(`*`<hla_calls_list>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/print.hla_calls_list.md)
  : Print a list of loaded calls tables
- [`hlaFormats()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaFormats.md)
  : List the input formats loadHLA() can read
- [`detectHLAFormat()`](https://www.borch.dev/uploads/deepMatchR/reference/detectHLAFormat.md)
  : Score an input against every registered format
- [`registerHLAFormat()`](https://www.borch.dev/uploads/deepMatchR/reference/registerHLAFormat.md)
  : Register an input format for loadHLA()
- [`parseGLString()`](https://www.borch.dev/uploads/deepMatchR/reference/parseGLString.md)
  : Parse a GL String into normalized HLA calls
- [`asGLString()`](https://www.borch.dev/uploads/deepMatchR/reference/asGLString.md)
  : Render HLA calls as GL Strings

## Simulation

Generate in silico cohorts for testing, teaching and examples

- [`simulateCohort()`](https://www.borch.dev/uploads/deepMatchR/reference/simulateCohort.md)
  : Simulate a cohort of in silico HLA genotypes

## HLA Genotypes

Create and work with HLA genotype objects

- [`hlaGeno()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaGeno.md)
  : Create an hla_genotype object
- [`validateHlaGeno()`](https://www.borch.dev/uploads/deepMatchR/reference/validateHlaGeno.md)
  : Validate an hla_genotype object
- [`print(`*`<hla_genotype>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/print.hla_genotype.md)
  : Print an hla_genotype object
- [`summary(`*`<hla_genotype>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/summary.hla_genotype.md)
  : Summarize a genotype object

## Accessors

The supported interface to an hla_genotype object

- [`hlaCalls()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaCalls.md)
  : Normalized HLA calls
- [`hlaMeta()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaMeta.md)
  [`` `hlaMeta<-`() ``](https://www.borch.dev/uploads/deepMatchR/reference/hlaMeta.md)
  : Per-sample metadata
- [`hlaLoci()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaLoci.md)
  : Loci present in a genotype object
- [`hlaSamples()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaSamples.md)
  : Sample identifiers
- [`hlaAlleles()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaAlleles.md)
  : Allele calls as a matrix
- [`imgtVersion()`](https://www.borch.dev/uploads/deepMatchR/reference/imgtVersion.md)
  [`` `imgtVersion<-`() ``](https://www.borch.dev/uploads/deepMatchR/reference/imgtVersion.md)
  : IMGT/HLA release recorded on the object
- [`typingResolution()`](https://www.borch.dev/uploads/deepMatchR/reference/typingResolution.md)
  : Typing resolution per sample and locus
- [`copyNumber()`](https://www.borch.dev/uploads/deepMatchR/reference/copyNumber.md)
  : Observed copy number per locus
- [`isHomozygous()`](https://www.borch.dev/uploads/deepMatchR/reference/isHomozygous.md)
  : Homozygosity per locus
- [`isAmbiguous()`](https://www.borch.dev/uploads/deepMatchR/reference/isAmbiguous.md)
  : Ambiguous calls
- [`` `[`( ``*`<hla_genotype>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/sub-.hla_genotype.md)
  : Subset a genotype object by sample and locus
- [`dim(`*`<hla_genotype>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/dim.hla_genotype.md)
  : Dimensions of a genotype object
- [`dimnames(`*`<hla_genotype>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/dimnames.hla_genotype.md)
  : Dimension names of a genotype object
- [`as.data.frame(`*`<hla_genotype>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/as.data.frame.hla_genotype.md)
  : Coerce a genotype object to a data frame

## Pairs & Cohorts

Assemble recipient-donor pairs and score a whole cohort

- [`pairHLA()`](https://www.borch.dev/uploads/deepMatchR/reference/pairHLA.md)
  : Assemble Recipient-Donor Pairs
- [`matchLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/matchLoad.md)
  : Score Every Pair With Any Mismatch Metric
- [`matchGrade()`](https://www.borch.dev/uploads/deepMatchR/reference/matchGrade.md)
  : Antigen and allele match grades
- [`hlaPairs()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaPairs.md)
  : The edge table of a pair object
- [`print(`*`<hla_pairs>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/print.hla_pairs.md)
  : Print a pair object
- [`length(`*`<hla_pairs>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/length.hla_pairs.md)
  : Number of pairs
- [`` `[`( ``*`<hla_pairs>`*`)`](https://www.borch.dev/uploads/deepMatchR/reference/sub-.hla_pairs.md)
  : Subset pairs

## Coercion

Bridge into Bioconductor containers

- [`asSummarizedExperiment()`](https://www.borch.dev/uploads/deepMatchR/reference/asSummarizedExperiment.md)
  : Coerce a Genotype Object to a SummarizedExperiment
- [`fromSummarizedExperiment()`](https://www.borch.dev/uploads/deepMatchR/reference/fromSummarizedExperiment.md)
  : Rebuild a genotype object from a SummarizedExperiment
- [`hla_genotype-coercion`](https://www.borch.dev/uploads/deepMatchR/reference/hla_genotype-coercion.md)
  : Coercion methods

## Sequence Analysis

Functions for retrieving and comparing HLA sequences

- [`getAlleleSequence()`](https://www.borch.dev/uploads/deepMatchR/reference/getAlleleSequence.md)
  : Get Sequence for an HLA Allele
- [`quantifyMismatch()`](https://www.borch.dev/uploads/deepMatchR/reference/quantifyMismatch.md)
  : Quantify Amino Acid Mismatches With Charge/Polarity Awareness (base
  R)
- [`calculateMismatchLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateMismatchLoad.md)
  : Calculate Mismatch Load Between Donor and Recipient Genotypes
- [`getSequenceStats()`](https://www.borch.dev/uploads/deepMatchR/reference/getSequenceStats.md)
  : Get Sequence Statistics
- [`clearSequenceCache()`](https://www.borch.dev/uploads/deepMatchR/reference/clearSequenceCache.md)
  : Clear Sequence Cache

## Residues & Positions

Put alleles into IMGT numbering, then encode or summarise positions

- [`alleleResidues()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleResidues.md)
  : Residues Carried by HLA Alleles at IMGT Positions
- [`hlaDosage()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDosage.md)
  : Residue Dosage Matrix for a Genotype Object
- [`positionVariability()`](https://www.borch.dev/uploads/deepMatchR/reference/positionVariability.md)
  : Amino Acid Variability per IMGT Position

## Divergence

How different are the two alleles a person carries

- [`hlaDivergence()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDivergence.md)
  : HLA evolutionary divergence

## Structure

Peptide-binding pockets, and mismatch restricted to them

- [`hlaPockets()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaPockets.md)
  : Peptide-binding pocket positions
- [`pocketMismatch()`](https://www.borch.dev/uploads/deepMatchR/reference/pocketMismatch.md)
  : Mismatched residues by peptide-binding pocket

## Clinical Matching

Grades, DPB1 permissiveness and the virtual crossmatch

- [`dpb1TCE()`](https://www.borch.dev/uploads/deepMatchR/reference/dpb1TCE.md)
  : HLA-DPB1 T-cell-epitope groups and permissiveness
- [`virtualCrossmatch()`](https://www.borch.dev/uploads/deepMatchR/reference/virtualCrossmatch.md)
  : Virtual crossmatch of a recipient's antibody profile against a donor
- [`calculateCPRA()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateCPRA.md)
  : Calculated panel-reactive antibody

## Population Genetics

Frequencies, Hardy-Weinberg, haplotypes and linkage disequilibrium

- [`alleleFrequency()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleFrequency.md)
  : Allele frequencies with confidence intervals
- [`hweTest()`](https://www.borch.dev/uploads/deepMatchR/reference/hweTest.md)
  : Hardy-Weinberg equilibrium test
- [`hlaHaplotypes()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaHaplotypes.md)
  : Two-locus haplotype frequencies
- [`hlaLD()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaLD.md)
  : Two-locus linkage disequilibrium

## Association Testing

Allele, residue and position-level association with an outcome

- [`hlaAssociation()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaAssociation.md)
  : Association testing of HLA features against an outcome

## Eplet Analysis

Functions for eplet-based immunogenicity analysis

- [`quantifyEpletMismatch()`](https://www.borch.dev/uploads/deepMatchR/reference/quantifyEpletMismatch.md)
  : Quantify Eplet Mismatches Between Two Alleles
- [`calculateEpletLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateEpletLoad.md)
  : Calculate Eplet Load Between Donor and Recipient Genotypes
- [`deconvoluteEplets()`](https://www.borch.dev/uploads/deepMatchR/reference/deconvoluteEplets.md)
  : Which eplets explain a reactivity pattern

## Peptide Binding Prediction

Deep learning models for peptide-MHC binding prediction

- [`predictMHCnuggets()`](https://www.borch.dev/uploads/deepMatchR/reference/predictMHCnuggets.md)
  : Predict peptide–MHC binding with mhcnuggets
- [`calculatePeptideBindingLoad()`](https://www.borch.dev/uploads/deepMatchR/reference/calculatePeptideBindingLoad.md)
  : Calculate Peptide Binding Load for Transplant Risk Assessment
- [`visualizePeptideBinding()`](https://www.borch.dev/uploads/deepMatchR/reference/visualizePeptideBinding.md)
  : Visualize Cross-Locus Peptide Binding Results

## Serology Conversion

Convert between molecular and serological HLA nomenclature

- [`toSerology()`](https://www.borch.dev/uploads/deepMatchR/reference/toSerology.md)
  : Convert HLA Alleles to Serological Equivalents
- [`fromSerology()`](https://www.borch.dev/uploads/deepMatchR/reference/fromSerology.md)
  : Expand Serologic Antigens into Candidate Alleles
- [`updateWmdaData()`](https://www.borch.dev/uploads/deepMatchR/reference/updateWmdaData.md)
  : Update WMDA Nomenclature Data
- [`clearWmdaCache()`](https://www.borch.dev/uploads/deepMatchR/reference/clearWmdaCache.md)
  : Clear WMDA Cache

## Nomenclature

Change an allele name’s resolution, check it, map it to a group

- [`hlaResolution()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaResolution.md)
  : Change the field resolution of allele names
- [`validateAllele()`](https://www.borch.dev/uploads/deepMatchR/reference/validateAllele.md)
  : Check allele names against IPD-IMGT/HLA nomenclature
- [`toPGroup()`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md)
  [`toGGroup()`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md)
  : Map allele names onto P-groups or G-groups
- [`expandMAC()`](https://www.borch.dev/uploads/deepMatchR/reference/expandMAC.md)
  : Expand NMDP multiple-allele codes into allele lists
- [`updateMACData()`](https://www.borch.dev/uploads/deepMatchR/reference/updateMACData.md)
  : Download and cache the NMDP multiple-allele code registry

## Antibody Assays

Visualize and quality-control SAB and PRA assay results

- [`plotAntibodies()`](https://www.borch.dev/uploads/deepMatchR/reference/plotAntibodies.md)
  [`plotSAB()`](https://www.borch.dev/uploads/deepMatchR/reference/plotAntibodies.md)
  [`plotPRA()`](https://www.borch.dev/uploads/deepMatchR/reference/plotAntibodies.md)
  : Plot Antibody Data with Optional Antigen-Level Table or Time-Series
  Trend
- [`plotEplets()`](https://www.borch.dev/uploads/deepMatchR/reference/plotEplets.md)
  : Plot Eplet Results from SPI Assay
- [`calculateAUC()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateAUC.md)
  [`epletAUC()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateAUC.md)
  [`cregAUC()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateAUC.md)
  [`serologyAUC()`](https://www.borch.dev/uploads/deepMatchR/reference/calculateAUC.md)
  : Calculate Antigen AUC Based on MFI
- [`sabQC()`](https://www.borch.dev/uploads/deepMatchR/reference/sabQC.md)
  : Quality control for a single-antigen bead run

## Data

Built-in datasets

- [`deepMatchR_example`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_example.md)
  : Example SAB (Class I/II) and PRA Panels
- [`deepMatchR_cregs`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_cregs.md)
  : CREG–Allele Mapping Data
- [`deepMatchR_dpb1_tce`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_dpb1_tce.md)
  : HLA-DPB1 T-Cell Epitope Group Assignments
- [`deepMatchR_eplets`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_eplets.md)
  : HLA Eplet Assignments (Registry-derived)
- [`deepMatchR_wmda_alleles`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_wmda_alleles.md)
  : Current IPD-IMGT/HLA Allele Names
- [`deepMatchR_wmda_deleted`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_wmda_deleted.md)
  : Withdrawn IPD-IMGT/HLA Allele Names
- [`deepMatchR_wmda_groups`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_wmda_groups.md)
  : WMDA P-Group and G-Group Membership
- [`deepMatchR_wmda_pgroups`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_wmda_pgroups.md)
  : WMDA P-Group Definitions
- [`deepMatchR_wmda_serology`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_wmda_serology.md)
  : WMDA DNA-to-Serology Mapping
- [`deepMatchR_wmda_splits`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_wmda_splits.md)
  : WMDA Broad-to-Split Antigen Relationships

## Utilities

Helper functions and internal utilities

- [`deepmatchrEnv()`](https://www.borch.dev/uploads/deepMatchR/reference/deepmatchrEnv.md)
  : Return a Basilisk environment tailored to the current platform
- [`batchGetSequences()`](https://www.borch.dev/uploads/deepMatchR/reference/batchGetSequences.md)
  : Batch Get Sequences with Parallel Processing
