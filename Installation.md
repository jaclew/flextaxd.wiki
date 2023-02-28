# Installation
FlexTaxD is available through Bioconda and is preferebly installed using Mamba (or Conda) in a new environment:
```
mamba create -c bioconda -n flextaxd flextaxd ncbi-genome-download inquirer biopython matplotlib
```

# Downstream read classifiers
Optionally, a downstream read classifier is installed to enable FlexTaxD to compile ready-to-use databases. These are available through Bioconda and can be installed in the FlexTaxD environment.
```
>Kraken2
>Krakenuniq
>Ganon
```
Please note that Kraken2 and Krakenuniq use different versions of a share codebase and thus can not be installed parallel to each other inside the environment.

Export formatted to other read classifiers and custom formatting are supported.
