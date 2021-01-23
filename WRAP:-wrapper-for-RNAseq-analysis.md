WRAP: wrapper for RANseq analysis
v0.21.1.23

The pipeline performs the initial automated processing of RNA sequencing data. 

The pipeline performs mapping, QC, gene quantification, splice event identification, splice event quantification, RNAedited variant calls, and HLA typing. 

The output from the analysis can be used for downstream therapeutic prioritization with CSI-miner. 

Other note:
The pipeline has the option of taking in fastq files or perform remapping. If a previous instance of the STAR mapping was provided with STAR junction calls, it can also be used as the input to skip the mapping process.