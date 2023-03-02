# File formats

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

### Supported database input formatting (manual compilation)
* Kraken2
* Krakenuniq
* Ganon
* Centrifuge
* Bracken

# Format specifications

## FlexTaxD standard TSV format (ftd, tab delimited)
The file contains 2 mandatory columns (parent and child) and one optional column (rank). The first line is a header-line that identifies the columns (parent, child [,rank]). The rows describe parent-child relations of the taxonomic tree. An example is shown below, including the optional 3:rd rank-column.
```
parent                             child                                     rank
Francisella tularensis             Francisella tularensis tularensis         subspecies
Francisella tularensis tularensis  B.6                                       subsubspecies
Francisella tularensis tularensis  B.4                                       subsubspecies
Francisella tularensis             Francisella tularensis holarctica         subspecies
```
![file_formats](https://user-images.githubusercontent.com/42406523/222361294-11380790-e59d-449a-b1a4-731876972c07.png)
**Figure 1:** Illustration of tree constructed using above example.

The genome annotation file will then contain the genome_id to taxonomy(node) name as annotation. The genome id has to match the names of the genomes in the genomes_path. In particular if with use of the create_kraken_database subscript. If the genome is already annotated, the annotation will be updated.
```
GCF_00005111.1    \tFrancisella tularensis tularensis
GCF_00005211.1    \tFrancisella tularensis tularensis
```
## MP-style
MP-style - Multiple Parent style or Greengenes-style
- Full taxonomy for every node (multiple parents)
- All taxonomy strings are strictly 7 (plus one) level and prefixed
[(Domain/Kingdom),Phylum,Class,Order,Family,Genus,Xlevel]

### GTDB
FlextaxD allows one additional level of annotation for QIIME formatted files using "x__"  x__subspecies for example se second row below
If further specifications are required use some other custom format (Tab delimeted or NCBI).
Observer that the genome is separated from the "tree" by tab
```
GCF_00005111.1    \td__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis
GCF_00005211.1    \td__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis;x__Francisella_tularensis_tularensis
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

### CanSNPer
This format is similar to MPI-style but only requires one line per new node, the tree can then be annotated with a Genome annotation file (see below) also handle tab separated trees (instead of ";" )
```
A
A;A2
A;A2;A3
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