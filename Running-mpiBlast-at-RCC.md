## Step 1. Setting up a .ncbirc file
You will need to set up a `.nbcirc` file in your `/home/` directory.  This file gets exported to the worker nodes so that they know where to find external files necessary to run a job.  Here is an example file:
```
[NCBI]
Data=/software/mpiblast-trunk-el6-x86_64/data/

[BLAST]
BLASTDB=/scratch/midway/abinkowski/mpiblast
BLASTMAT=/software/mpiblast-trunk-el6-x86_64/data/

[mpiBLAST]
Shared=/scratch/midway/abinkowski/mpiblast
Local=/scratch/midway/abinkowski/mpiblast
```

