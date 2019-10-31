Snakemake workflows will be available under the [`snake/`](../blob/master/snake/) directory (currently on the [`master` branch](../blob/master/snake/)).

## Types of input
### CLR -- Continuous Long Reads from PacBio machines
These low-quality reads are generally much longer than "HiFi" reads.

* [clr.snakemake](../blob/master/snake/clr/clr.snakemake)
  * intended for microbial genomes, along with their plasmids
  * uses "clr.ipa.snakemake" in 2 different sub-directories, first for the main chromosome,
    then for the plasmids
  * copied from PB internal "ipa/workflow/clr/snake/clr.snakemake"
* [clr.ipa.snakemake](../blob/master/snake/clr/clr.ipa.snakemake)
  * mainly a sub-workflow of clr.snakemake (but we run it twice, so standard Snakemake "subworkflow" would not work)
  * uses **raptor**, **racon**, etc.
  * copied from PB internal "ipa/workflow/clr/snake/clr.ipa.snakemake"
* [clr.falcon.snakemake](../blob/master/snake/clr/falcon/clr.falcon.snakemake)
  * This is based on pypeflow `fc_run.py` and Cromwell HGAP4 assembly workflows.

### CCS -- Circular Consensus Sequence reads from PacBio Sequel-II machines
These "HiFi" reads are the results of `ccs` processing the low-quality reads from each ZMW (zero-mode waveguide) of a Sequal-II run.

* [ccs.ipa.snakemake](../blob/master/snake/ccs/ccs.ipa.snakemake)
  * intended for larger genomes
  * uses **raptor**, **racon**, etc.
  * copied from PB internal "ipa/workflow/ccs/snake/ccs.ipa.snakemake"
* [ccs.falcon.snakemake](../blob/master/snake/ccs/falcon/falcon.ccs.snakemake)
  * This is only the "preads" part of the FALCON (clr) workflow.

### Other

* [Racon Snakemake](../blob/master/snake/ccs/racon/ccs.racon.snakemake)
  * intended for polishing an indexed fasta
  * uses **racon** and **pbmm2** (our fork of **minimap2**)
  * copied from PB internal http://bitbucket.pacificbiosciences.com:7990/users/zkronenberg/repos/racon_snake/

## Configuration

* ncpus, threads, memory, etc.

You can always copy and modify a Snakefile. In particular, you [can modify the `threads` and `resources` properties](https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html). We think this is much simpler than specifying per-task limits via configfile.

Also (as Sarah pointed out at the meeting), you can configure almost as much in snakemake as in pypeflow by using ["cluster configuration"](https://snakemake.readthedocs.io/en/stable/snakefiles/configuration.html#cluster-configuration).

* Other configuration

We still support some configuration similar to FALCON, but we will probably delete all that. As mentioned above, it's much simpler to copy and modify your Snakefile.