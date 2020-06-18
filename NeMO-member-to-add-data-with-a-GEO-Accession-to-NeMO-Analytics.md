This vignette walks you through the process of downloading a dataset using a GEO ID either from recount or GEO and creating a format that can be imported into NeMO Analytics. This vignette is written with the perspective of a member of NeMO Team. This vignette requires the following high-level steps:

1. Download data from recount/GEO and create 3-tab file with experimental metadata, column metadata, and expression matrix
2. Create gEAR properties file
3. Convert gEAR properties file to JSON
4. Convert the 3-tab format to H5AD
5. Upload/move files to NeMO Archive 

## 1. Download the dataset
* Modify and run the following R script either at the command line or through R Studio to download data. First, check to see if the data is available at recount and use the recount code, else use the code specific for GEO
### 1.a Download data from recount
Search for the data on this website: https://jhubiostatistics.shinyapps.io/recount/ using the Genbank Project ID (SRPXXXXXX) or EBI ID (ERPXXXXXX). If this data is available then use the following code to download the data:

```
project_info <- abstract_search('GSE61491')
 download_study(project_info$project)  

## Load the data
 load(file.path(project_info$project, 'rse_gene.Rdata'))
  browse_study(project_info$project)

rse <- scale_counts(rse_gene)  
colData(rse)$group <- sample_info$group 
colData(rse)$gene_target <- sample_info$gene_target 
``` 

### 1.b Download data from GEO
If the data is not available at Recount then download the data from GEO using the script below. Please modify it as needed. At the end of running this script you will have three files with the prefix ID<GSEXXXXXX>, one for the expression matrix, one with column metadata, and one with row metadata. The row metadata will have gene symbols and will need to be converted to ENSEMBL IDs which is done in the next step.

```
#GSE123021
#GSE69952
#GSE56899
##https://www.bioconductor.org/packages/release/bioc/vignettes/recount/inst/doc/recount-quickstart.html

if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install()

library(BiocManager)
BiocManager::install("GEOquery")
library(GEOquery)
library(biomaRt)
library(recount)

setwd("./")

# Retrieve the expression matrix
data <- getGEO('GSE69952',GSEMatrix=TRUE)
  
# Retrieve the column metadata
meta=pData(phenoData(data[[1]]))
obs=meta[c(17,42:43)]
names(obs)=c("observations","time","group")
obs$type=paste(obs$group,obs$time,sep="_")
obs$replicate <- ave( 1:nrow(obs), obs$group,obs$type, factor( obs$type), FUN=function(x) 1:length(x) )
  
# Write the observations file to the file system
write.table(obs,file="IDGSE69952_COLmeta.tab",sep="\t",row.names=F,quote=F)
 
sfiles = getGEOSuppFiles('GSE69952',fetch_files=T)
fnames = rownames(sfiles)
  
# Check the fnames to idenitfy the index of the file and replace the index
countsFileName = fnames[1]
 
# Read the FPKM values from the supplementary files and write the expression matrix  
count=read.csv(countsFileName, header=T, check.names=F)
names(count)[1]="observations"
rownames(count)=count$observations
  
# get ensemble annotation_info. Change the database to point to the right database name. 
# Here we are using the mouse annotation database
mart = useMart( 'ensembl' )
datasets <- listDatasets(mart)
mart = useDataset( 'mmusculus_gene_ensembl' , mart = mart )
ensembl = getBM( attributes = c('ensembl_gene_id','mgi_symbol') , mart=mart)
names(ensembl)[2]="gene_symbol"

####prepare genes.tab #############
genes=data.frame(row.names(count))
names(genes)="ensembl_ID"
genes.ann=merge(ensembl,genes,by.x="gene_symbol",by.y="ensembl_ID")
names(genes.ann)=c("gene_symbol","ensembl_ID")
genes.ann = genes.ann[,c(2:1)]

keep.index = match(count$observations,genes.ann$gene_symbol)
count$ensembl_ID = genes.ann$ensembl_ID[keep.index]
if(length(is.na(keep.index))>0){
	count = count[-which(is.na(keep.index)),]
}
count[,1] = count[,'ensembl_ID'] ## overwrite gene id's with ensembl id's 
count = count[,-which(colnames(count)=='ensembl_ID')] ## delete duplicate 
colnames(count)[1] = 'ensembl_ID' ## rename first column containing ensembl id's 

write.table(count,file="IDGSE69952_DataMTX.txt", sep="\t", quote=F, row.names=F)

# Write the row metadata to the file
write.table(genes.ann,file="IDGSE69952_ROWmeta.tab",sep="\t",quote=F,row.names=F)
```
## 2. Create gEAR properties file
Create an Excel spreadsheet using this as an example: https://umgear.org/user_templates/metadata_example.xlsx. The highlighted fields in _value_ column are required. Once the file is saved you will be converting this to a JSON file as described in the next step.

## 3. Convert gEAR properties file to JSON
gEAR requires that the dataset has some required properties in a JSON format. This step converts the tab named _metadata_ in the Excel file to a JSON file and converts the values from the first two columns with the names _filed_ and _value_. 

An example of the Excel file with the properties can be found here: https://umgear.org/user_templates/metadata_example.xlsx 

From Unix command line execute the following command:
```

convert_excel_metadata_to_json.py -i <Excel filename> -o <GSE Prefix.json>
```

Please verify that your JSON looks something like this:
```
// 20200423111323
// https://umgear.org/user_templates/metadata_example.json

{
  "title": {
    "value": "Human Fetal Cortex scRNAseq (Nowakowski et al. 2017 Science)"
  },
  "summary": {
    "value": "Deep single-cell RNA-seq was generated from fetal human cortex ranging in age from 11 to 37 gestational weeks. A total of 3.4k cells were selected for visualization based on published cell type clusters.\n\nMajor cell types:\nRG = radial glia\noRG = outer radial glia\nvRG = ventricular radial glia\ntRG = truncated radial glia\nIPC = intermediate progenitor cell\nnEN = newborn excitatory neuron\nEN = excitatory neuron \nMGE = medial ganglionic eminence\nnIN = newborn inhibitory neuron\nIN = inhibitory neuron\nAstrocyte\nMicroglia\nOPC = oligodendrocyte precursor cell\nOther"
  },
  "dataset_type": {
    "value": "single-cell-rnaseq"
  },
  "annotation_source": {
    "value": "Ensembl"
  },
  "annotation_release_number": {
    "value": 93
  },
  "geo_accession": {
    "value": null
  },
  "contact_email": {
    "value": "demo@email.com"
  },
  "contact_institute": {
    "value": "Institute for Genome Sciences"
  },
  "contact_name": {
    "value": "Joshua Orvis"
  },
  "sample_taxid": {
    "value": 9606
  },
  "sample_organism": {
    "value": "Homo sapiens"
  },
  "platform_id": {
    "value": null
  },
  "instrument_model": {
    "value": null
  },
  "library_selection": {
    "value": null
  },
  "library_source": {
    "value": null
  },
  "library_strategy": {
    "value": null
  },
  "pubmed_id": {
    "value": 29217575
  },
  "tags": {
    "value": null
  }
}
```

## 4. Convert the 3-tab format to H5AD (Optional)
In this step you will be taking the 3 individuals files created after download and converting them to H5AD file that will be processed for upload. Use the following command: 

```
sudo PATH=/usr/local/packages/python-3.5.2/bin:$PATH LD_LIBRARY_PATH=/usr/local/packages/python-3.5.2/lib:$LD_LIBRARY_PATH -u nemo_dmz /usr/local/packages/python-3.5.2/bin/python3 /local/projects-t3/NEMO/bin/cron/gEAR/bin/h5ad_convert_from_3tab.py --input_dir=<directory name> --file_prefix=<File Prefix> --output_file=<File Prefix>.h5ad
```
The script expects the following files to be present:

\<File Prefix\>_COLmeta.tab

\<File Prefix\>_DataMTX.tab

\<File Prefix\>_ROWmeta.tab

This step is not necessary unless you wish to have a local version of the H5AD file on hand or want to bundle H5AD in addition to the 3tab format

## 5. Upload/move files to NeMO Archive 
In this step you will upload/move the files to the NeMO Archive folder from where automated scripts will pick up the files and move them to NeMO Analytics. If you need to force a manual move you may follow the alternate instructions below.

Place the 3 tab files, H5AD (optional) and JSON files in incoming/brain/other/grant/\<GSEXXX\> directory. If bundling H5AD and the JSON file looks like "IDGSE######_EXPmeta.json" create a copy of the file with the name "IDGSE######.json".  The NeMO ingest scripts will not recognize the JSON has paired to the H5AD file if it has that extension, instead recognizing it part of the "TABcounts" (3tab) file bundle type instead.

NOTE: The following commands are recommended to be run as user "nemo_dmz" via a `sudo -u nemo_dmz` call.  This is to ensure output files are uniformly owned by the same user and escape potential permissions issues.

### Preprocess and validate 3tab/H5AD/JSON files

```
sudo PATH=/usr/local/packages/python-3.5.2/bin:$PATH LD_LIBRARY_PATH=/usr/local/packages/python-3.5.2/lib:$LD_LIBRARY_PATH -u nemo_dmz /usr/local/packages/python-3.5.2/bin/python3 /local/devel/sadkins/nemo_bin/preprocess_nemo_bundles.py -I <input_dir> -o <preprocess_output_file>
```
where `<input_dir>` is the full path to the input directory, and `<preprocess_output_file>` is where the output should be written.  

The <preprocess_output_file> will contain information for the files that passed QC-checks, and the files in the "incoming" directory will be moved to a directory in "processed" (replace "incoming" with "processed in your directory path to view them).  This file is passed as input into bundle_nemo_files.pl.  If any groups of files did not pass QC-checking the errors can be found in /local/projects-t3/NEMO/incoming/bundle_jobs/\<input_dir_name\>.qc.errors.txt

For more information about the QC preprocess step and a description of the output consult https://github.com/nemoarchive/analytics/blob/master/docs/automatic_ingest_process_flow.md

### Bundle the 3tab/JSON or H5AD/JSON file together:

```
sudo SGE_CELL=igs SGE_CLUSTER_NAME=igs SGE_ROOT=/usr/local/packages/sge-root PATH=/usr/local/packages/sge-root/bin/lx24-amd64:$PATH -u nemo_dmz /local/devel/sadkins/nemo_bin/bundle_nemo_files.pl -i <input_file>
```
where `<input_file>` will be the `<preprocess_output_file>` from the previous command.

This command will use "tar" to archive the 3-tab and JSON files (and/or H5AD and JSON files) into an area in the "release" public area under the filename "\<GSEXXX\>.h5ad.tar".  If the original file directory was in incoming/brain/other/grant/\<GSEXXX\> the bundle will be located in release/brain/other/grant/\<GSEXXX\>

For more information about the bundling process and a description of the output consult https://github.com/nemoarchive/analytics/blob/master/docs/automatic_ingest_process_flow.md

### Upload TABcounts bundle to cloud

While there are multiple ways to upload the bundled data to the cloud, the easiest way is probably passing an input directory to the script as an argument.

NOTE: If you elect to not run this command as user "nemo\_dmz" then you must be in the "nemo" usergroup to read the file being assigned to GOOGLE\_AUTHENTICATION\_CREDENTIALS environment variable, or else supply your own valid credentials file to the GOOGLE\_AUTHENTICATION\_CREDENTIALS variable

```
# Set some environment variables necessary for running the nemo_upload_crawler.py script.
source /local/projects-t3/NEMO/bin/cron/sourcefile
/usr/local/common/Python-3.7.2/bin/python3 /local/projects-t3/NEMO/bin/cron/analytics/cron_uploader/nemo_upload_crawler.py -id <input_dir> -ob <output_dir> -s /local/devel/sadkins/nemo_bin/get_sample_by_file/BICCN_Merged_2020Q1.xlsx
```

where `<input_dir>` is the directory where the H5AD bundle exists on the "release" directory and `<output_dir>` is the path where bundle files will be extracted to before being uploaded to the cloud.  For `<input_dir>` if the original file directory was in incoming/brain/other/grant/<GSEXXX> the bundle will be located in release/brain/other/grant/<GSEXXX>.  This script will convert the TABcounts (3tab) files into H5AD in the output directory and perform some validation checks before uploading to a bucket in the cloud.