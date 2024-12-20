## Welcome to the summer wiki!
SUMMER is an integrated pipeline for holistic human genomic variations detections via nanopore sequencing.

Overview

Long-read sequencing has flourished and boomed in recent years for deciphering complex genetic problems in human. The pipeline SUMMER incorporates critical softwares in ONT long-read sequencing to provide a handy pathway detecting and annoting possible pathogenic structural variations, dynamic mutations as well as mobile elements, etc. This would promote the clinical understanding of ONT long-read sequencing.

All softwares intergrated in SUMMER are also pushed in the docker container, users can also feel free to achieve self-defined functions.
![image](https://github.com/carolhuaxia/summer/assets/54387977/68088934-e54f-4a6a-aa3d-0980a2378a31)
<img width="1574" alt="1720082904595" src="https://github.com/carolhuaxia/summer/assets/54387977/b392b7ef-25f5-467f-961e-fa7a50a7cb1b">
## Softwares and versions

Clair3

Clair3 v1.0.8

Conda environment: clair3 Dir:/opt/conda/envs/clair3/bin/run_clair3.sh

Minimap2

Minimap2 v2.27-r1193 

Conda environment: base Dir:/opt/minimap2/minimap2

Samtools

Samtools v1.15.1

Conda environment:base Dir:/opt/conda/bin/samtools

Sniffles2

Sniffles2 Version 2.3.3

Conda environment:sniffles Dir:/opt/conda/envs/sniffles/bin/sniffles

CuteSV

CuteSV 2.1.1 

Conda environment:cutesv Dir:/opt/conda/envs/cutesv/bin/cuteSV

Svim

Svim 2.0.0

Conda environment:svim Dir:/opt/conda/envs/svim/bin/svim

CombiSV

CombiSV2.2

Conda environment:base Dir:/opt/combiSV/combiSV2.2.pl

Openjdk

Path:/opt/jdk-17.0.9/bin/java

Svanna

Svanna 1.0.4

Java environment:/opt/jdk-17.0.9/bin/java -jar Dir:/opt/svanna-cli-1.0.4/svanna-cli-1.0.4.jar

Data dir:/opt/svanna-cli-1.0.4/svanna-data

Tldr

Tldr 1.2.2

Conda environment:tldr Dir:/opt/tldr/tldr/tldr

PanDepth

Pandepthv2.25

Conda environment:base Dir:/opt/PanDepth/pandepth

Straglr

Straglr v1.4.4

Conda environmet:straglr Dir:/opt/conda/envs/straglr/bin/straglr-genotype

## Installation

### Method 1 - Docker pull summer (Recommended)


`docker pull chuhongyuan/summer:latest` 

`#download SUMMER at https://github.com/carolhuaxia/summer`

`python PATH_TO_SUMMER/summer -h`

### Method 2 - Singularity

`#On cluster:`


`#module avial #check avialable singularity version`


`#module load singularity/avial.version`


`singularity pull summer.sif docker://chuhongyuan/summer:latest`


`singularity exec summer.sif bash`

Then for singularity usage details, see: https://pku-edu.gitbook.io/summer-pipeline-for-long-read-sequencing/getting-started/singularity-user-guide

## Basic usage(required):

`summer --MODE -i <INPUTDIR> -s <SAMPLEFILE> -o <OUTDIR> -rd <REFDIR> -r <REFFILE> -x {male,female} `

### Example:

`summer --align -rd /data/refseqdir -r hg38.fa -i /data/project/ -s sample.fastq -o /data/output/ -x male`

You may also feel free to enter a container by:

`docker run -it chuhongyuan/summer:latest`

## MODEs of SUMMER
 summer --all: 
 This command will run all the summer pipeline, as following:
* Align the reads
* Report the quality
* Identify SNVs 
* Identify SVs
* Annote SVs 
* Identity STRs in the whole genome 
* Identify Mobile Element

summer --align: 

This command align the reads using minimap2, then index and sort the bam using samtools.

summer --pandepth:

This command will evaluate sequencing quality based on bam files using pandepth.

summer --snv:

This command will detecte SNVs from bam files using clair3.

summer --sv:

This command will detecte SVs from bam files using the software you choose. Input should be sorted bam.

summer --svanna:

This command will annote the SVs using svanna.

summer --mobile_element_detection_mode:

This command will detecte Mobile Elements from bam files using tldr.

summer --WGSstr:

This command will detecte whole genome Tandom Repeats from bam files using straglr.

summer --str:

This command will detecte Tandom Repeats from bam files using straglr. In case when using targeted ONT long-sequencing.
