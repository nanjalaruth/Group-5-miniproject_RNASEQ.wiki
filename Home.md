Welcome to the Group-5-miniproject_RNASEQ wiki!
# RNA-Seq data processing and gene expression  analysis workflow

## Background
RNA seq is widely used for gene expression studies to quantify the RNA in a sample using next-generation sequencing (NGS). It is a powerful tool with many applications for gene discovery and quantification. Here, we assume differential expression is being assessed between 2 experimental conditions, i.e. a simple 1:1 comparison. The sample data is from a human genome. It is highly reccomended to use a HPC environment for increased RAM and computational power.

## Pipeline
The pipeline for this mini-project include:
- `FastQC` for quality check
- `Trimmomatic` for adaptor removal and trimming
- `HISAT2` for alignment and Subread’s `featureCounts` for count generation
- `Kallisto` for pseudoalignment
- `MultiQC` to collect the statistics
-  Statistical analysis in R using `DESEQ`
-  Converting the pipeline to R Markdown
-  Converting the pipeline to Snakemake/Nextflow languages

### Getting Setup

#### A. Installing Miniconda (if needed)

1. [Download Miniconda](https://www.anaconda.com/download/) for your specific OS to your home directory
    - Linux: `wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh`
    - Mac: `curl https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh`
2. Run:
    - `bash Miniconda3-latest-Linux-x86_64.sh`
    - `bash Miniconda3-latest-MacOSX-x86_64.sh`
3. Follow all the prompts: if unsure, accept defaults
4. Close and re-open your terminal
5. If the installation is successful, you should see a list of installed packages with
    - `conda list`
If the command cannot be found, you can add Anaconda bin to the path using:
    ` export PATH=~/miniconda3/bin:$PATH`

