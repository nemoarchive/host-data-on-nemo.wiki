The NeMO Analytics website is able to host a wide variety of data types, including bulk RNAseq, single-cell transcriptomic and epigenetic data. In order to properly display your data within NeMO Analytics, we request defined formats and metadata to expedite the process. 

**Metadata**

All datasets should have companion metadata that describes the dataset and the authors of that data. You can download and fill out [this form](https://docs.google.com/spreadsheets/d/1s7ZJaC9kYyyDnkYShRImmFXV11yxAO70mCV2ZhD1OvM/edit?usp=sharing) and we will use the information for bundling data and annotating datasets on NeMO analytics. Additional information might be needed if you want to tailor your bdbag to your needs, or make specialized displays on NeMO Analytics. 

**Bulk RNAseq or microarray**

We would prefer normalized data in a simple tabular format, where columns are samples and rows are genes. To display data on NeMO Analytics, we reference genes by Ensembl ID, so please set row names as Ensembl ID and indicate which Ensembl build you are using in your metadata. If you would also like to include alternative gene symbols, provide a separate tabular file that lists corresponding Ensembl ID to your gene annotation. 

**Single Cell Data**

We accept single cell data in either H5 format (anndata object) or as a collection of three files containing gene information, cell information and data respectively. 

*Three file format:*

Typically MTX format from cell ranger, otherwise the user can provide tab delimited files - one for gene names (ensembl gene symbol), one for cell names, and lastly a count matrix. The file listing cell names can have additional cell metadata if you wish (tSNE coordinates, cell cluster information, cell type identifications etc.) 

*H5 (anndata):* 

The NeMO Analytics site actually runs Scanpy in python to analyze single cell data, so ultimately single cell data is stored as a h5 file / anndata object. If you are able to upload a h5 file, it can be directly added and used natively. Under the code portion of this github repository, you can find some example scripts of converting various datatypes to h5, usually bringing that data into python and finalizing the data with Scanpy. We still need to keep track of ensembl gene names, so the .var slot of the anndata object should have the gene symbol as a single column and the ensembl id as the index (rowname).

In addition, if you would like to present tSNE coordinates, please add them as a column to the .obs slot and name them as 'tSNE_1' and 'tSNE_2'. If you performed uMAP plotting, please just list coordinates under tSNE_1 and tSNE_2 for now, we will add uMAP in the future. 

**Epigenetic data**

If you would like to display epigenetic data, such as ATAC or DNA methylation in a browser-like display, NeMO Analytics works with [EpiViz](https://epiviz.github.io/) to rapidly and dynamically display epigenetic data. We require that data is formatted into bigwig files, and there are a few example scripts in the code section to help you convert various data formats into bigwigs. If you have defined cell types or clusters, consider creating individual bigwig files per cluster/type. These individual cluster/types can be viewed alongside each other for easy comparison. 


