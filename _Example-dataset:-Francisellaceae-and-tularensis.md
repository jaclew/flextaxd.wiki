# Example dataset: _Francisellaceae_ and _tularensis_
In this example, the [_Francisellaceae_ example dataset](/jaclew/flextaxd/tree/master/example_data) (taxonomy: ftd.tree2tax.tsv and genome-map: genomes_map.tsv) will be used to create a new FlexTaxD database (Fdb). The Fdb will be modified to expand taxonomy for _tularensis_ species using _tularensis_ dataset (taxonomy: ftd.tree2tax.tul.tsv and genome-map: genomes_map.tul.tsv). The Fdb will be visualised before and after the modification.

Create environment and installfor FlexTaxD with dependencies for visualisation and compilation of Kraken2 database
```
mamba create -c bioconda -n flextaxd flextaxd ncbi-genome-download inquirer biopython matplotlib
```

Obtain example dataset files
```
wget https://github.com/jaclew/flextaxd/raw/master/example_data/cansnp.tree2tax.txt
wget https://github.com/jaclew/flextaxd/raw/master/example_data/genomes_map.tsv
wget https://github.com/jaclew/flextaxd/raw/master/example_data/tularensis
```
Create the Fdb:
```
flextaxd --db francisellaceae.fdb --taxonomy_file ftd.tree2tax.tsv --genomeid2taxid genomes_map.tsv
```
Visualise the Fdb:
```
flextaxd --db gtdb.fdb --vis_type --vis_node root --vis_depth 0
```
