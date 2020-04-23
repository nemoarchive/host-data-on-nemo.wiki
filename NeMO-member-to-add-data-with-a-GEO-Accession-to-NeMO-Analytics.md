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