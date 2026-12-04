# LAVA on NYU Torch

Reuse your existing LAVA image. Torch runs Docker images through Apptainer, which converts them to `.sif` files. Keep the image and job logs in your Torch scratch directory. NYU directs users to pull images and run containers on compute nodes. [NYU guide to Docker images with Apptainer](https://services.rt.nyu.edu/docs/hpc/tutorial_apptainer/docker_images/)

## Get the image onto Torch

If you already have a `.sif`, transfer it to your Torch scratch directory. If your image is in a registry, request an interactive allocation on Torch and pull the same image tag there. Replace the example registry address with yours.

```bash
srun --ntasks=1 --cpus-per-task=2 --mem=8G --time=01:00:00 --pty bash
mkdir -p "$SCRATCH/lava-hpc"
cd "$SCRATCH/lava-hpc"
apptainer pull lava.sif docker://registry.example.org/team/lava:tag
exit
```

If the image only exists in your local Docker installation, you can export it with `docker save -o lava.tar IMAGE:TAG` on that machine. Transfer the archive to Torch scratch and, from a compute allocation, convert it with `apptainer build lava.sif docker-archive:lava.tar`.

## Do I need a LAVA checkout?

The repository Dockerfile copies its build context to `/` in the image and installs the Python environment at `/opt/lava-venv`. If `target_bins/` was in the build context, the image should already contain `/target_bins`. A separate checkout is optional for the startup check. You can copy just the Slurm script to Torch for that check.

Keep a separate checkout in scratch if you need files from a different revision or files that were omitted from the image. A checkout on Torch and an image are separate filesystems. Apptainer bind mounts make host files visible to a container. Files written to a writable host mount persist after the container exits. [NYU guide to files and bind mounts](https://services.rt.nyu.edu/docs/hpc/tutorial_apptainer/apptainer_files/)

## Submit the startup check

From the directory on Torch where you want the log, submit the [batch script](../scripts/magmalyze-smoke.sbatch). Use the actual path to the script in your checkout or wherever you copied it.

```bash
sbatch /path/to/magmalyze-smoke.sbatch "$SCRATCH/lava-hpc/lava.sif"
squeue -u "$USER"
```

The script assumes the image uses the repository Dockerfile’s virtual environment path. Look for the CLI help text in `magmalyze-smoke-<job-id>.log`. Check the recorded state and resource use with `sacct -j JOB_ID --format=JobID,State,Elapsed,MaxRSS,ExitCode`.

Slurm reads the `#SBATCH` lines before Bash starts. The startup check requests ten minutes. For a job that needs a full day, use `--time=1-00:00:00` on `sbatch` if your partition permits it. Pass `--account` or `--partition` on the submission command if your allocation requires either. [NYU Slurm command reference](https://services.rt.nyu.edu/docs/hpc/submitting_jobs/slurm_main_commands/)
