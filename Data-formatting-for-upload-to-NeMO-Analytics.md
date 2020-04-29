The NeMO Analytics website is able to host a wide variety of data types, including bulk RNAseq, single-cell transcriptomic and epigenetic data. In order to properly display your data within NeMO Analytics, we request defined formats and metadata to expedite the process. 

**metadata**

All datasets should have companion metadata that describes the dataset and the authors of that data. You can download and fill out [this form](https://docs.google.com/spreadsheets/d/1s7ZJaC9kYyyDnkYShRImmFXV11yxAO70mCV2ZhD1OvM/edit?usp=sharing) and we will use the information for bundling data and annotating datasets on NeMO analytics. Additional information might be needed if you want to tailor your bdbag to your needs, or make specialized displays on NeMO Analytics. 

**Bulk RNAseq or microarray**

We would prefer normalized data in a simple tabular format, where columns are samples and rows are genes. To display data on NeMO Analytics, we reference genes by Ensembl ID, so please set row names as Ensembl ID and indicate which Ensembl build you are using in your metadata. If you would also like to include alternative gene symbols, provide a separate tabular file that lists corresponding Ensembl ID to your gene annotation. 

**Single Cell Data**

We accept single cell data in either H5 format (anndata object) or as a collection of three files containing gene information, cell information and data respectively. 

Three file format:

Typically MTX format from cell ranger, otherwise csv files... 

H5 - 

If working in R and using Seurat, 


bigwig

link to epiviz instructions

link to nemo analytics manual 

