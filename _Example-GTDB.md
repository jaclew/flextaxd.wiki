# Example: GTDB
In this example, taxonomy and genomes will be obtained from GTDB. After creating the FlexTaxD database (Fdb), the _tularensis_ species is expanded with custom taxonomy (using the [_tularensis_ example dataset](https://github.com/jaclew/flextaxd/tree/master/example_data))

Create environment using mamba (or conda) and install FlexTaxD with dependencies for visualisation and compilation of Kraken2 database:

```
mamba create -n flextaxd_example flextaxd ncbi-datasets-cli inquirer biopython matplotlib kraken2
conda activate flextaxd_example
```

Obtain input taxonomy-files and modification-taxonomy-files:

```
# GTDB files
wget https://data.gtdb.ecogenomic.org/releases/latest/bac120_taxonomy.tsv.gz
gunzip bac120_taxonomy.tsv.gz

# tularensis modification files
wget https://github.com/jaclew/flextaxd/raw/master/example_data/tularensis/ftd.tree2tax.tul.tsv
wget https://github.com/jaclew/flextaxd/raw/master/example_data/tularensis/genomes_map.tul.tsv
```