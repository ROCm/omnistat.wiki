The following highlights enablement of omniwatch monitoring in user-space on ORNL's Frontier or Crusher system.  The general steps demonstrated in the example SLURM job include the following:

(1) enable omniwatch data collection prior to running your desired app
(2) run analysis as usual
(3) tear down the data collection

``` 
#SBATCH -J omniwatch     
#SBATCH -o rochpl.128nodes.%j.out 
#SBATCH -N 128
#SBATCH -n 1024
#SBATCH -t 0:45:00      
#SBATCH -A ven114
#SBATCH --cpu-freq=high
#SBATCH -S 0

# Setup Omniwatch environment
ml use /autofs/nccs-svm1_sw/crusher/amdsw/modules
ml omniwatch/0.1.0

# Enable data collectors and polling (60 sec interval)
${OMNIWATCH_DIR}/omni_util.py --startexporters --use_pdsh
${OMNIWATCH_DIR}/omni_util.py --startserver --interval 60

# Run your desired application(s) as normal
run_app


# Tear-down data collection
${OMNIWATCH_DIR}/query.py --job ${SLURM_JOB_ID}
${OMNIWATCH_DIR}/omni_util.py --stop
```

If successful, the job stdout will include additional information for startup and teardown. Example output is shown below:

Reading runtime-config from /autofs/nccs-svm1_sw/crusher/amdsw/omniwatch/0.1.0/omniwatch.config
Saving SLURM job state locally to compute hosts...
Launching exporters in parallel using pdsh
Authentication succeeded with identity file /ccs/home/karls/.ssh/id_rsa
Authentication succeeded with identity file /ccs/home/karls/.ssh/id_rsa
Authentication succeeded with identity file /ccs/home/karls/.ssh/id_rsa
Authentication succeeded with identity file /ccs/home/karls/.ssh/id_rsa
Authentication succeeded with identity file /ccs/home/karls/.ssh/id_rsa
Authentication succeeded with identity file /ccs/home/karls/.ssh/id_rsa

Testing exporter availability
128 of 128 exporters available
User mode data collectors: SUCCESS
```