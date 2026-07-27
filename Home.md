# StringTie<br>Transcript assembly and quantification for RNA-Seq

## Overview

**StringTie** is a fast and highly efficient assembler of RNA-Seq alignments into potential
transcripts. It uses a novel network flow algorithm as well as an optional *de novo* assembly step
to assemble and quantitate full-length transcripts representing multiple splice variants for each
gene locus. Its input can include not only alignments of short reads that can also be used by other
transcript assemblers, but also alignments of longer sequences that have been assembled from those
reads. In order to identify differentially expressed genes between experiments, StringTie's output
can be processed by specialized software like [Ballgown](https://github.com/alyssafrazee/ballgown),
[Cuffdiff](https://cole-trapnell-lab.github.io/cufflinks/cuffdiff/index.html) or other programs
(DESeq2, edgeR, etc.).

## News

**11/13/2025 - v3.0.3** release:

- addressed cases where `--mix` with some combination of inputs could cause a crash.
- prevented `-e` and `--merge` usage from including duplicated records for some transcripts in the
  output GTF.

**10/16/2025 - v3.0.2** release:

- Improved sensitivity and precision for long-read assembly use cases (`-L` and `--mix`).  
  Ida Shinder contributed these improvements and fixes, including a feature that uses unaligned
  poly(A) tails to better anchor transcript ends.
- Addressed a rare regression where very complex splice graphs in long-read bundles with high error
  rates prevented StringTie from completing the assembly of those bundles.
- Addressed a long-standing issue where `-e` (expression estimation) did not always report all
  transcripts provided via `-G` when they did not overlap any reads (i.e., no coverage), which
  impacted downstream analyses using the `prepDE` script.
- Added a self-contained source package to the release (`stringtie-*.offline.tar.gz`), which
  includes test data and can be used to compile StringTie and run the included tests on systems
  without internet access.
- Added support for the Clang/LLVM C++ compiler toolchain on Linux.

**1/6/2025 - v3.0.0** release:

- increase of accuracy in many cases, as StringTie can now better handle poor or inconsistent guide
  coverage by short or long reads
- `-N/--nasc` options can now be used to assemble and better handle incompletely processed (nascent)
  RNAs that are abundant in the case of rRNA-depletion sequencing samples (e.g. Total RNA Ribo-Zero
  libraries)
- fixes and improvements for the `-e` expression quantification mode, for both long and short RNAseq
  reads

**5/7/2024 - v2.2.3** release:

- fixes for long-read assembly and build scripts

**4/20/2024 - v2.2.2** release:

- fixes an out-of-bounds issue when a large number of predictions are generated
- fixes other rare situations causing a program crash

**1/26/2022 - v2.2.1** release:

- addressing an issue causing `-e` option to not output low coverage transcripts
- fixed a `--ptf` data loading issue

**12/3/2021 - v2.2.0** release hilights:

- `--mix` option allows StringTie to take both short and long read alignments; when this option is
  used, the 2nd BAM (or CRAM) file in the command line must be a long reads alignment file (the 1st
  being the short-reads alignment file); `-L` option should not be used in this case.
- improved transcriptome assembly on mixed data with annotation
- added support for CRAM input files, as StringTie is now built using
  [HTSlib](https://www.htslib.org/)

**3/9/2021 - v2.1.5** release changes:

- adjusted the calculation of coverage for long reads assembly
- new trimming procedure implemented

**7/7/2020 - v2.1.4** release is a maintenance release with the following fixes:

- fixed an issue with `--merge` sometimes incorrectly processing the order of the reference
  sequences
- fixed `-e` issue sometimes entering an infinite loop
- fixed compatibility issue between long transfrag and path assembled so far
- small bug fix in computing long read assemblies

**5/12/2020 - v2.1.3 release** new features and fixes

- added the `--viral` option for long reads from viral data where splice sites do not follow
  consensus
- adjustments to the assembly of long read alignment data
- fixed an occasional issue with the `--merge` option
- made the `-e` compatible with long reads (`-L` option)

*See entire [release history here](History).*
  
## Obtaining and installing StringTie

The current version of StringTie can be downloaded from
[GitHub](https://github.com/gpertea/stringtie):

```
git clone https://github.com/gpertea/stringtie
cd stringtie
make release
```         

For evaluating and further processing the [GTF](https://github.com/gpertea/gclib/wiki/GFF-and-GTF-formats) output of StringTie, utilities like [gffcompare](https://github.com/gpertea/gffcompare) or [gffread](https://github.com/gpertea/gfffread) can be used.

## Licensing and Contact Information

StringTie is free, open source software released under an 
[MIT License <img src="osi-certified-60x50.png" style="vertical-align:middle;" height="50" />](https://opensource.org/licenses/MIT).  
You can contact us about StringTie at:

For technical issues, bug reports and code contributions please use 
[StringTie's GitHub repository](https://github.com/gpertea/stringtie).

  
## Publications

Shumate A, Wong B, Pertea G, Pertea M 
[**Improved transcriptome assembly using a hybrid of long and short reads with StringTie**](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1009730), 
*PLOS Computational Biology* 18, 6 (2022), doi.org/10.1371/journal.pcbi.1009730

Kovaka S, Zimin AV, Pertea GM, Razaghi R, Salzberg SL, Pertea M 
[**Transcriptome assembly from long-read RNA-seq alignments with StringTie2**](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1910-1), 
*Genome Biology* 20, 278 (2019), doi:10.1186/s13059-019-1910-1

Pertea M, Kim D, Pertea GM, Leek JT, Salzberg SL 
[**Transcript-level expression analysis of RNA-seq experiments with HISAT, StringTie and Ballgown**](https://www.nature.com/nprot/journal/v11/n9/full/nprot.2016.095.html), 
*Nature Protocols* 11, 1650-1667 (2016), doi:10.1038/nprot.2016.095

Pertea M, Pertea GM, Antonescu CM, Chang TC, Mendell JT & Salzberg SL. 
[**StringTie enables improved reconstruction of a transcriptome from RNA-seq reads**](https://www.nature.com/nbt/journal/vaop/ncurrent/full/nbt.3122.html) 
[*Nature Biotechnology*](https://www.nature.com/nbt/index.html) 2015, doi:10.1038/nbt.3122
