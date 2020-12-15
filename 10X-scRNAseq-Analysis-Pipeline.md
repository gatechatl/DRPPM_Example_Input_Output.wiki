Pipeline for single cell RNAseq analysis. The pipeline utilizes pipeline from Seurat to perform the TSNE and hierarchical clustering and to get up-regulated genes in each cluster. Post-processing is then performed using DRPPM generated scripts to generate an interactive HTML. 

## Installation
https://github.com/gatechatl/DRPPM/wiki/Installation

## Pre-requisite for St Jude Users
```
## Load R version 3.5.1 
module load module load R/3.5.1
## This version of R contains Seurat version number
## Seurat_3.1.1
```
## This pipeline was based on Seurat v3.1.1
https://github.com/satijalab/seurat/releases

## Cell Ranger Example 
Step0 pre-processing the raw sequencing reads (St. Jude Users)

```
bsub -P CBGL -q pcgp -J Demuxv -n 9 -R 'rusage[mem=5000]' -R span[hosts=1] cellranger mkfastq --run=/research/dept/cmpb/genomicsLab/runs/170809_K00202_0144_AHKG2NBBXX --samplesheet=/research/dept/cmpb/genomicsLab/runs/170809_K00202_0144_AHKG2NBBXX/SampleSheet.csv --localcores=9 --localmem=36

bsub -P CBGL -q pcgp -J RHB1 -n 9 -R 'rusage[mem=5000]' -R span[hosts=1] cellranger count --id=RHB_i --transcriptome=/research/rgs01/reference/public/10XGenomics/cellranger/1.2.0/refdata-cellranger-hg19_and_mm10-1.2.0 --fastqs=/research/dept/cmpb/genomicsLab/runs/170809_K00202_0144_AHKG2NBBXX/HKG2NBBXX/outs/fastq_path --sample=RHB_i --indices=SI-GA-A10 --cells=6000 --localcores=9 --localmem=36
```
If you processed your data from raw fastq, then skip to Step 3 Generate the Seurat Script

Download GSE98638 from [here](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE98638)


## Generate the Seurat Script
Step1 Reformat the downloaded matrix
``` step1_filter_first_column.sh
# Remove the first column from the matrix
# drppm -RemoveColumnsFromMatrix [inputFile] [col number ex: 0] [outputFile]
# [inputFile]: the input matrix file.
# [col number]: The column number to remove from the matrix. Counting begins with 0, which represent the first column from the left.
# [outputFile]: the output matrix file
drppm -RemoveColumnsFromMatrix GSE98638_HCC.TCell.S5063.count.txt 0 GSE98638_HCC.TCell.S5063.count_filt1col.txt

# Merge the gene name if there are duplicated gene symbols
# drppm -MergeGeneName [InputFile] [Merge options: MEDIAN/AVERAGE/MAX][OutputFile] [boolean: true/false quotation or no quoatation]
# [inputFile]: the input matrix file.
# Merge options: If duplicates exist, merge symbol by taking the MEDIAN, AVERAGE, or MAX.
# [outputFile]: the output matrix file
# [Quotation Boolean Option]. selection "true" or "false". The gene symbols could be in quotations or no quotations.
drppm -MergeGeneName GSE98638_HCC.TCell.S5063.count_filt1col.txt MAX GSE98638_HCC.TCell.S5063.count_filt1col_max.txt

# Remove any gene rows with zero counts
# drppm -RemoveZeroCountGenes [inputFile] [proportion with zero cutoff: 0.0 to 1.0] [outputFile]
# [inputFile]: the input matrix file.
# [cutoff]: the proportion of samples with the zero. If you want to remove rows with zero across all samples then set to 1.0. If you want to remove row with zeros across 25% of the samples then set to 0.25.
# [outputFile]: the output matrix file
drppm -RemoveZeroCountGenes GSE98638_HCC.TCell.S5063.count_filt1col_max.txt 1 GSE98638_HCC.TCell.S5063.count_filt1col_max_zero.txt
```
Step2 Generate the cell ranger matrix. (Run this if you
``` step2_create_cell_ranger_matrix_folder.sh
# Generate the cell ranger output folder
mkdir CellRangerFolder

# Convert any matrix into a cell ranger output folder 
# drppm -ConvertMatrix2CellRangerExpressionOutputNoGTFNoManip [inputFileMatrix] [outputGeneFile] [outputSampleFile] [outputMatrixFile]
# [inputFileMatrix]: the input matrix file.
# [outputGeneFile]: output of the gene file. Seurat expects the fileName "genes.tsv" 
# [outputSampleFile]: output the barcode/sampleNames file. Seurat expects the fileName "barcodes.tsv"
# [outputMatrixFile]: output of the matrix file. Seurat expects the fileName "matrix.mtx"
drppm -ConvertMatrix2CellRangerExpressionOutputNoGTFNoManip GSE98638_HCC.TCell.S5063.count_filt1col_max_zero.txt CellRangerFolder/genes.tsv CellRangerFolder/barcodes.tsv CellRangerFolder/matrix.mtx

```
Step 3 Generate the Seurat Script
```
# Generate the Seurat Script based on Seurat_3.1.1
# drppm -RunSeuratAnalysisFromCellRanger [folderPath] [prefix] [outputFolder] [organism: human or mouse] [cutoff_filter: true or false] [min gene per cell] [max gene per cell]
# [folderPath]: input folder path of the CellRangerFolder created in step2 or by Cell Ranger.
# [prefix]: prefix name that will be used for the output files
# [outputFolder]: define the output folder where all the output will be generated.
# [organism: human or mouse]: place holder parameter... put human or mouse.
# [cutoff_filter true or false]: place holder parameter... was used for performing additional filtering
# [min gene per cell]: place holder parameter... will be used to define the minimum number of genes to filter the cell.
# [max gene per cell]: place holder parameter... will be used to define the maximum number of genes to filter the cell.
drppm -RunSeuratAnalysisFromCellRanger CellRangerFolder/ 2017_Cell_Liver 2017_Cell_Liver_Seurat human false 1 20000 > 2017_Cell_Liver_Seurat.r
```
## Example R script
[2017_Cell_Liver_Seurat.r](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat.r)
## Example output folder
https://github.com/gatechatl/DRPPM_Example_Input_Output/tree/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat

## Key outputs from Seurat
* Histogram of the Expression Matrix

[Histogram before normalization](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat/2_2017_Cell_Liver_Single.Data0_Histogram_Expr_Sum_per_Cell.pdf)

* Histogram after normalization

[Histogram after normalization](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat/5_2017_Cell_Liver_Total_Expr_After_Norm.pdf)

* PCA plot

[PCA Plot](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat/6_2017_Cell_Liver_PCAPlot.pdf)

* TSNE Plot of different Resolution and Perplexity were generated

[TSNE Resolution 0.1; Perplexity 10](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat/8_2017_Cell_Liver_TSNEPlot_Res0.1_Per10.pdf)

[TSNE Resolution 0.2; Perplexity 20](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat/8_2017_Cell_Liver_TSNEPlot_Res0.2_Per20.pdf)

[TSNE Resolution 0.3; Perplexity 20](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat/8_2017_Cell_Liver_TSNEPlot_Res0.3_Per20.pdf)

[TSNE Resolution 0.5; Perplexity 100](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat/8_2017_Cell_Liver_TSNEPlot_Res0.5_Per100.pdf)

## Post processing of the Seurat result
* Input Files

[2017_Cell_Liver_TSNE_Res0.3_Per20.txt](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat_PostProcessing/2017_Cell_Liver_TSNE_Res0.3_Per20.txt)

[2017_Cell_Liver_CellsIdentity_Res0.3_Per20.txt](https://github.com/gatechatl/DRPPM_Example_Input_Output/blob/master/10X-scRNAseq-Analysis-Pipeline/Example_Output/2017_Cell_Liver_Seurat_PostProcessing/2017_Cell_Liver_CellsIdentity_Res0.3_Per20.txt)

Step 1 reformat the matrix (step1_clean_quotations.sh)
```
# Remove the quotations from the matrix.
# drppm -RemoveQuotations [inputFile] [outputFile]
# [inputFile]: input matrix file
# [outputFile]: output matrix file
drppm -RemoveQuotations 2017_Cell_Liver_CellsIdentity_Res0.3_Per20.txt 2017_Cell_Liver_CellsIdentity_Res0.3_Per20_CellsIdentity_quotations.txt
drppm -RemoveQuotations 2017_Cell_Liver_TSNE_Res0.3_Per20.txt 2017_Cell_Liver_TSNE_Res0.3_Per20_quotation.txt
```

Step 2 append the TSNE file with the cluster annotation (step2_combine_tsne_cellidentity.sh)
```
# Combine the two matrix together based on the gene symbols
# drppm -CombineTwoMatrixWithMismatch [inputFile1] [inputFile2] [newOutputFile]
# [inputFile1]: the first matrix
# [inputFile2]: the second matrix
# [outputFile]: the combined matrix
drppm -CombineTwoMatrixWithMismatch 2017_Cell_Liver_TSNE_Res0.3_Per20_quotation.txt 2017_Cell_Liver_CellsIdentity_Res0.3_Per20_CellsIdentity_quotations.txt 2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity.txt

```
Step 3 append color based on the cluster annotation (step3_append_color.sh)
```
# Append the color information based on the annotation. This will be used to define the color of the node.
# drppm -AppendColorAsMetaInfo [inputMatrixFile] [type_index] [outputFile]
# [inputMatrixFile]: the matrix containing the TSNE and annotation information
# [type_index]: the column number where the program will look for the annotation information. The first column from the left is 0.
# [outputFile]: the output matrix with the appended color
drppm -AppendColorAsMetaInfo 2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity.txt 3 2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity_Color.txt
```
Step 4 Generate the HTML page
```
# Generate html-javascript file 
# drppm -GenerateScatterPlotJavaScriptUserInputInitializeColor [inputMatrix] [name_index] [x_axis_index] [y_axis_index] [meta_index] [x_logFC_cutoff] [y_logFC_cutoff] [xaxis_title] [yaxis_title] [meta_title] [color_opacity_name] [color_index_name] [node_size] [SkipHeaderFlag:true/false] [writeNameFlag:true/false]
# [inputMatrix]: input matrix file from the TSNE with color annotation
# [name_index]: the column index with the gene name. First column begins with 0.
# [x_axis_index]: the column index with the x-axis TSNE value. First column begins with 0.
# [y_axis_index]: the column index with the y-axis TSNE value. First column begins with 0.
# [meta_index]: the list of column indices that will be used in the annotation. If more than one indices, they should be separated by comma.
# [x_logFC_cutoff]: define the x-axis cutoff range to display.
# [y_logFC_cutoff]: define the y-axis cutoff range to display.
# [xaxis_title]: the x-axis title name.
# [yaxis_title]: the y-axis title name.
# [meta_title]: the list of name for each of the annotation entries. If more than one entry, they should be separated by comma.
# [color_opacity_name]: The annotation name for the opacity column.
# [color_index_name]: The annotation name for the column containing the color of the node.
# [node_size]: The node size in pixel.
# [SkipHeaderFlag:true/false]: if true, then the first row will be ignored.
# [writeNameFlag:true/false]: if true, the name of the node will be appended. We usually set this as false.
drppm -GenerateScatterPlotJavaScriptUserInputInitializeColor 2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity_Color.txt 0 1 2 3,4,5 9999 9999 TSNE_1 TSNE_2 Cluster,Color,Opacity Opacity Color 4 true false > 2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity_Color.txt.html
```
## HTML output 
* TSNE output in HTML

2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity_Color.txt.html

Step 5 Append color based on gene expression or any continuous variable. (step5_expr_html.sh) 
```
# Generate a matrix with appended color based on gene expression or any continuous variable. 
# drppm -AppendExpressionColorAsMetaData [inputMatrixFile] [geneExpressionMatrix] [geneName] [normalization_factor 0 to 100; recommend 75 or 90] [takeLog boolean] [outputMatrixWithColor]
# [inputMatrixFile]: input matrix file containing the TSNE.
# [geneExpressionMatrix]: the gene expression matrix that contain matching sampleName 
# [geneName]: the gene of interest
# [normalization_factor 0 to 100; recommend 75 or 90]: This determines the coloring. 95 sets the 95th percentile as the max color range. This will prevent few outlier from distorting the coloring.
# [takeLog boolean]: true to take log2.
# [outputMatrixWithColor]: output the matrix with the appended color information.
drppm -AppendExpressionColorAsMetaData 2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity.txt GSE98638_HCC.TCell.S5063.TPM_filt1col.txt TCF7 95 false 2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity_TCF7.txt

# Generate html-javascript file; same as previous step
# drppm -GenerateScatterPlotJavaScriptUserInputInitializeColor [inputMatrix] [name_index] [x_axis_index] [y_axis_index] [meta_index] [x_logFC_cutoff] [y_logFC_cutoff] [xaxis_title] [yaxis_title] [meta_title] [color_opacity_name] [color_index_name] [node_size] [SkipHeaderFlag:true/false] [writeNameFlag:true/false]
# [inputMatrix]: input matrix file from the TSNE with color annotation
# [name_index]: the column index with the gene name. First column begins with 0.
# [x_axis_index]: the column index with the x-axis TSNE value. First column begins with 0.
# [y_axis_index]: the column index with the y-axis TSNE value. First column begins with 0.
# [meta_index]: the list of column indices that will be used in the annotation. If more than one indices, they should be separated by comma.
# [x_logFC_cutoff]: define the x-axis cutoff range to display.
# [y_logFC_cutoff]: define the y-axis cutoff range to display.
# [xaxis_title]: the x-axis title name.
# [yaxis_title]: the y-axis title name.
# [meta_title]: the list of name for each of the annotation entries. If more than one entry, they should be separated by comma.
# [color_opacity_name]: The annotation name for the opacity column.
# [color_index_name]: The annotation name for the column containing the color of the node.
# [node_size]: The node size in pixel.
# [SkipHeaderFlag:true/false]: if true, then the first row will be ignored.
# [writeNameFlag:true/false]: if true, the name of the node will be appended. We usually set this as false.
drppm -GenerateScatterPlotJavaScriptUserInputInitializeColor 2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity_TCF7.txt 0 1 2 3,5,6,4 9999 9999 TSNE_1 TSNE_2 Cluster,Expr,Color,Opacity Opacity Color 4 true false > 2017_Cell_Liver_TSNE_Res0.3_Per20_CellsIdentity_TCF7.txt.html

```

## For additional QC information
https://f1000research.com/articles/5-2122