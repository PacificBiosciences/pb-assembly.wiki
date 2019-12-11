# Releasing Falcon to Bioconda

## bioconda-recipes
First, you need a local clone of bioconda-recipes

    git clone https://github.com/bioconda/bioconda-recipes

That is a very active repo, so if your clone already existed,
you should first

    git pull origin master

You will also need a fork, in case you want to submit a PR
to update a recipe. That can be under any GitHub account,
your choice.

### Specific recipes
Next, it can be helpful to view the current state of our
recipes, to see if anything in THIS DOCUMENT is out-of-date.

Here are current versions:

* https://github.com/bioconda/bioconda-recipes/blob/master/recipes/pb-assembly/meta.yaml
  * Our "meta-package"; rarely changes
* https://github.com/bioconda/bioconda-recipes/blob/master/recipes/pb-falcon/meta.yaml
  * Most of our stuff; changes often
* https://github.com/bioconda/bioconda-recipes/blob/master/recipes/pb-dazzler/meta.yaml
  * Our forks of Gene Myers repos; changes only when we sync from him upstream
* https://github.com/bioconda/bioconda-recipes/blob/master/recipes/pb-falcon-phase/meta.yaml
  * C++ code for falcon-phasing, originally developed by Zev at a different company; rarely changes
* https://github.com/bioconda/bioconda-recipes/blob/master/recipes/nim-falcon/meta.yaml
  * Our Nim code; changes often; might someday be moved to a different recipe (pb-falconc)

Ideally, you never need to update those at all; the Bioconda auto-updater bot can detect
new release tags on the associated GitHub repos and update both their version numbers and
the SHA256 checksums for you. (More on the auto-updater later.)

## Details
### pb-assembly

Only update this if you have new dependencies. Also, we sometimes update with new builds
or even micro-version bumps to try to force Bioconda to notice other changes. (We have
seen unexplained problems in Bioconda from time to time.)

Mostly: Hands off!

### pb-falcon

This is most of your work. But fortunately for you, most of the work is already done for
you! Look at

* http://bamboo.pacificbiosciences.com:8085/browse/SAT-BIOB
* http://bamboo.pacificbiosciences.com:8085/browse/SAT-BIOB/latest

Under "Manual stuff", look at "pb-falcon", e.g.

* http://bamboo.pacificbiosciences.com:8085/browse/SAT-BIOB-PBFAL-195

That takes only a few seconds, but it does a bunch of crap that you do not want to do
yourself! The result is an artifact, e.g.

* http://bamboo.pacificbiosciences.com:8085/browse/SAT-BIOB-195/artifact/shared/pb-falcon_tarball/

If you download that, you will see:
```
% curl -O http://bamboo.pacificbiosciences.com:8085/browse/SAT-BIOB-195/artifact/shared/pb-falcon_tarball/pb-falcon.tar.gz
% tar tvfz pb-falcon.tar.gz
drwxr-xr-x bamboo/bamboo     0 2019-11-25 01:50 pb-falcon/
-rw-r--r-- bamboo/bamboo 167492 2019-11-25 01:50 pb-falcon/falcon_kit-1.8.1+git.84f400e18194286e5f67356e0afd1948ff13e537.tar.gz
-rw-r--r-- bamboo/bamboo 105770 2019-11-25 01:50 pb-falcon/falcon_unzip-1.3.7+git.a98e3bb98e93bbfc7a6600a1718ab35c176ee389.tar.gz
-rw-r--r-- bamboo/bamboo  14675 2019-11-25 01:50 pb-falcon/falcon_phase-1.2.0+git.abe0bf9763fbd2abd2757913b2f30590959b9b2d.tar.gz
-rw-r--r-- bamboo/bamboo  46903 2019-11-25 01:50 pb-falcon/pypeflow-2.3.0+git.03eda6364441793b24845ef5b8d1ef8c58ce1cf4.tar.gz
```

Then, if you look at `recipes/pb-falcon/build.sh`, you can see what Bioconda will do with that tarball.

(Note: The SHA1 values on those sub-artifacts are not the SHA256 checksums that Bioconda recipes refer to.
Bioconda wants checksums of the tarballs themselves, not of the underlying source-code in Git.)

So your work is pretty simple: Just create a release tag in GitHub, and copy that tarball into your new release.
E.g.

* https://github.com/PacificBiosciences/pb-falcon/releases/tag/v2.2.3

See the "pb-falcon.tar.gz" under "Assets"? That's what you need to add manually when you create the "Release".
(You can click "Edit release" to see what is going on, but please do not save your edit for an old release.)

You use one of these links:

* https://github.com/PacificBiosciences/pb-falcon/releases/new
* https://github.com/PacificBiosciences/pb-falcon/releases/   (and click "Draft new release")

Steps:

1. Click "Draft new release" via above URL.
1. You will choose a new release version name. We have followed the Consensus pattern of prefixing the
letter "v", so e.g. we used "v2.2.3" above. (Note that the release number is not related to
the Python version numbers in the various Python packages.)
1. Add some useful release notes, or a link to our release wiki page, https://github.com/PacificBiosciences/pbbioconda/wiki/Release-notes
1. (Remember to update that Wiki page eventually!)
1. Drag the tarball `pb-falcon.tar.gz` from your file-explorer window into "Attach binaries by dropping them here or selectin them". (If not obvious, ask for help.)
1. Click "Publish release".

In `pb-falcon/meta.yaml`, you can see this:

    url: https://github.com/PacificBiosciences/pb-falcon/releases/download/v{{ version }}/pb-falcon.tar.gz

That is how Bioconda will download the tarball that you uploaded, which you had yourself downloaded from Bamboo.
I hope that makes sense.


## pb-dazzler

(TODO. Rare and pretty obvious, but we do not yet have a Bamboo plan for this.)


## pb-falcon-phase

(TODO. Rare and pretty obvious, but we do not yet have a Bamboo plan for this.)


## nim-falcon

This is basically the same as pb-falcon, but with
a different release tag on a different repo. Currently we are using

* https://github.com/bio-nim/nim-falcon/releases/
* https://github.com/bioconda/bioconda-recipes/blob/master/recipes/nim-falcon/meta.yaml

(Someday, we will change both the account and the repo, as well as the name of the recipe, probabaly `Illumina/pb-falconc`.)

To see what we have today:
```
% curl -OL https://github.com/bio-nim/nim-falcon/releases/download/v1.0.1/nim-falcon.tar.gz
% tar tvfz nim-falcon.tar.gz
drwxrwxr-x cdunn/Domain Users 0 2019-11-06 10:30 nim-falcon/
drwxrwxr-x cdunn/Domain Users 0 2019-11-06 10:30 nim-falcon/bin/
-rwxr-xr-x cdunn/Domain Users 1811000 2019-11-06 10:20 nim-falcon/bin/falconc
```

So to create a tarball, you can simply copy our lone executable (which uses sub-commands
to our various programs) into a directory like that, and tar it up.

### TODO: I will let Bamboo generate that tarball.

There is a Bamboo plan for this, but it is not finished.

Then, follow the steps for pb-falcon, but download the tarball from the "Manual stuff" -> `falconc` plan at

* http://bamboo.pacificbiosciences.com:8085/browse/SAT-BIOB/latest
* http://bamboo.pacificbiosciences.com:8085/browse/SAT-BIOB-195/artifact/shared/falconc_tarball/falconc.tar.gz e.g.


## Bioconda "autobump" bot

After you tag your release, BiocondaBot auto detects it, sometimes in an hour, sometimes a day. Alternatively, you can join bioconda on gitter and tell the bot to scan your repo. And there is a way to start the bot directly via **bioconda-utils**.

After the PR exists, someone will have to Or, you can simply "Review" and "Approve".

Then, you have 2 choices:

1. merge/approve the PR that it generates, e.g. see comments from "BiocondaBot" at
    * https://github.com/bioconda/bioconda-recipes/pull/18575
2. Add the following comment: `@bioconda-bot please merge`, e.g.
    * https://github.com/bioconda/bioconda-recipes/pull/19223