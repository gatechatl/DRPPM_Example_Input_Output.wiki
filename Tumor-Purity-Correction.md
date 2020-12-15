## Tumor Purity Correction


## Input
Matrix with sample row and feature column. One of the feature represent blast% or purity%.

## Output
Output corrected values with the covariate regressed out

## Installation
https://github.com/gatechatl/DRPPM/wiki/Installation

## DRPPM Parameters
```
drppm -GenerateScriptForPartiallingOut [inputFile] [covariate index] [outputScriptFile] [outputFile]
InputFile: the matrix
Covariate Index: column numbering starts at 0. Select the column index with the blastr or purity% or any feature that needs to be regressed out.
outputScriptFile: R script
outputFile: generate the output matrix file
```

## Example
```
# Generates the script for the
drppm -GenerateScriptForPartiallingOut matrix.txt 1 tumor_purity_correction_script.r matrix_purity_corrected.txt
R --vanilla < tumor_purity_correction_script.r
```

[TumorPurityCorrection Example Folder](https://github.com/gatechatl/DRPPM_Example_Input_Output/tree/master/TumorPurityCorrection_Example)
