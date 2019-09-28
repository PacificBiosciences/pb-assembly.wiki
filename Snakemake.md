Snakemake workflows will be available under the `snake/` directory.

## Types of input
### clr -- Continuous Long Reads from PacBio machines
These low-quality reads are generally much longer than "HiFi" reads.

* [clr.snakemake](../../blob/snake/snake/clr/clr.snakemake)
  * intended for microbial genomes, along with their plasmids
  * uses "clr.ipa.snakemake" in 2 different sub-directories, first for the main chromosome,
    then for the plasmids
  * copied from PB internal "ipa/workflow/clr/snake/clr.snakemake"
* [clr.ipa.snakemake](../../blob/snake/snake/clr/clr.ipa.snakemake)
  * mainly a sub-workflow of clr.snakemake (but we run it twice, so standard Snakemake "subworkflow" would not work)
  * uses **raptor** and **racon**
  * copied from PB internal "ipa/workflow/clr/snake/clr.ipa.snakemake"

### ccs -- Circular Consensus Sequence reads from PacBio Sequel-II machines
These "HiFi" reads are the results of `ccs` processing the low-quality reads from each ZMW (zero-mode waveguide) of a Sequal-II run.

* [ccs.ipa.snakemake](../../blob/snake/snake/ccs/ccs.ipa.snakemake)
  * intended for larger genomes
  * uses **raptor** and **racon**
  * copied from PB internal "ipa/workflow/ccs/snake/ccs.ipa.snakemake"

## Configuration

(Details on configuration to follow ...)