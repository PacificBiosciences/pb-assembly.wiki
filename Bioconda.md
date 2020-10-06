If you have trouble with Bioconda installation, try pinning a version like this:

```
conda create -n myenv pb-assembly nim-falcon==3.0.2
```

We had to update nim-falcon to get some legacy binaries into it, so we are trying not to touch it anymore. In theory, pb-assembly should pick up our latest nim-falcon, but because of strangeness in bioconda/conda-forge involving htslib and samtools, that doesn't always happen.