# File formats

Listed here are the currently supported input/output formats. For example datasets, please see the [example data](https://github.com/jaclew/flextaxd/tree/master/example_data) folder.

### Supported input formats in version later than v0.4.2:
* NCBI
* TSV
* MP-style
  * GTDB
  * QIIME
  * CanSNPer
  * SILVA-like (SILVA with custom column)

### Supported database build programs (can be compiled by FlexTaxD)
* Kraken2
* Krakenuniq
* Ganon

### Supported database input formatting (manual compilation required)
* Kraken2
* Krakenuniq
* Ganon
* Centrifuge
* Bracken

# Format specifications

## FlexTaxD standard TSV format (ftd)
The file contains 2 mandatory columns (parent and child) and one optional column (rank), separated by tab. The first line is a header-line that identifies the columns (parent, child [,rank]). The rows describe parent-child relations of the taxonomic tree. An example is shown below, including the optional 3:rd rank-column.
```
parent             child             rank
F.tul.             F.tul.tul.        subspecies
F.tul.             F.tul.hol.        subspecies
F.tul.hol.         B.4               subsubspecies
F.tul.hol.         B.6               subsubspecies
```
![file_formats](https://user-images.githubusercontent.com/42406523/222363044-4349f7d2-7cb0-4db1-831c-885d88ad5475.png)


**Figure 1:** An illustration of the tree constructed from the ftd example taxonomy above.

## Genome annotation file
The genome annotation file contains two columns, separated by tab, the first specifying the genome sequence file (e.g., an accession number or name of custom genome) without extension and the second specifying the genome_id (e.g., B.4). This file is input paired with the ftd-format and the MPI-formats listed below that lack genome sequence information.
```
GCF_123456789.1    B.4
GCF_987654321.1    B.6
```
### MPI-formats
## GTDB
GTDB-formatted input files contain two columns that are tab-separated, genome identifier and taxonomy. The taxonomy subcolumn is comma-separated, indicating taxonomic level before double-underscores. FlextaxD allows one additional level of annotation for QIIME-formatted files using "x__". For example, x__subspecies, shown in the second row below:
```
GCF_00005111.1    d__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis
GCF_00005211.1    d__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis;x__Francisella_tularensis_tularensis
```

## CanSNPer
The CanSNPer format separates row entries by tab or semi-colon and is paired with the genome-annotation file shown above to locate genomes.
```
F.tul.;F.tul.tul.
F.tul.;F.tul.hol.;B.4
F.tul.;F.tul.hol.;B.6
```

## SILVA
FlexTaxD supports a SILVA-like format, that separates taxonomy and genome identifier by semi-colon. In FlexTaxD, the genome identifier (the last element) subcolumn is tab-separated as (1) taxonomic identifier, (2) rank, (3) [optional] taxonomic level.
```
Bacteria;Proteobacteria;Gammaproteobacteria;Francisellales;Francisellaceae;Francisella;\t26657\tgenus\t132
```

## Greengenes (Will be supported from version 0.4.4)
```
160827    \tk__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Legionellales;f__Francisellaceae;g__Francisella;
535071    \tk__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Legionellales;f__Francisellaceae;g__Francisella;s__cantonensis; 
```

### NCBI-format
Format specifications are available at NCBI: https://www.ncbi.nlm.nih.gov/taxonomy
This format is tab-separated with row entries separated by tab-bar-tab and has with 3 core columns:
```
cellular organism    |    root                |    no rank
Bacteria             |    cellular organism   |    kingdom
Archaea              |    cellular organism   |    kingdom
```

### Output formats
* TSV - TAB delimited
* NCBI formatted (first three columns)
    * Adjusted NCBI format for downstream use (e.g., Kraken2, Centrifuge etc) contain additional columns