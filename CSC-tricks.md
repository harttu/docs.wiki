## jupyter sessions in Puhti
Jupyter sessions can be invoked via `sinteractive` command in Puhti: https://docs.csc.fi/computing/running/interactive-usage/

For example the following will start jupyter-session with timelimit of 48 hours, 8Gb memory limit and 100 Gb of disk space. 
sinteractive --account project_2001234 --time 48:00:00 --mem 8000 --tmp 100 start-jupyter-server

The limit for memory is 16 Gb and for time .. and space limit .... and more importantly gpus cannot be allocated. If you want to use more resources you have to request a session. It will be placed in the queue as normal slurms job. For example the following would be more suitable for running ML tasks
sinteractive --account project_2001426 --mem 16000 --gpu 1 start-jupyter-server 
By default the Maximum run time is 24 hours and size of tmp dir is 32 GB.

This will unfortunately run into troubles since jupyter will run in its own virtual environment. To fix that a working solutions is the following
cd dir
module purge
module load tensorflow # a module that has jupyter in it must be loaded 
source venv/bin/activate
python -m ipykernel install --user --name=venv  # this line will modify ~/.local/kernel/.json file, and set up the correct venv in it. 
sinteractive --account project_2001234 --time 48:00:00 --mem 8000 --tmp 100 start-jupyter-server

Then after that you can choose a new notebook which is entitled venv. This is important:  

more information of setting venv can be found from  https://janakiev.com/blog/jupyter-virtual-envs/#add-virtual-environment-to-jupyter-notebook
