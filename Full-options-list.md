## All available options
(Parameters marked with * are triggers for this stage. If defined, the pipeline begins with the chosen stage. 
### Pooling scheme 
|Parameter| Description |
|:--|:--|
| **-scheme** | File containing the pooling scheme in tab-separated format( Example [Pooling-scheme.txt](https://github.com/crastr/DNA_Sudoku_pipeline/blob/master/example/datasource/pools-scheme.txt). |
### Stages
#### Raw reads demultiplexing and trimming
|Parameter| Description |
|:--|:--|
| **-fq\*** | Fastq file with raw reads. |
| **-demult** | Fasta file containing demultiplication sequences. Each demultiplexing sequence corresponds to a pool. The first token before any whitespace in the header of the sequence must be the pool label corresponding to the Pooling scheme file. |
| -trseq5 | Fasta file containing adapter sequences to trim from 5-'end. If sequences require adapter trimming, this parameter can be specified more than once or different files can be separated by a comma. |
| -trseq3 | Fasta file containing adapter sequences to trim from 3-'end. If sequences require adapters trimming, this parameter can be specified more than once or different files can be separated by a comma. |
#### Reads mapping
|Parameter| Description |
|:--|:--|
| -dmpf\* | Path to the folder containing demultiplexed reads. Fastq-files should be named as pool identificators in Pool  Scheme file. File extension '*.fq'|
| **-bt2index** | Path to the the bowtie index file |
#### Snp-calling
|Parameter| Description |
|:--|:--|
| -bam\* | Path to a single bam-file containing all mapped reads. Reads of different pools must be marked by 'RG'- tag corresponding to the pool identificator as defined in Pool  Scheme file. |
| **-reference** | Path to the reference fasta file.  fasta-file should be indexed.|
| **- regions** | Path to the bed file containing the coordinates of regions of interest. |
#### Depooling
|Parameter| Description |
|:--|:--|
| -vcf\* | Path to the VCF-file. File must contain all Pool identificators as Samples. File must be indexed. |
| -regions | Path to bed file, containing coordinates of regions of interest. |

### dePoP options
|Parameter|Type|Description|
|:---|:---:|:---|
|-n| [integer] |max number of threads (2 by default)|
|-prefix|[string]|Prefix added to all generated files, "run" by default.|
|-output|[string]|Output directory|
|-org_ploidy|[integer]|The ploidy of a single specimen (ploidy of an organism) (2 by default)|
| -gatk	| [string]| Custom GATK location. If not set the included version will be used. |
### Process options
### Trimming/reads filtering options
|Parameter|Type|Description|
|:---|:---:|:---|
|-trer|[float]|Value of trimming error tolerance. Value ] 0  Default 0.2.|
|-trqual|[integer]|Value of trimming quality  (Cutadapt -q) Default 25.|
|-readlen|[integer]|Read length filter (cutadapt -m) Default 40.|

### Depooling options
|Parameter|Type|Description|
|:---|:---:|:---|
| -seqerr | [float] | Sequencing error rate. Value (0; 0.2]|
| -conf | [float] | Confidence interval of Allele-Pool distribution. Value (0.6; 0.95] |
| -mp | [float] | Mixing accuracy Value [1; 10]|
| -time_limit | [integer] | Time for the analysis of a single combination in milliseconds. |
| -cmb_limit | [integer] | Exponent of base two, indicating the number of computations before interruption. |
| -tries | [integer] | Maximal number of variants distributions of alleles between pools. |
| -success | [integer] | Number of successfully depooled tries. |
| -noIndels | [flag] | No insertion or deletions polymorphisms. |
|-gm|[flag]|Graphic monitor on depooling process.|

### Configuration file
Configuration file is a plain text file. Each line contains an option and its value separated by a white-space. Values defined in a configuration file will be overridden by parameters of command line.

|Parameter| Description |
|--|--|
| -cfg | Path to configuration file. |
