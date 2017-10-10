Welcome to the dePoP wiki!
# Manual
## Overview
DNA_Sudoku is a pipeline designed for analysis of binned samples of different origin - it transforms reads in 454/Solexa formats into tables showing correspondence between polymorphisms and individual samples(patients). 
Overview

dePoP is a pipeline designed for analysis of NGS-sequences of pooled samples, it identifies the carriers rare Nucleotide Variants (NV) using sequence reads of overlapping pools in 454/Solexa formats, a process we called *de-pooling*. 
dePoP automatizes de-multiplexing, trimming, mapping, snp-calling of raw NGS-reads and performs. De-pooling process is performed by s-dePooler - a novel java application.

dePoP is adapted for work in Linux OS.

## Installation
### The pipeline itself requires no installation, but requires the following tools be present in the $PATH variable. he pipeline has the following dependencies:

* Bowtie2 ver X or newer http://bowtie-bio.sourceforge.net/bowtie2/index.shtml
* Cutadapt http://cutadapt.readthedocs.io/en/stable/guide.html
* Samtools http://samtools.sourceforge.net/
###
The following tools are included in repository and **alternatively can be installed separately and included in pipeline by defined options**:

* s-dePooler
* Genome Analysis Toolkit (GATK) 