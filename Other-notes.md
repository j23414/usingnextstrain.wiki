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

After several hours... wonder if it's just my computer. This might run faster on an HPC/AWS?

```
Removing temporary output file /var/folders/wt/gw5b79wn4sjcpny6d0x4p1680000gn/T/tmp7mxfbz4s/tax752182699tax.aln.fasta.treefile.
[Fri Nov 26 00:05:29 2021]
Finished job 9251.
667 of 26204 steps (3%) done      #<=== many steps
```

**Install Nextclade**

Assignment based on differences to a reference.

* https://docs.nextstrain.org/projects/nextclade/en/stable/user/nextclade-cli.html