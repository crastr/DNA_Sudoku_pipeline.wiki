Welcome to the dePoP wiki!
# Manual
## Overview
DNA_Sudoku is a pipeline designed for analysis of binned samples of different origin - it transforms reads in 454/Solexa formats into tables showing correspondence between polymorphisms and individual samples(patients). 
Overview

dePoP is a pipeline designed for analysis of NGS-sequences of pooled samples, it identifies the carriers rare Nucleotide Variants (NV) using sequence reads of overlapping pools in 454/Solexa formats, a process we called *de-pooling*. 
dePoP automatizes de-multiplexing, trimming, mapping, snp-calling of raw NGS-reads and performs. De-pooling process is performed by s-dePooler - a novel java application.

dePoP is adapted for work in Linux OS.

## Installation
The pipeline itself requires no installation, but requires the following tools be present in the $PATH variable.

* [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) ver 2.2 or newer 
* [Cutadapt](http://cutadapt.readthedocs.io/en/stable/guide.html)  ver 1.8 or newer
* [samtools](https://sourceforge.net/projects/samtools/files/samtools/) and [bcftools](https://sourceforge.net/projects/samtools/files/samtools/) ver 1.3 or newer.

The following tools are included in repository and alternatively can be installed separately and included in pipeline by defined options:
* [Genome Analysis Toolkit (GATK)](https://software.broadinstitute.org/gatk/) .
* ***s-dePooler***

The following tools are included in repository and **alternatively can be installed separately and included in pipeline by defined options**:

* s-dePooler
* Genome Analysis Toolkit (GATK) 