# Step 1. Set up a .ncbirc file
You will need to create  a text file name `.ncbirc` file in your `/home/` directory.  This file gets exported to the worker nodes so that they know where to find external files necessary to run a job.  Here is an example file:
```
[NCBI]
Data=/software/mpiblast-trunk-el6-x86_64/data/

[BLAST]
# Pdb-subset database 
# BLASTDB=/scratch/midway/abinkowski/mpiblast/db
BLASTDB=/project/mpcs56420/databases/mpiblast-nr

### BLASTMAT - is in 99% of use cases the same as the "Data" above, where matrices are stored.
BLASTMAT=/software/mpiblast-trunk-el6-x86_64/data/

[mpiBLAST]
### Shared - is some dir where you want to read/write database files
# Path for pdf-subset database
# Shared=/scratch/midway/abinkowski/mpiblast/db
Shared=/project2/mpcs56420/databases/mpiblast-nr

### Local - is a dir  that can be seen on local node, so somewhere under /scratch should be fine
Local=/scratch/midway2/abinkowski/mpiblast
```

You will need to set up the `mpiblast` directories under your own `/scratch/` directory.

```bash
cd /scratch/midway2/cnetid/
mkdir mpiblast
```

# Step 2. Edit Slurm Script
Edit the [slurm submission script](https://github.com/uchicago-bio/RCC-Utilities/blob/master/mpiblast.sbatch) accordingly.  For example, if we have 2 nodes with the number of tasks per node equal to 8, we will have an MPI rank of 16.  Don't forget to update any place where you need to substitute your cnetid for your cnetid.


***

# Optional Step.  Create a mpi compliant database #
Step 2 and 2.5 are only necessary if you need to create a mpi compliant database.  There is already one created for the assignment.

### Step 2. Set up a database (See step 2.5 first)
The default `nr` database at RCC does not work with `mpiBlast`.  You will need to create one for yourself and make sure that it is in an accessible location.
* Get a database.  In this case, we are downloading nr from NCBI.
```
wget ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nr.gz
gunzip nr.gz
```
* Format it for `mpiBlast`.  In this case we are creating 14 fragments.  Move it to our shared location.  This can take considerable time (hours).  You should format for the exact number of nodes you are using, or a multiple of it.
```
mpiformatdb --nfrags=14 -i nr -o
mv nr* /scratch/midway/abinkowski/mpiblast
```

* It is possible that the machine you are running on does not have enough memory to run the `nr` database.  If so, you can run an interactive job on a big memory node.
```
sinteractive --partition=bigmem --nodes=1 --exclusive --time=03:00:00
mpiformatdb --nfrags=32 -i nr -o T 
``` 

## Step 2.5 (Use the database I created)
I created a database at `/project/mpcs56420/databases/pdb/`.  This is a version of the Protein Data Bank.  You should copy all of these files to `/scratch/midway/cnetid/mpiblast/db` to use.  The `nr` database hosted at RCC is not compatible with this version of `mpiBlast`.
```
cp /project/mpcs56420/databases/pdb/* /scratch/midway/cnetid/mpiblast/db
```
