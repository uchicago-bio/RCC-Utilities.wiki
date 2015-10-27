## Step 1. Set up a .ncbirc file
You will need to set up a `.nbcirc` file in your `/home/` directory.  This file gets exported to the worker nodes so that they know where to find external files necessary to run a job.  Here is an example file:
```
[NCBI]
Data=/software/mpiblast-trunk-el6-x86_64/data/

[BLAST]
BLASTDB=/scratch/midway/abinkowski/mpiblast/db
BLASTMAT=/software/mpiblast-trunk-el6-x86_64/data/

[mpiBLAST]
Shared=/scratch/midway/abinkowski/mpiblast
Local=/scratch/midway/abinkowski/mpiblast
```
You will need to set up the directories under your own `/scratch/` directory.


### Step 2. Set up a database
The default `nr` database at RCC does not work with `mpiBlast`.  You will need to create one for yourself and make sure that it is in an accessible location.
* Get a database.  In this case, we are downloading nr from NCBI.
```
wget ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nr.gz
gunzip nr.gz
```
* Format it for `mpiBlast`.  In this case we are creating 14 fragments.  Move it to our shared location.  This can take considerable time (hours).
```
mpiformatdb --nfrags=14 -i nr -o
mv nr* /scratch/midway/abinkowski/mpiblast
```

* Edit the slurm submission script accordingly.  For example, if we have 2 nodes with the number of tasks per node equal to 8, we will have an MPI rank of 16.  2 task are dedicated to the super master and master, which leaves 14 workers to do the searching.  

