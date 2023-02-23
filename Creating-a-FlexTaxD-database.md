# Obtaining taxonomy
Taxonomy-files are required to create the FlexTaxD database (Fdb). These can be obtained from, e.g., NCBI and GTDB. Alternatively, find one of the test datasets using _Francisellaceae_ in the example_data folder.

## Taxonomy from NCBI
Obtain names.dmp and nodes.dmp files from NCBI: File taxdmp.zip at [ftp.ncbi.nih.gov/pub/taxonomy](https://ftp.ncbi.nih.gov/pub/taxonomy/)

```
wget https://ftp.ncbi.nih.gov/pub/taxonomy/taxdmp.zip
unzip taxdmp.zip names.dmp nodes.dmp
```

If downstream analysis include working with genome-sequences, obtain the mapping file between taxonomic IDs and genome accession IDs from NCBI: File nucbl_db.accession2taxid.gz or/and nucl_wgs.accession2taxid.gz, depending on what dataset will be used, at [ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/](https://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/)

```
wget https://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz
```

## Taxonomy from GTDB
Obtain taxonomy file for GTDB's "bac120" or "ar53" (webpage: [https://gtdb.ecogenomic.org/downloads](https://gtdb.ecogenomic.org/downloads), latest release: [https://data.gtdb.ecogenomic.org/releases/latest/](https://data.gtdb.ecogenomic.org/releases/latest/)) 
```
wget https://data.gtdb.ecogenomic.org/releases/latest/bac120_taxonomy.tsv.gz
gunzip bac120_taxonomy.tsv.gz
```

## Taxonomy from test files
FlexTaxD format
- ftd.tree2tax.tsv
- genomes_map.tsv

CanSNPer format
- cansnp.tree2tax.txt
- genomes_map.tsv

GTDB format (_francisellaceae_ extraction of GTDB bac120_taxonomy)
- gtdb.tsv

# Create a FlexTaxD database (Fdb) using test datasets (_Francisellaceae_)

``
flextaxd --db francisellaceae.fdb --taxonomy_file ftd.tree2tax.tsv --genomeid2taxid genomes_map.tsv
``

# Create a FlexTaxD database (Fdb) using NCBI taxonomy
`flextaxd --db `

# Create a FlexTaxD database (Fdb) using GTDB taxonomy