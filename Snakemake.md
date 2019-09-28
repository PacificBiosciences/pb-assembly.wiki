Snakemake workflows will be available under the `snake/` directory.

## Types of input
### CLR -- Continuous Long Reads from PacBio machines
These low-quality reads are generally much longer than "HiFi" reads.

* [clr.snakemake](../../blob/snake/snake/clr/clr.snakemake)
  * intended for microbial genomes, along with their plasmids
  * uses "clr.ipa.snakemake" in 2 different sub-directories, first for the main chromosome,
    then for the plasmids
  * copied from PB internal "ipa/workflow/clr/snake/clr.snakemake"
* [clr.ipa.snakemake](../../blob/snake/snake/clr/clr.ipa.snakemake)
  * mainly a sub-workflow of clr.snakemake (but we run it twice, so standard Snakemake "subworkflow" would not work)
  * uses **raptor**, **racon**, etc.
  * copied from PB internal "ipa/workflow/clr/snake/clr.ipa.snakemake"

### CCS -- Circular Consensus Sequence reads from PacBio Sequel-II machines
These "HiFi" reads are the results of `ccs` processing the low-quality reads from each ZMW (zero-mode waveguide) of a Sequal-II run.

* [ccs.ipa.snakemake](../../blob/snake/snake/ccs/ccs.ipa.snakemake)
  * intended for larger genomes
  * uses **raptor**, **racon**, etc.
  * copied from PB internal "ipa/workflow/ccs/snake/ccs.ipa.snakemake"

### Other

* [Racon Snakemake](../../blob/snake/snake/ccs/racon/Snakemake)
  * intended for polishing an indexed fasta
  * uses **racon** and **pbmm2** (our fork of **minimap2**)
  * copied from PB internal http://bitbucket.pacificbiosciences.com:7990/users/zkronenberg/repos/racon_snake/

## Configuration

(Details on configuration to follow ...)