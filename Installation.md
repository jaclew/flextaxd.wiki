# Installation
FlexTaxD is available through Bioconda and is preferebly installed using Mamba (or Conda) in a new environment:
```
mamba create -c bioconda -n flextaxd flextaxd ncbi-genome-download
```

# Optional dependencies
## Visualisation
FlexTaxD requires the following libraries for database visualisation, available through conda:
```
> inquirer
> biopython
> matplotlib

mamba create -c bioconda -n flextaxd flextaxd ncbi-genome-download inquirer biopython matplotlib
```

## Downstream read classifiers
Optionally, a downstream read classifier is installed to enable FlexTaxD to compile ready-to-use databases. These are available through conda and can be installed in the FlexTaxD environment.
```
> Kraken2
> Krakenuniq
> Ganon
```
Please note that Kraken2 and Krakenuniq use different versions of a share codebase and thus can not be installed parallel to each other inside the environment.

Export formatted to other read classifiers and custom formatting are supported.

# Installation from source
FlexTaxD is coded in Python3 and can be installed from this repository:
```
git clone https://github.com/FOI-Bioinformatics/flextaxd
cd flextaxd
python setup.py install
```

Using Pip:
```
git clone https://github.com/FOI-Bioinformatics/flextaxd
pip install flextaxd/
```