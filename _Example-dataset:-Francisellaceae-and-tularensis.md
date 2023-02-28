# Example dataset: _Francisellaceae_ and _tularensis_
In this example, the [_Francisellaceae_ example dataset](/jaclew/flextaxd/tree/master/example_data) (taxonomy: ftd.tree2tax.tsv and genome-map: genomes_map.tsv) will be used to create a new FlexTaxD database (Fdb). The Fdb will be modified to expand taxonomy for _tularensis_ species using _tularensis_ dataset (taxonomy: ftd.tree2tax.tul.tsv and genome-map: genomes_map.tul.tsv). The Fdb will be visualised before and after the modification.

Create environment using mamba (or conda) and install FlexTaxD with dependencies for visualisation and compilation of Kraken2 database
```
mamba create -n flextaxd_example flextaxd ncbi-genome-download inquirer biopython matplotlib kraken2
conda activate flextaxd_example
```

Obtain example dataset files
```
wget https://github.com/jaclew/flextaxd/raw/master/example_data/ftd.tree2tax.tsv
wget https://github.com/jaclew/flextaxd/raw/master/example_data/genomes_map.tsv
wget https://github.com/jaclew/flextaxd/raw/master/example_data/tularensis/ftd.tree2tax.tul.tsv
wget https://github.com/jaclew/flextaxd/raw/master/example_data/tularensis/genomes_map.tul.tsv
```
Create the Fdb:
```
flextaxd --db francisellaceae.fdb --taxonomy_file ftd.tree2tax.tsv --genomeid2taxid genomes_map.tsv
```
Visualise the Fdb:
```
flextaxd --db francisellaceae.fdb --vis_type tree --vis_node root --vis_depth 0 --vis_label_size 7
```
![francisellaceae](https://user-images.githubusercontent.com/42406523/221895087-cfa1756d-2220-407d-a9a1-a46f3066b8f3.png)
**Figure 1:** The _Francisellaceae_ database with _tularensis_ species marked by a red box.

Modifying the Fdb, expanding _tularensis_ taxonomy by replacing _tularensis_-node:
```
# First, a copy is made to preserve the original non-modified Fdb
cp francisellaceae.fdb francisellaceae_tul.fdb

# Before proceeding, must ensure that the root-name in "ftd.tree2tax.tul.tsv" matches the node-name in the Fdb.
# It can be done either by changing the root-name in "ftd.tree2tax.tul.tsv" (replace "Francisella tularensis" by "Francisellaceae_Francisella_tularensis_GCF_000008985.1"):
nano ftd.tree2tax.tul.tsv

>child   parent
>Francisellaceae_Francisella_tularensis_GCF_016604535.1  Francisella tularensis
>Francisellaceae_Francisella_tularensis_GCF_000742085.1  tul1
>tul1    Francisella tularensis
>Francisellaceae_Francisella_tularensis_GCF_001870885.1  tul2
>tul2    tul1
>Francisellaceae_Francisella_tularensis_GCF_001044315.2  tul3
>tul3    tul2
>Francisellaceae_Francisella_tularensis_GCF_002952075.1  tul5
>tul5    tul4
>tul4    tul3
>Francisellaceae_Francisella_tularensis_GCF_000014645.1  tul5
>Francisellaceae_Francisella_tularensis_GCF_001865695.1  tul6
>tul6    tul4
>Francisellaceae_Francisella_tularensis_GCF_000833355.1  tul7
>tul7    tul6
>Francisellaceae_Francisella_tularensis_GCF_000195535.1  tul7

# Change on first and third rows, second column: "Francisella tularensis" to "Francisellaceae_Francisella_tularensis_GCF_000008985.1"
head ftd.tree2tax.tul.tsv -n5

>child   parent
>Francisellaceae_Francisella_tularensis_GCF_016604535.1  Francisellaceae_Francisella_tularensis_GCF_000008985.1
>Francisellaceae_Francisella_tularensis_GCF_000742085.1  tul1
>tul1    Francisellaceae_Francisella_tularensis_GCF_000008985.1
>Francisellaceae_Francisella_tularensis_GCF_001870885.1  tul2


flextaxd --db francisellaceae_tul.fdb --mod_file ftd.tree2tax.tul.tsv --genomeid2taxid genomes_map.tul.tsv --parent Francisellaceae_Francisella_tularensis_GCF_000008985.1 --replace
```
Visualise the Fdb:
```
flextaxd --db francisellaceae_tul.fdb --vis_type tree --vis_node root --vis_depth 0 --vis_label_size 7
```