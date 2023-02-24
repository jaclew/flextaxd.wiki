# Genome sequences
To generate or format output for downstream metagenomic read classification databases, genome sequences are required by FlexTaxD. These sequences must be collected and stored under a single folder, and can be obtained either manually or through FlexTaxD.

# FlexTaxD database built using NCBI taxonomy
Genome sequences should have been downloaded prior to building the FlexTaxD database (Fdb), please see [Creating a FlexTaxD database](Creating-a-FlexTaxD-database) section Taxonomy from NCBI.

# FlexTaxD database built using GTDB
Genome sequences can be downloaded from the latest GTDB representative genome dataset within FlexTaxD:
```flextaxd-create --db gtdb.fbd --genomes_path genomes --download```

A specific GTDB representative genome dataset link can be provided by ```--rep_path```

# Automated download of missing genomes
FlexTaxD will identify the missing genomes, rompt for download, and attempt to download these from NCBI. Optionally, the number of download-processes to execute in parallel can be specified.
```flextaxd-create --db francisellaceae.fdb --genomes_path genomes [--processes <num>]```
Please be wary that this operation is not optimal for download of many thousands of genomes.

# Obtaining list of missing genome accession numbers
FlexTaxD will identify the missing genomes (of the example database _francisellaceae_) and output the accession numbers of these into the file "FlexTaxD.missing", located within the temporary directory. Specify the ```--keep``` argument to keep this folder after execution:
```
flextaxd-create --db francisellaceae.fdb --genomes_path genomes --keep
wc -l tmp/FlexTaxD.missing
```
The list of missing accession numbers may be passed to other tools to download genome sequences, such NCBI datasets: https://www.ncbi.nlm.nih.gov/datasets/docs/v2/download-and-install/

# Manual addition of genomes
Manually add files to the genomes folder. Make sure that their naming match the input files when creating the FlexTaxD database (Fdb). Example format:

Available from NCBI: ```GCA_123456789.fna.gz```

Custom genome assembly: ```my_local_assembly_file.fasta```

# Example using multiple strategies
Scenario: GTDB was used to create a general database, containing genomes at species level. Some species was expanded with custom taxonomy, increasing the resolution to sub-species level. The corresponding FlexTaxD database needs the genomes for the GTDB representative species genome-set to be downloaded in addition to the custom genomes.

Genomes for GTDB representative species can be downloaded through FlexTaxD:
```flextaxd-create --db gtdb.fbd --genomes_path genomes --download```
Alternatively, it can be downloaded and extracted manually:
```
wget https://data.gtdb.ecogenomic.org/releases/latest/genomic_files_reps/gtdb_genomes_reps.tar.gz
tar -zxf gtdb_genomes_reps*.tar.gz
mkdir genomes
find gtdb_genomes_reps* -name "*fna.gz" -exec mv {} genomes/ \;
```
**Short note on databases built using GTDB taxonomy:** Make sure the database has been purged for entries that are not part of the representative genomes dataset. The GTDB taxonomy file includes taxonomy for the complete dataset, of which the representative genomes dataset constitutes roughly 20%. This operation can be performed by executing ```flextaxd --db gtdb.fdb --purge_database genomes --purge_database_force```

The remaining genomes can be downloaded automatically through FlexTaxD after prompt:
```flextaxd-create --db gtdb.fbd --genomes_path genomes```
> usr@serv:~$ flextaxd-create --db gtdb.fbd --genomes_path genomes\
There is a discrepancy of genomes found in the database and the specified genome-folder, 62291 genomes were found and 189 genomes are missing.\
You may want to purge your database from missing genomes using "flextaxd --purge_database"\
Do you want to download these genomes from NCBI? (y)es, (n)o, (c)ancel:

In the above example, 62291 genomes were downloaded from the GTDB representative genome dataset and the custom addition comprised 189 genomes.

