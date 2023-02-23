# Obtaining input taxonomy
Taxonomy-files are required to create the FlexTaxD database (Fdb). These can be obtained from, e.g., NCBI and GTDB. Alternatively, find one of the test datasets using _Francisellaceae_ in the example_data folder.

## Taxonomy from NCBI
Obtain names.dmp and nodes.dmp files from NCBI: File taxdmp.zip at [ftp.ncbi.nih.gov/pub/taxonomy](https://ftp.ncbi.nih.gov/pub/taxonomy/)

```
wget https://ftp.ncbi.nih.gov/pub/taxonomy/taxdmp.zip
unzip taxdmp.zip names.dmp nodes.dmp
```

If downstream analysis include working with genome-sequences:

1. Obtain the mapping file between taxonomic IDs and genome accession IDs from NCBI: File nucbl_db.accession2taxid.gz or/and nucl_wgs.accession2taxid.gz, depending on which dataset will be used, at [ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/](https://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/)

```
wget https://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz
```

2. Download the genomes to be included, for example:
    - All bacteria (large dataset)
      - ```ncbi-genome-download bacteria -p 20 -r 50 -l complete,chromosome -F fasta -o genomes```
    - Selected bacteria
      - ```ncbi-genome-download bacteria -p 20 -r 50 -l complete,chromosome -F fasta -o genomes --genera "Streptomyces,Escherichia,Yersinia,Francisella" ```

Both steps 1 & 2 need to be completed for the genomes of interest because information from the accession2taxid is found within the fasta-headers of the genome files.

## Taxonomy from GTDB
Obtain taxonomy file for GTDB's "bac120" or "ar53" (webpage: [https://gtdb.ecogenomic.org/downloads](https://gtdb.ecogenomic.org/downloads), latest release: [https://data.gtdb.ecogenomic.org/releases/latest/](https://data.gtdb.ecogenomic.org/releases/latest/)) 
```
wget https://data.gtdb.ecogenomic.org/releases/latest/bac120_taxonomy.tsv.gz
gunzip bac120_taxonomy.tsv.gz
```

## Taxonomy from test files
Test files are located in the folder "example_data".
### FlexTaxD format
- ftd.tree2tax.tsv
- genomes_map.tsv

### CanSNPer format
- cansnp.tree2tax.txt
- genomes_map.tsv

### GTDB format (_francisellaceae_ extraction of GTDB bac120_taxonomy)
- gtdb.tsv

# Create a FlexTaxD database (Fdb)
## Using NCBI taxonomy
### With genomes (default usage: downstream analysis using genomes possible)
Make sure that all genomes of interest has been downloaded prior to building the Fdb. Information of the accession2taxid-file need to be matched with information in the genome fasta-files.
```
flextaxd --db francisellaceae.fdb --taxonomy_file nodes.dmp --taxonomy_type NCBI --genomeid2taxid nucl_gb.accession2taxid.gz --genomes_path genomes
```
### Without genomes (taxonomy only, no mapping between taxonomy and genome files possible)
```
flextaxd --db francisellaceae.fdb --taxonomy_file nodes.dmp --taxonomy_type NCBI
```

## Using GTDB taxonomy
```
flextaxd --db francisellaceae.fdb --taxonomy_file bac120_taxonomy.tsv --taxonomy_type GTDB
```

## Using test datasets taxonomy
### FlexTaxD format
```
flextaxd --db francisellaceae.fdb --taxonomy_file ftd.tree2tax.tsv --genomeid2taxid genomes_map.tsv
```

### CanSNPer format
```
flextaxd --db francisellaceae.fdb --taxonomy_file ftd.tree2tax.tsv --genomeid2taxid genomes_map.tsv --taxonomy_type CanSNPer
```
