### Virtual Environments

Create a new venv
```bash
python3 -m venv /path/to/new/virtual/environment
```

### Use on Jupyter
```bash
pip install --user ipykernel                    # provides IPython kernel for Jupyter
python -m ipykernel install --user --name=myenv # add new venv to IPython
```
This makes the following:
Installed kernelspec myenv in /home/user/.local/share/jupyter/kernels/myenv
In this folder you will find a kernel.json file which should look the following way if you did everything correctly:
{
 "argv": [
  "/home/user/anaconda3/envs/myenv/bin/python",
  "-m",
  "ipykernel_launcher",
  "-f",
  "{connection_file}"
 ],
 "display_name": "myenv",
 "language": "python"
}

### Pandas
https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_sql.html
```python
from sqlalchemy import create_engine
engine = create_engine('postgresql://kayttis:salasana@localhost:5432/mydatabase')

Koko näytön leveys
import pandas as pd
pd.set_option('display.max_rows', 500)
pd.set_option('display.max_columns', 500)
pd.set_option('display.width', 1000)

from sqlalchemy import create_engine
engine = create_engine('sqlite://', echo=False)
df.to_sql('users', con=engine)
engine.execute("SELECT * FROM users").fetchall()
```


### model eval
model.eval() is a kind of switch for some specific layers/parts of the model that behave differently during training and inference (evaluating) time. For example, Dropouts Layers, BatchNorm Layers etc. You need to turn off them during model evaluation, and .eval() will do it for you. In addition, the common practice for evaluating/validation is using torch.no_grad() in pair with model.eval() to turn off gradients computation:

```python
# evaluate model:
model.eval()

with torch.no_grad():
    ...
    out_data = model(data)
    ...
```

### free memory pytorch
if you just set object that uses a lot of memory to None like this:
```python
obj = None
gc.collect() # Python thing
```
If you still would like to see it clear from Nvidea smi or nvtop you may run:
```python
torch.cuda.empty_cache() # PyTorch thing
```

### venv
Create venv. It is better to run pip via python to ensure the correct version is being used
```bash
python3 -m venv venv_myproj
```

Command venv to use the current python interpreter. Will overwrite this to venv_myproj/pyenv.cfg
```bash
python3 -m venv --upgrade venv_myproj
```
### jupyter
```bash
jupyter notebook --port=1234 --no-browser --ip='*' --NotebookApp.token='' --NotebookApp.password=''
```

FROM : https://janakiev.com/blog/jupyter-virtual-envs/
Next you can add your virtual environment to Jupyter by typing:

python -m ipykernel install --user --name=myenv
This should print the following:

Installed kernelspec myenv in /home/user/.local/share/jupyter/kernels/myenv
In this folder you will find a kernel.json file which should look the following way if you did everything correctly:

{
 "argv": [
  "/home/user/anaconda3/envs/myenv/bin/python",
  "-m",
  "ipykernel_launcher",
  "-f",
  "{connection_file}"
 ],
 "display_name": "myenv",
 "language": "python"
}

Examine a generator
```python
next(iter(all_dataset))
```

Start with better debugging
```bash
CUDA_LAUNCH_BLOCKING=1 python train.py
```

use only certain GPUs
```python
# in jupyter notebook
%env CUDA_DEVICE_ORDER=PCI_BUS_ID
%env CUDA_VISIBLE_DEVICES="1"
```

```python

### Pass list from CMD
Don't reinvent the wheel. Use the argparse module, be explicit and pass in actual lists of parameters

import argparse
# defined command line options
# this also generates --help and error handling
CLI=argparse.ArgumentParser()
CLI.add_argument(
  "--lista",  # name on the CLI - drop the `--` for positional/required parameters
  nargs="*",  # 0 or more values expected => creates a list
  type=int,
  default=[1, 2, 3],  # default if nothing is provided
)
CLI.add_argument(
  "--listb",
  nargs="*",
  type=float,  # any type/callable can be used here
  default=[],
)

# parse the command line
args = CLI.parse_args()
# access CLI options
print("lista: %r" % args.lista)
print("listb: %r" % args.listb)
```
You can then call it using
```bash
$ python my_app.py --listb 5 6 7 8 --lista  1 2 3 4
lista: [1, 2, 3, 4]
listb: [5.0, 6.0, 7.0, 8.0]
```

### *argv ja **args
[https://www.digitalocean.com/community/tutorials/how-to-use-args-and-kwargs-in-python-3](https://www.digitalocean.com/community/tutorials/how-to-use-args-and-kwargs-in-python-3)