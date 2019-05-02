# Canceling all jobs

You can cancel all of your jobs in queue with the command:

`scancel -u $USER`

For restarting your jobs, I checked your job information with the command:

`squeue -h -u couchsea -O jobid:12,command:22,workdir:70`

They all used the same job script but running on different directories. Before
you cancel your jobs, you could run the above squeue command and redirect the
output to a file, for example job.txt. Use the output file to run a for loop:

```bash
for i in $(awk '{print $3}' job.txt)
do
cd $i
sbatch ../../submitjob.sb
done
```
