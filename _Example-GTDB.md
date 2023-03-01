# Example: GTDB
In this example, taxonomy and genomes will be obtained from GTDB to create the FlexTaxD database (Fdb). After the Fdb is built, FlexTaxD is used to compile the Fdb to Kraken2.

**Create environment using mamba (or conda) and install FlexTaxD with dependencies for visualisation and compilation of Kraken2 database:**

```
mamba create -n flextaxd_example flextaxd ncbi-datasets-cli inquirer biopython matplotlib kraken2
conda activate flextaxd_example
```

**Obtain input taxonomy-files from GTDB:**
```
wget https://data.gtdb.ecogenomic.org/releases/latest/bac120_taxonomy.tsv.gz
gunzip bac120_taxonomy.tsv.gz
```

**Create the Fdb:**
```
flextaxd --db gtdb.fdb --taxonomy_file bac120_taxonomy.tsv --taxonomy_type GTDB
```

**Downloading genomes (GTDB representative genomes):**
```
flextaxd-create --db gtdb.fdb --genomes_path genomes --download
```

**Because the GTDB taxonomy-table include all GTDB datasets in addition to the representative genomes, a purge of genomes is required:**
```
flextaxd --db gtdb.fdb --purge_database genomes --purge_database_force
```
The argument `--purge_database` traverses the directory of genome-files and removes nodes in the Fdb that do not have a genome. Because GTDB have leaf-nodes with multiple genomes, the representative-genome and sister-genomes, the sister-genomes have no distinct nodes. Thus, the argument `--purge_database_force` is applied to remove these genomes from the leaf-nodes, leaving only the representative genome.

**Building the Kraken2 database:**
```
flextaxd-create --db gtdb.fdb --genomes_path genomes --dbprogram kraken2 --create_db --db_name kraken2.gtdb_bac120 --processes 20
```

## Optional: Expansion of _tularensis_ group