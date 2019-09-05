## Introduction

Every tool in TOBIAS functions as standalone software, but the package is developed to be run as a full analysis pipeline. Therefore, we provide a pre-set Snakemake workflow (read more about Snakemake [here](https://snakemake.readthedocs.io/en/stable/)) to run peak-calling, bias-correction, footprinting and visualization from ATAC-seq reads in .bam-format.

## Setup
If you have not already done so, please setup TOBIAS within a conda environment:
```
$ conda env create -f snakemake_pipeline/environments/tobias.yaml
$ source activate TOBIAS_ENV
$ python setup.py install
```
You will also need to create an environment for running the MACS2 peak-caller as this runs exclusively in python2:
``` 
$ conda env create -f snakemake_pipeline/environments/macs.yaml 
```
## Data

The example data is originating from [Buenrostro](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4374986/). They provided ATAC-seq of B and T lymphocytes. As already demonstrated, some known T cell factors are more enriched in T cells, like NFAT in the promoter of IL-2. This key cytokine drives T cell growth and functions in inflammatory and autoimmune diseases. Furthermore, canonical factors, like CTCF have a high correlation within these two cell lines. 

With TOBIAS this kind of analysis is easy to address. To further investigate differences we show an example application using this data set reduced to chromosome 4. To gain a comprehensive overview of other TFs that might play a role here, the JASPAR Core was used for the analysis. To run the full analysis, please download the non-redundant vertebrate PFMs in .jaspar or .meme format from [JASPAR](http://jaspar.genereg.net/downloads/) and unzip them.
The raw files were mapped to hg38, example fasta and gtf files are subsets for chromosome 4 of Ensembl GRCh38 release 94.
