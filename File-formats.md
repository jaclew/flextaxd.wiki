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

## FlexTaxD standard TSV format (ftd, tab delimited)
The file contains 2 mandatory columns (parent and child) and one optional column (rank). The first line is a header-line that identifies the columns (parent, child [,rank]). The rows describe parent-child relations of the taxonomic tree. An example is shown below, including the optional 3:rd rank-column.
```
parent             child             rank
F.tul.             F.tul.tul.        subspecies
F.tul.             F.tul.hol.        subspecies
F.tul.hol.         B.6               subsubspecies
F.tul.hol.         B.4               subsubspecies
```
![file_formats](https://user-images.githubusercontent.com/42406523/222363044-4349f7d2-7cb0-4db1-831c-885d88ad5475.png)


**Figure 1:** Illustration of tree constructed using above example.

## Genome annotation file
The genome annotation file contains two columns, the first specifying the genome sequence file (e.g., an accession number) without extension and the second specifying the genome_id (e.g., B.6).
```
GCF_123456789.1    \tB.6
GCF_987654321.1    \tB.4
```
## GTDB
GTDB-formatted input files contain two columns that are tab-separated, genome identifier and taxonomy. The taxonomy-column is comma-separated, indicating taxonomic level before double-underscores. FlextaxD allows one additional level of annotation for QIIME-formatted files using "x__". For example, x__subspecies, shown in the second row below:
```
GCF_00005111.1    d__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis
GCF_00005211.1    d__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis;x__Francisella_tularensis_tularensis
```

### CanSNPer
The CanSNPer format requires one line per new node and is paired with the genome-annotation file shown above to locate genomes. This format separates row entries by tab or semi-colon.
```
A
A;A2
A;A2;A3
```

### Greengenes (Will be supported from version 0.4.4)
```
160827    \tk__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Legionellales;f__Francisellaceae;g__Francisella;
535071    \tk__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Legionellales;f__Francisellaceae;g__Francisella;s__cantonensis; 
```

### SILVA
```
Bacteria;Proteobacteria;Gammaproteobacteria;Francisellales;Francisellaceae;Francisella;\t26657\tgenus\t132
```



## NCBI
See format specifications at NCBI https://www.ncbi.nlm.nih.gov/taxonomy

```
cellular organism    \t|    \troot       \t|    \tno rank
Bacteria    \t|    \tcellular organism   \t|    \tkingdom
Archaea    \t|    \tcellular organism    \t|    \tkingdom
```


# Genome2taxid annotation format
Each GCF or local genome filename annotated a taxonomy node separated by tab (\t)
```
GCF_000001405.39    \tHomo sapiens
GCF_000002315.6     \tGallus gallus
Customgenomename.fasta    \tA3
```

# Output formats
* TSV - TAB delimited
* NCBI formatted (first three columns)
    * Adjusted NCBI format for downstream use (Kraken2, Centrifuge etc) contains additional columns