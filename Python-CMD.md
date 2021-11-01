### venv
Create venv. It is better to run pip via python to ensure the correct version is being used
```bash
python3 -m venv venv_myproj
```

Command venv to use the current python interpreter. Will overwrite this to venv_myproj/pyenv.cfg
```bash
python3 -m venv --upgrade venv_myproj
```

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