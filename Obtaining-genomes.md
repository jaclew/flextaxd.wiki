To generate or format output for downstream metagenomic read classification databases, genome sequences are required by FlexTaxD. These sequences must be collected and stored under a single folder, and can be obtained either manually or through FlexTaxD.

Information about present genome sequences are provided by the following argument (using the _Francisellaceae_ example data):

```flextaxd-create --db francisellaceae.fdb --genomes_path genomes```

If no genomes were downloaded and the directory was not created, FlexTaxD will prompt to create the directory and ask for download of missing genomes. If accepted by the user, ncbi-genome-downloads will be executed within FlexTaxD to download the missing genomes. Please note that this is a slow operation for many genomes.

To download these genomes manually, invoke the ```--keep``` argument to ```flextaxd-create``` to obtain a list of missing accession IDs:

```
flextaxd-create --db francisellaceae.fdb --genomes_path genomes --keep
wc -l tmp/FlexTaxD.missing
```

