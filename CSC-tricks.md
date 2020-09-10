## jupyter sessions in Puhti
**NOTE:** jupyter sessions won't work unless you have set ssh login using keys (no password): [setting-up-ssh-keys](https://docs.csc.fi/computing/connecting/#setting-up-ssh-keys)

Jupyter sessions can be invoked via `sinteractive` command in Puhti: [interactive-usage](https://docs.csc.fi/computing/running/interactive-usage/)
`sinteractive -i` will ask you the parameters you want for the session. Another option is to submit the parameters as arguments.

For example, the following will start jupyter-session with a time limit of 48 hours, 8GB memory limit and 100 GB of disk space, which will be erased at the end of the session. 
```bash 
sinteractive --account project_2001234 --time 48:00:00 --mem 8000 --tmp 100 start-jupyter-server
```

### Requesting GPUs
**Reminder:** It is not advisable to reserve a lot of GPUs from Puhti that will stay idle. Keep that in mind when using jupyter.

The resource limits for immediately starting sessions are 1 core, 16 GB of memory, 7 days of time, and 160 GB disk space.
With these limits the interactive session will start right away, but if you need more resources, especially GPUs, you have to request a session. The request will be set in the slurm queue like a normal slurm job waiting for an empty slot. For example, the following would be more suitable for running an ML task
```bash 
sinteractive --account project_2001426 --mem 16000 --gpu 1 start-jupyter-server 
```

By default, the maximum run time is 24 hours and the size of tmp dir is 32 GB.

### Give me the code: jupyter and virtual environment
Unfortunately, the above commands will get you into trouble since jupyter will run in its own virtual environment and probably won't find the modules you want to use even when they seem to be available with `pip list` etc. To fix that a working solution is the following:

What must be done is running the following in venv prior to starting the session: `python -m ipykernel install --user --name=venv`. That will modify ~/.local/share/jupyter/kernels/venv dir, and set up the correct venv in it. The kernel.json file in that folder can be perhaps also edited manually to achieve the same effect.

```bash
cd dir_to_project
module purge
module load tensorflow # a module that has jupyter in it must be loaded 
source venv/bin/activate
python -m ipykernel install --user --name=venv  
sinteractive --account project_2001234 --time 48:00:00 --mem 8000 --tmp 100 start-jupyter-server # requires ssh keys
```
This will shortly present you two links. The first one you should run first in your terminal ( local , not Puhti ) and the other one in your web browser.

**Important**: Then after that, you can choose a new notebook that is entitled venv (File -> New Notebook ).  

More information of setting venv can be found from  https://janakiev.com/blog/jupyter-virtual-envs/#add-virtual-environment-to-jupyter-notebook
