**Install PANGO**

https://cov-lineages.org/resources/pangolin/installation.html

```
mamba install -c bioconda -c conda-forge -c defaults pangolin
```

The main reference is `EPI_ISL_402124`. The lineages are defined by mutation points (instead of reference strains?). Ah, mafft is taking forever.

Download new sequences (fasta/json?) and classify.

```
# Run
pangolin gisaid_Nov16_25.fasta -o OUT
```

**Install Nextclade**

Assignment based on differences to a reference.

* https://docs.nextstrain.org/projects/nextclade/en/stable/user/nextclade-cli.html