To generate or format output for downstream metagenomic read classification databases, genome sequences are required by FlexTaxD. These sequences must be collected and stored under a single folder, and can be obtained either manually or through FlexTaxD.

# FlexTaxD database built using NCBI taxonomy
Genome sequences should have been downloaded prior to building the FlexTaxD database (Fdb), please see [Creating a FlexTaxD database](Creating-a-FlexTaxD-database) section Taxonomy from NCBI.

# FlexTaxD database built using GTDB
Genome sequences can be downloaded from the latest GTDB representative genome dataset within FlexTaxD:
```flextaxd-create --db gtdb.fbd --genomes_path genomes --download```

A specific GTDB representative genome dataset link can be provided by ```--rep_path```

# Automated download of missing genomes
FlexTaxD will identify the missing genomes (of the example database _francisellaceae_) and prompt for download and attempt to download these from NCBI.
```flextaxd-create --db francisellaceae.fdb --genomes_path genomes```
Please note that this operation is not optimal for download of many thousands of genomes.

# Obtaining list of missing genome accession numbers
FlexTaxD will identify the missing genomes (of the example database _francisellaceae_) and output the accession numbers of these into the file "FlexTaxD.missing", located within the temporary directory. Specify the ```--keep``` argument to keep this folder after execution:
```
flextaxd-create --db francisellaceae.fdb --genomes_path genomes --keep
wc -l tmp/FlexTaxD.missing
```
The list of missing accession numbers may be passed to other tools to download genome sequences, such NCBI datasets: https://www.ncbi.nlm.nih.gov/datasets/docs/v2/download-and-install/

# Manual translocation of genomes
Manually add files to the genomes folder. Make sure that their naming match the input files when creating the FlexTaxD database (Fdb). Example format:

Available from NCBI: ```GCA_123456789.fna.gz```

Custom genome assembly: ```my_local_assembly_file.fasta```

# Example using multiple strategies

