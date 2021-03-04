Pipeline for normalizing Methylation data with BMIQ.

# load the path of your downloaded DRPPM package.
export PATH="[path of your drppm package]:$PATH"

Input parameters
drppm -BMIQNormalizationSingleSample [inputFile] [probeName_index] [type_index] [IndexAfterValues] [bmiq_path] [sampelNameFile] [outputFile]

drppm -BMIQNormalizationSingleSample Easton_120449_sample_methylation_data_clean_append_meta_withNA.txt 1 53 53 /rgs01/resgen/dev/wc/tshaw/RNASEQ_Tools/BMIQ/BMIQ_1.3.R sampleName.txt Easton_120449_sample_methylation_data_clean_append_meta_withNA_normalized.txt


