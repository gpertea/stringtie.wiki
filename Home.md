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

## Obtaining and installing StringTie

The current version of StringTie can be downloaded from
[GitHub](https://github.com/gpertea/stringtie):

```
git clone https://github.com/gpertea/stringtie
cd stringtie
make release
```         

For evaluating and further processing the [GTF](https://github.com/gpertea/gclib/wiki/GFF-and-GTF-formats) output of StringTie, utilities like [gffcompare](https://github.com/gpertea/gffcompare) or [gffread](https://github.com/gpertea/gffread) can be used.

## Licensing and Contact Information

StringTie is free, open source software released under an [MIT License](https://opensource.org/licenses/MIT).  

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
