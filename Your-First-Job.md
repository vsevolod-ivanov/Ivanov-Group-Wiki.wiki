# Log in to TinkerCliffs 

Before you begin, make sure you can [log into TinkerCliffs](onenote:#Using%20TinkerCliffs&section-id={c9cee10e-5da4-4da1-b065-4ac5bec58f11}&page-id={077398ea-263b-4fbb-9c31-950cdde00dfa}&end) and have access to the group [compute and storage allocation](https://coldfront.arc.vt.edu/). If you do not have access, send an email to the Professor. Also, it might be very helpful to read the tutorials on [Unix](onenote:#Unix&section-id={c9cee10e-5da4-4da1-b065-4ac5bec58f11}&page-id={7e94f0ec-74e4-4c09-8584-8bacbc52f916}&end) and the [Slurm](onenote:#Slurm&section-id={c9cee10e-5da4-4da1-b065-4ac5bec58f11}&page-id={afae7573-1a1c-4db3-953d-2da6dba60879}&end) job manager. 

# Setting up and running the job 

**(Method 1).**  First, transfer the ["test_job.sh" file](https://virginiatech.sharepoint.com/:u:/r/sites/ResearchGroup790/Shared%20Documents/General/Misc/test_job.sh?csf=1&web=1&e=yOHS18) to the cluster (you'll have to enter your password). You can do this [using Globus](onenote:#Globus%20for%20File%20Transfer%20to/from%20TinkerCliffs&section-id={c9cee10e-5da4-4da1-b065-4ac5bec58f11}&page-id={2834d05d-06cf-488e-beb5-3c431772b4d3}&end) or with the scp command. To use the scp command, open terminal (or cmd), and navigate to the directory (here the Downloads folder is used) where you downloaded the file using the command "cd." Make sure to replace <username> with your own username! 

`$> cd Downloads`

`$> scp test_job.sh <username>@tinkercliffs1.arc.vt.edu:/home/<username>/`

Log in, and use the "ls" command to check that the "test_job.sh" file is in your Home directory: 


`$> ssh <username>@tinkercliffs1@arc.vt.edu`

`$> ls –al`                                  

**(Method 2).** Alternatively, you can get the file from the group directory on TinkerCliffs: 

`$> cp /projects/vtqm/Examples/test_job.sh . `

`$> ls  –al`                                

2. Make a work directory and put the job into it: 

`$> mkdir work`

`$> mv test_job.sh work`

`$> cd work`                                                     

3. Submit the job into the queue so that it runs, and check to see your running jobs: 

`$> sbatch test_job.sh`

`$> squeue --me`

4. List the files in the directory, and then see what's inside your output file (you will have to replace ### with the number of the slurm file that will appear in the directory): 

`$> ls`

`$> cat slurm ###.out`

If you see the phrase "The job worked!" then you were successful!