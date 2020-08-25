Welcome to the Group-5-miniproject_RNASEQ wiki!
# RNA-Seq data processing and gene expression  analysis workflow

## Background
RNA seq is widely used for gene expression studies to quantify the RNA in a sample using next-generation sequencing (NGS). It is a powerful tool with many applications for gene discovery and quantification. Several tools and pipelines for RNA-seq analysis are available, and H3ABioNet provides an SOP with some recommendations for gene expression analysis in human. In the SOP, we assume differential expression is being assessed between 2 experimental conditions, i.e. a simple 1:1 comparison. The sample data is from a human genome. 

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
