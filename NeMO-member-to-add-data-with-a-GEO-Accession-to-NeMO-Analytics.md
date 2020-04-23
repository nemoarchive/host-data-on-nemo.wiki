This vignette walks you through the process of downloading a dataset using a GEO ID either from recount or GEO and creating a format that can be imported into NeMO Analytics. This vignette is written with the perspective of a member of NeMO Team. This vignette requires the following high-level steps:

1. Download data from recount/GEO
2. Create 3-tab file with experimental metadata, column metadata, and expression matrix
3. Create gEAR properties file
4. Convert the 3-tab format to H5AD
5. Convert gEAR properties file to JSON
6. Upload/move files to NeMO Archive 

## 1. Download the dataset
* Modify and run the following R script either at the command line or through R Studio to download data. First, check to see if the data is available at recount and use the recount code, else use the code specific for GEO
### 1.a Download data from recount
Search for the data on this website: https://jhubiostatistics.shinyapps.io/recount/ using the Genbank Project ID (SRPXXXXXX) or EBI ID (ERPXXXXXX). If this data is available then use the following code to download the data:

`
project_info <- abstract_search('GSE61491')
 download_study(project_info$project)  

## Load the data
 load(file.path(project_info$project, 'rse_gene.Rdata'))
  browse_study(project_info$project)

rse <- scale_counts(rse_gene)  
colData(rse)$group <- sample_info$group 
colData(rse)$gene_target <- sample_info$gene_target 
` 

### 1.b Download data from GEO
If the data is not available at GEO then download the data from GEO using the script below. Please modify it as needed. At the end of running this script
`
#GSE123021
#GSE69952
#GSE56899
##https://www.bioconductor.org/packages/release/bioc/vignettes/recount/inst/doc/recount-quickstart.html
library(BiocManager)
BiocManager::install("GEOquery")
library(GEOquery)
library("biomaRt")

#######

#######
project_info <- abstract_search('GSE123021')
if (nrow(file)!=0) {
  
  # Retrieve the expression matrix
  data <- getGEO('GSE69952',GSEMatrix=TRUE)
  
  # Retrieve the column metadata
  meta=pData(phenoData(data[[1]]))
  obs=meta[c(17,42:43)]
  names(obs)=c("observations","time","group")
  obs$type=paste(obs$group,obs$time,sep="_")
  obs$replicate <- ave( 1:nrow(obs), obs$group,obs$type, factor( obs$type), FUN=function(x) 1:length(x) )
  
  # Write the observations file to the file system
  write.table(obs,file="~/Desktop/IDgse123021_COLmeta.tab",sep="\t",row.names=F,quote=F)
  
  # Download the supplementary files
  sfiles = getGEOSuppFiles('GSE69952',fetch_files=T)
  
 
  # Read the FPKM values from the supplementary files and write the expression matrix  
  count=read.csv("~/Desktop/GSE69952/GSE69952_fpkm-matrix.csv",header=T,check.names=F)
  names(count)[1]="observations"
  write.table(count,file="~/Desktop/IDgse123021_DataMTX.txt",sep="\t",quote=F,row.names=F)
  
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
  genes.ann=merge(ensembl,genes,by.x="Gene.stable.ID",by.y="ensembl_ID")
  names(genes.ann)=c("ensembl_ID","gene_symbol")
  
  # Write the row metadata to the file
  write.table(genes.ann,file="IDgse123021_ROWmeta.tab",sep="\t",quote=F,row.names=F)
  
}
`

`


## 5. Convert gEAR properties file to JSON
gEAR requires that the dataset has some required properties in a JSON format. This step converts the tab named _metadata_ in the Excel file to a JSON file and converts the values from the first two columns with the names _filed_ and _value_. 

An example of the Excel file with the properties can be found here: https://umgear.org/user_templates/metadata_template.xlsx 

From Unix command line execute the following command:
`

convert_excel_metadata_to_json.py -i <Excel filename> -o <Output file name>
`

Please verify that your JSON looks something like this:
`
`