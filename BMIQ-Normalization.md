## BMIQ Normalization
Pipeline for normalizing Methylation data with BMIQ.

## Input
Matrix with sample row and feature column. One of the feature represent blast% or purity%.

## Output
Output BMIQ normalized matrix

## Installation
https://github.com/gatechatl/DRPPM/wiki/Installation

# load the path of your downloaded DRPPM package.
export PATH="[path of your drppm package]:$PATH"

Step 1 parameters
```
drppm -BMIQNormalizationSingleSample [inputFile] [probeName_index] [type_index] [IndexAfterValues] [path to BMIQ_1.3.R] [sampelNameFile] [outputFile]
```
Step 2 example
```
drppm -BMIQNormalizationSingleSample Easton_120449_sample_methylation_data_clean_append_meta_withNA.txt 1 53 53 /rgs01/resgen/dev/wc/tshaw/RNASEQ_Tools/BMIQ/BMIQ_1.3.R sampleName.txt Easton_120449_sample_methylation_data_clean_append_meta_withNA_normalized.txt
```

Step 2 Parameters
```
drppm -CombineBMIQNormalizedFiles [inputFile] [sampleNameFile] [probeNameIndex] [lastMetaIndex] [outputFile]
```

Step 2 example
```
drppm -CombineBMIQNormalizedFiles Easton_120449_sample_methylation_data_clean_append_meta_withNA.txt sampleName.txt 1 53 Easton_120449_sample_methylation_data_clean_append_meta_withNA_normalized.txt
```
