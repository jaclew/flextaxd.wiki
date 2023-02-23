# Introduction
Manage taxonomic databases easily with FlexTaxD, your swiss army-knife for taxonomic databases. Different formatting practices across current taxonomic databases such as NCBI and GTDB make it difficult to incorporate information from multiple databases. Incorporating custom taxonomies and datasets is also a time-consuming process that requires expertise. Additionally, downstream analysis software for tasks such as metagenomic read classification requires data to be structured in unique ways. With FlexTaxD, you can import taxonomic information from various sources to create a FlexTaxD-database (Fdb). The Fdb allows for merging of taxonomy from different sources and importing of custom taxonomy. At any point, the taxonomy present in the Fdb can be visualized as a tree. Once the taxonomic Fdb is complete, FlexTaxD can compile the Fdb into a metagenomic read classification database (Kraken2, Krakenuniq, Ganon) or output it formatted according to various metagenomic read classification software (Kraken2, Krakenuniq, Ganon, Centrifugre, Bracken).

Detailed pages for each description below are listed in the menu to the right.

# Workflow
FlexTaxD includes two major commands, `flextaxd` and `flextaxd-create`, that are modular and may be called multiple times during the workflow. The commands are used to import external taxonomy, create the FlexTaxD-database, modify taxonomy, import additional external or custom taxonomy, visualizing taxonomy, downloading genomes, and compiling or structuring output for downstream metagenomic read classification databases.

# FlexTaxD file-structure
The core file structure of a FlexTaxD directory include
* Taxonomic file(s) to create the FlexTaxD database (Fdb)
  * [additional taxonomic file(s) to modify the Fdb]
* The Fdb
* [A directory of genome files]
* A temporary directory for intermediate files (optionally kept after execution finish)

# Importing taxonomy
The following formats and files for taxonomy are supported by FlexTaxD:
* NCBI
  * names.dmp
  * nodes.dmp
  * [*_accession2taxid]
* GTDB
  * *_taxonomy.tsv
* FlexTaxD-formatted
  * tree2tax.tsv
  * genome2tax.tsv
* CanSNPer
  * tree2tax.txt
  * genome2tax.tsv

Please see page "File formats" for details on file formats.

# Importing genomes
To create or format output for downstream metagenomic read classification databases FlexTaxD requires genome sequences. These genome sequences should be located under one folder. The genome sequences can be obtained by either of the following:
* Populating the folder manually or by external software
  * Downloading and unpacking genome sets from NCBI
  * Downloading and unpacking genome sets from GTDB representative genomes tarball
  * Custom genome files
* Letting FlexTaxD download the genomes
  * Using the `ncbi-genome-download` tool
  * From the GTDB representative genome tarball

# Exporing the FlexTaxD database
The FlexTaxD database (Fdb) can be compiled into a downstream metagenomic read classification tool using the `flextaxd-create` command supplied with `--create_db` and `--dbprogram` arguments. Optionally, structured files can be exported (for manual import to, i.e., downstream software) by invoking the `flextaxd` command supplied with `--outdir`, `--dump`, and optionally `--dbprogram` arguments. Additional formatting options exist, see `flextaxd --help`
