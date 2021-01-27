## Generate GTF Summary Statistics


## Input
Input a GTF file 

## Output
Output basic statistics like the number of transcripts, number of transcripts with exons, number of unique gene ids, and number of genes with exons.

## Installation
https://github.com/gatechatl/DRPPM/wiki/Installation

## DRPPM Parameters
```
drppm -GTFSummaryStatistics [inputGTFFile]

inputGTFFile: the gtf file that's downloadable example: ftp://ftp.ensembl.org/pub/release-102/gtf/homo_sapiens
```

## Example
```
# Generates the script for the
drppm -GTFSummaryStatistics gencode.v31.primary_assembly.annotation.gtf

```

[TumorPurityCorrection Example Folder](https://github.com/gatechatl/DRPPM_Example_Input_Output/tree/master/TumorPurityCorrection_Example)
