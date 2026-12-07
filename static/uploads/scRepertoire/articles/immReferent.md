# Immune Reference Data with immReferent

## Introduction

The [immReferent](https://github.com/BorchLab/immReferent) package
provides a centralized interface for downloading, managing, and loading
immune repertoire and HLA reference sequences from
[IMGT](https://www.imgt.org/),
[IPD-IMGT/HLA](https://www.ebi.ac.uk/ipd/imgt/hla/), and
[OGRDB](https://ogrdb.airr-community.org/). It serves as a core
dependency for immunogenomics packages, ensuring reliable and
high-quality sequence access with local caching for reproducibility.

In the context of scRepertoire, immReferent is useful for:

- Obtaining the reference gene sequences used in TCR/BCR analysis
- Working with HLA alleles in canonical IMGT residue numbering, from the
  IPD-IMGT/HLA alignments
- Exporting formatted references for tools like MiXCR, TRUST4, Cell
  Ranger, and IgBLAST
- Ensuring offline reproducibility through its caching system

## Installation

``` r

devtools::install_github("BorchLab/immReferent")
```

Or via Bioconductor:

``` r

if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("immReferent")
```

## Downloading Reference Sequences

``` r

library(immReferent)
```

### HLA Sequences (IPD-IMGT/HLA)

The IPD-IMGT/HLA database provides reference sequences for the Human
Leukocyte Antigen (HLA) system.

``` r

hla_prot <- getIMGT(gene = "HLA",
                    type = "PROT")

print(hla_prot)
```

    ## AAStringSet object of length 47176:
    ##         width seq                                           names               
    ##     [1]   365 MAVMAPRTLLLLLSGALALTQ...TQAASSDSAQGSDVSLTACKV HLA:HLA00001 A*01...
    ##     [2]   200 MAVMAPRTLLLLLSGALALTQ...GGARGTGLTAGSGPGSHTIQX HLA:HLA02169 A*01...
    ##     [3]   365 MAVMAPRTLLLLLSGALALTQ...TQAASSDSAQGSDVSLTACKV HLA:HLA14798 A*01...
    ##     [4]   365 MAVMAPRTLLLLLSGALALTQ...TQAASSDSAQGSDVSLTACKV HLA:HLA15760 A*01...
    ##     [5]   365 MAVMAPRTLLLLLSGALALTQ...TQAASSDSAQGSDVSLTACKV HLA:HLA16415 A*01...
    ##     ...   ... ...
    ## [47172]   704 MRLPDLRPWTSLLLVDAALLW...AQLQEGQDLYSRLVQQRLMDX HLA:HLA38075 TAP2...
    ## [47173]   704 MRLPDLRPWTSLLLVDAALLW...AQLQEGQDLYSRLVQQRLMDX HLA:HLA38025 TAP2...
    ## [47174]   704 MRLPDLRPWTSLLLADAALLW...AQLQEGQDLYSRLVQQRLMDX HLA:HLA38029 TAP2...
    ## [47175]   704 MRLPDLRPWTSLLLVDAALLW...AQLQEGQDLYSRLVQQRLMDX HLA:HLA38159 TAP2...
    ## [47176]   704 MRLPDLRPWTSLLLVDAALLW...AQLQEGQDLYSRLVQQRLMDX HLA:HLA38463 TAP2...

``` r

cat("Number of sequences:", length(hla_prot), "\n")
```

    ## Number of sequences: 47176

### TCR/BCR Sequences (IMGT)

For T-cell receptor (TCR) and B-cell receptor (BCR) genes, specify the
species and gene or gene family.

``` r

# Download human IGHV nucleotide sequences
ighv_nuc <- getIMGT(species = "human",
                    gene = "IGHV",
                    type = "NUC")
print(ighv_nuc)
```

    ## DNAStringSet object of length 480:
    ##       width seq                                             names               
    ##   [1]   320 CAGGTTCAGCTGGTGCAGTCTG...CCGTGTATTACTGTGCGAGAGA M99641|IGHV1-18*0...
    ##   [2]   300 CAGGTTCAGCTGGTGCAGTCTG...CCTAAGATCTGACGACACGGCC X60503|IGHV1-18*0...
    ##   [3]   320 CAGGTTCAGCTGGTGCAGTCTG...CCGTGTATTACTGTGCGAGAGA HM855463|IGHV1-18...
    ##   [4]   320 CAGGTTCAGCTGGTGCAGTCTG...CCGTGTATTACTGTGCGAGAGA KC713938|IGHV1-18...
    ##   [5]   320 CAGGTGCAGCTGGTGCAGTCTG...TCGTGTATTACTGTGCGAGAGA X07448|IGHV1-2*01...
    ##   ...   ... ...
    ## [476]   320 GAGGCCCAGCTTACAGAGTCTG...CAGCATTTAACTGTGCAGGAAA AB019438|IGHV8-51...
    ## [477]   320 GAGGCCCAGCTTACAGAGTCTG...CAGCATTTAACTGTGCAGGAAA BK063799|IGHV8-51...
    ## [478]   320 GAGGCCCAGCTTACAGAGTCTG...CAGCATTTAACTGTGCAGGAAA IMGT000055|IGHV8-...
    ## [479]   320 GAGGCCCAGCTTACAGAGTCTG...CAGCATTTAACTGTGCAGGAAA AC279961|IGHV8-51...
    ## [480]   320 GAGGCCCAGCTTACAGAGTCTG...CAGCATTTAACTGTGCAGGAAA BK068299|IGHV8-51...

You can also download entire families of genes at once:

``` r

# Download all mouse TRB genes (V, D, J, and C)
trb_mouse <- getIMGT(species = "mouse",
                     gene = "TRB",
                     type = "NUC")
print(trb_mouse)
```

    ## DNAStringSet object of length 76:
    ##      width seq                                              names               
    ##  [1]   326 GTGACTTTGCTGGAGCAAAACCC...TGTACTGCACCTGCAGTGCAGA AE000663|TRBV1*01...
    ##  [2]   324 GTGACTTTGCTGGAGCAAAACCC...CTTGTACTGCACCTGCAGTGCG X01642|TRBV1*02|M...
    ##  [3]   325 GATGGTGGAATCACCCAGACACC...TTCTGGGCCAGCAGTGAACAAA X16694|TRBV10*01|...
    ##  [4]   324 GATTCTGGGGTTGTCCAGTCTCC...GTACTTCTGTGCCAGCTCTCTC M15614|TRBV12-1*0...
    ##  [5]   321 GATTCTGGGGTTGTCCAGTCTCC...TATGTACTTCTGTGCCAGCTCT M30881|TRBV12-1*0...
    ##  ...   ... ...
    ## [72]    47 CTCCTATGAACAGTACTTCGGTCCCGGCACCAGGCTCACGGTTTTAG  K02802|TRBJ2-7*01...
    ## [73]    47 CTCCTATGAACAGTACTTCGGTCCCGGCACTAGGCTCACGGTTTTAG  M16122|TRBJ2-7*02...
    ## [74]   591 NGATTGCGGCTTTCCTATGCAAG...TATGGTCAAAAGAAAGAATTCA IMGT000132|TRBC1*...
    ## [75]   519 NAGGATCTGAGAAATGTGACTCC...CATGGTCAAGAAAAAAAATTCC M26057+M26058+M26...
    ## [76]   519 NAGGATCTGAGAAATGTGACTCC...CATGGTCAAGAAAAAAAATTCC AE000665|TRBC2*03...

### Germline Sets from OGRDB (AIRR)

OGRDB provides AIRR-compliant germline sets for immunoglobulin loci.

``` r

# Human IGH nucleotide sequences (gapped FASTA)
igh_ogrdb <- getOGRDB(
  species = "human",
  locus   = "IGH",
  type    = "NUC",
  format  = "FASTA_GAPPED"
)
igh_ogrdb
```

    ## DNAStringSet object of length 240:
    ##       width seq                                             names               
    ##   [1]    17 GGTACAACTGGAACGAC                               IGHD1-1*01
    ##   [2]    17 GGTATAACCGGAACCAC                               IGHD1-14*01
    ##   [3]    17 GGTATAACTGGAACGAC                               IGHD1-20*01
    ##   [4]    20 GGTATAGTGGGAGCTACTAC                            IGHD1-26*01
    ##   [5]    17 GGTATAACTGGAACTAC                               IGHD1-7*01
    ##   ...   ... ...
    ## [236]   320 CAGGTGCAGCTGGTGCAGTCTG...CCATGTATTACTGTGCGAGATA IGHV7-81*02
    ## [237]   320 GAGGCCCAGCTTACAGAGTCTG...CAGCATTTAACTGTGCAGGAAA IGHV8-51-1*02
    ## [238]   320 GAGGCCCAGCTTACAGAGTCTG...CAGCATTTAACTGTGCAGGAAA IGHV8-51-1*03
    ## [239]   320 GAGGCCCAGCTTACAGAGTCTG...CAGCATTTAACTGTGCAGGAAA IGHV8-51-1*04
    ## [240]   320 GAGGCCCAGCTTACAGAGTCTG...CAGCATTTAACTGTGCAGGAAA IGHV8-51-1*05

## HLA Alignments and IMGT Residue Numbering

`getIMGT(gene = "HLA")` returns *unaligned* sequences, which do not tell
you which residue is position 97 of HLA-A. Alleles differ in length,
many are only partially sequenced, and the mature protein is numbered
from 1 after a leader peptide.
[`getIMGTAlignment()`](https://rdrr.io/pkg/immReferent/man/getIMGTAlignment.html)
downloads and parses the IPD-IMGT/HLA alignment for a locus instead,
keeping the IMGT numbering exactly as IPD-IMGT/HLA records it. This is
the reliable way to ask position-level questions about HLA alleles, such
as the residues lining a peptide-binding pocket.

``` r

hla_a <- getIMGTAlignment(gene = "A",
                          type = "PROT")
hla_a
```

    ## IPD-IMGT/HLA alignment
    ##   locus      : HLA-A (PROT)
    ##   release    : IPD-IMGT/HLA 3.66.0 (2026-10-14)
    ##   alleles    : 9457
    ##   columns    : 413
    ##   reference  : A*01:01:01:01
    ##   positions  : -24 .. 350
    ##   boundaries : 0

The `alignment` element is a character matrix with one row per allele,
named by the full IMGT allele name, and one column per IMGT position.
The column names follow the IMGT labels verbatim:

- The **leader peptide** has negative positions, and the mature protein
  starts at 1. There is **no position 0**.
- Columns that are **insertions** relative to the reference allele are
  labeled `"<position>.<n>"`, such as `"1.1"`.

``` r

head(hla_a$positions, 30)
```

    ##  [1] "-24"  "-23"  "-22"  "-21"  "-20"  "-19"  "-18"  "-17"  "-16"  "-15" 
    ## [11] "-14"  "-13"  "-12"  "-11"  "-10"  "-9"   "-8"   "-7"   "-6"   "-6.1"
    ## [21] "-6.2" "-5"   "-4"   "-3"   "-2"   "-1"   "1"    "1.1"  "1.2"  "2"

A residue is looked up directly by allele and position:

``` r

hla_a$alignment[1:5, c("9", "97", "114", "116")]
```

    ##                9   97  114 116
    ## A*01:01:01:01  "F" "I" "R" "D"
    ## A*01:01:01:02N "F" "R" "S" "S"
    ## A*01:01:01:03  "F" "I" "R" "D"
    ## A*01:01:01:04  "F" "I" "R" "D"
    ## A*01:01:01:05  "F" "I" "R" "D"

The `"-"` (“same as reference”) characters in the alignment files are
expanded to the actual residue. Three characters keep their own meaning:
`"."` is an indel, `"*"` is unknown or unsequenced, and `"X"` is a stop
codon. Count `"*"` as missing when summarizing a position across
alleles:

``` r

pos97 <- hla_a$alignment[, "97"]
sort(table(pos97[pos97 != "*"]), decreasing = TRUE)
```

    ## 
    ##    M    I    R    V    D    X    T    E    G    K    W    N    S 
    ## 3354 2975 2910   10    8    8    6    4    4    4    4    2    1

With `type = "NUC"`, the alignment is in cDNA coordinates and
`boundaries` gives the exon ends. The `alleles` argument keeps only the
alleles you name, which helps with the large nucleotide alignments of
the classical loci:

``` r

dra_nuc <- getIMGTAlignment(gene = "DRA",
                            type = "NUC",
                            alleles = c("DRA*01:01:01:01", "DRA*01:01:01:02"),
                            suppressMessages = TRUE)
dra_nuc$boundaries
```

    ##  82 328 610 
    ##  82 328 610

Alignments share the package cache:
[`loadIMGTAlignment()`](https://rdrr.io/pkg/immReferent/man/loadIMGTAlignment.html)
loads a cached alignment and
[`refreshIMGTAlignment()`](https://rdrr.io/pkg/immReferent/man/refreshIMGTAlignment.html)
re-downloads the latest IPD-IMGT/HLA release.

## Exporting for External Tools

immReferent can export reference sequences formatted for popular
analysis tools.

``` r

igh_seqs <- getIMGT(species = "human",
                    gene = "IGH",
                    type = "NUC",
                    suppressMessages = TRUE)
```

### MiXCR

``` r

mixcr_dir <- tempdir()
mixcr_files <- exportMiXCR(igh_seqs,
                           mixcr_dir,
                           chain = "IGH")
print(mixcr_files)
```

    ## $v_genes
    ## [1] "/tmp/RtmpIIY3Mw/v-genes.IGH.fasta"
    ## 
    ## $d_genes
    ## [1] "/tmp/RtmpIIY3Mw/d-genes.IGH.fasta"
    ## 
    ## $j_genes
    ## [1] "/tmp/RtmpIIY3Mw/j-genes.IGH.fasta"

### TRUST4

``` r

trust4_file <- tempfile(fileext = ".fa")
exportTRUST4(igh_seqs, trust4_file)
cat(head(readLines(trust4_file), 4), sep = "\n")
```

    ## >IGHV1-18*01
    ## CAGGTTCAGCTGGTGCAGTCTGGAGCT...GAGGTGAAGAAGCCTGGGGCCTCAGTGAAGGTCTCCTGCAAGGCTTCTGG
    ## TTACACCTTT............ACCAGCTATGGTATCAGCTGGGTGCGACAGGCCCCTGGACAAGGGCTTGAGTGGATGG
    ## GATGGATCAGCGCTTAC......AATGGTAACACAAACTATGCACAGAAGCTCCAG...GGCAGAGTCACCATGACCACA

### Cell Ranger VDJ

``` r

cellranger_file <- tempfile(fileext = ".fa")
exportCellRanger(igh_seqs, cellranger_file)
cat(head(readLines(cellranger_file), 4), sep = "\n")
```

    ## >IGHV1-18*01
    ## CAGGTTCAGCTGGTGCAGTCTGGAGCT...GAGGTGAAGAAGCCTGGGGCCTCAGTGAAGGTCTCCTGCAAGGCTTCTGG
    ## TTACACCTTT............ACCAGCTATGGTATCAGCTGGGTGCGACAGGCCCCTGGACAAGGGCTTGAGTGGATGG
    ## GATGGATCAGCGCTTAC......AATGGTAACACAAACTATGCACAGAAGCTCCAG...GGCAGAGTCACCATGACCACA

### IgBLAST

``` r

igblast_dir <- tempdir()
igblast_files <- exportIgBLAST(igh_seqs, igblast_dir,
                               organism = "human",
                               receptor_type = "ig")
print(igblast_files)
```

    ## $v_genes
    ## [1] "/tmp/RtmpIIY3Mw/human_ig_v.fasta"
    ## 
    ## $d_genes
    ## [1] "/tmp/RtmpIIY3Mw/human_ig_d.fasta"
    ## 
    ## $j_genes
    ## [1] "/tmp/RtmpIIY3Mw/human_ig_j.fasta"

## Caching and Offline Usage

immReferent automatically caches all downloaded data locally. On
subsequent requests, the cached copy is loaded without network access.

``` r

# List all cached IMGT files
listIMGT()
```

    ##  [1] "/home/runner/.immReferent/human/constant/imgt_human_IGHC.fasta"            
    ##  [2] "/home/runner/.immReferent/human/hla/alignments/A_prot.txt"                 
    ##  [3] "/home/runner/.immReferent/human/hla/alignments/DRA_nuc.txt"                
    ##  [4] "/home/runner/.immReferent/human/hla/hla_prot.fasta"                        
    ##  [5] "/home/runner/.immReferent/Human/ogrdb/Human_IGH_VDJ_published_gapped.fasta"
    ##  [6] "/home/runner/.immReferent/human/vdj_aa/imgt_aa_human_TRBV.fasta"           
    ##  [7] "/home/runner/.immReferent/human/vdj/imgt_human_IGHD.fasta"                 
    ##  [8] "/home/runner/.immReferent/human/vdj/imgt_human_IGHJ.fasta"                 
    ##  [9] "/home/runner/.immReferent/human/vdj/imgt_human_IGHV.fasta"                 
    ## [10] "/home/runner/.immReferent/human/vdj/imgt_human_IGKJ.fasta"                 
    ## [11] "/home/runner/.immReferent/human/vdj/imgt_human_IGKV.fasta"                 
    ## [12] "/home/runner/.immReferent/human/vdj/imgt_human_IGLJ.fasta"                 
    ## [13] "/home/runner/.immReferent/human/vdj/imgt_human_IGLV.fasta"                 
    ## [14] "/home/runner/.immReferent/immReferent_log.yaml"                            
    ## [15] "/home/runner/.immReferent/mouse/constant/imgt_mouse_TRBC.fasta"            
    ## [16] "/home/runner/.immReferent/mouse/vdj/imgt_mouse_TRBD.fasta"                 
    ## [17] "/home/runner/.immReferent/mouse/vdj/imgt_mouse_TRBJ.fasta"                 
    ## [18] "/home/runner/.immReferent/mouse/vdj/imgt_mouse_TRBV.fasta"

To load strictly from cache (no downloads):

``` r

cached <- loadIMGT(species = "human",
                   gene = "IGHV",
                   type = "NUC")
```

To force a re-download when the online data has been updated
([`refreshIMGTAlignment()`](https://rdrr.io/pkg/immReferent/man/refreshIMGTAlignment.html)
does the same for HLA alignments):

``` r

fresh <- refreshIMGT(species = "human",
                     gene = "IGHV",
                     type = "NUC")
```

You can change the cache location for a session or permanently via
`.Rprofile`:

``` r

options(immReferent.cache = "/path/to/shared/cache")
```

## Session Info

``` r

sessionInfo()
```

    ## R version 4.6.2 (2026-10-29)
    ## Platform: x86_64-pc-linux-gnu
    ## Running under: Ubuntu 26.04.1 LTS
    ## 
    ## Matrix products: default
    ## BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3 
    ## LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.32.so;  LAPACK version 3.12.0
    ## 
    ## locale:
    ##  [1] LC_CTYPE=C.UTF-8       LC_NUMERIC=C           LC_TIME=C.UTF-8       
    ##  [4] LC_COLLATE=C.UTF-8     LC_MONETARY=C.UTF-8    LC_MESSAGES=C.UTF-8   
    ##  [7] LC_PAPER=C.UTF-8       LC_NAME=C              LC_ADDRESS=C          
    ## [10] LC_TELEPHONE=C         LC_MEASUREMENT=C.UTF-8 LC_IDENTIFICATION=C   
    ## 
    ## time zone: UTC
    ## tzcode source: system (glibc)
    ## 
    ## attached base packages:
    ## [1] stats     graphics  grDevices utils     datasets  methods   base     
    ## 
    ## other attached packages:
    ## [1] immReferent_1.3.1
    ## 
    ## loaded via a namespace (and not attached):
    ##  [1] jsonlite_2.0.0      selectr_0.8-1       compiler_4.6.2     
    ##  [4] crayon_1.5.3        xml2_1.6.0          Biostrings_2.80.2  
    ##  [7] jquerylib_0.1.4     systemfonts_1.3.5   IRanges_2.46.0     
    ## [10] Seqinfo_1.2.0       textshaping_1.1.0   yaml_2.3.12        
    ## [13] fastmap_1.2.0       R6_2.6.1            XVector_0.52.0     
    ## [16] generics_0.1.4      curl_8.2.0          knitr_1.52         
    ## [19] BiocGenerics_0.58.1 htmlwidgets_1.6.4   tibble_3.3.1       
    ## [22] desc_1.4.3          bslib_0.12.0        pillar_1.11.1      
    ## [25] rlang_1.3.0         cachem_1.1.0        xfun_0.63          
    ## [28] fs_2.1.0            sass_0.5.0          otel_0.3.0         
    ## [31] cli_3.6.6           pkgdown_2.2.1       magrittr_2.0.5     
    ## [34] digest_0.6.39       rvest_1.0.5         lifecycle_1.0.5    
    ## [37] S4Vectors_0.50.3    vctrs_0.7.3         evaluate_1.0.5     
    ## [40] glue_1.8.1          ragg_1.5.2          stats4_4.6.2       
    ## [43] rmarkdown_2.32      httr_1.4.9          pkgconfig_2.0.3    
    ## [46] tools_4.6.2         htmltools_0.5.9
