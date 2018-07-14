Documentation for using this repository on Kiwi.

# Python
Lenny has setup a shared Python environment based on miniconda. To use it, run the following command and add it to your shell configuration file (e.g. `.bashrc` if you're using bash)
```shell
export PATH="/usr/local/miniconda3/bin:$PATH"
```

## Known Issues
If you see
```
>   import filecmp
E   ModuleNotFoundError: No module named 'filecmp'
```

This is a strange bug where we cannot import a module from Python's standard library. For now, one workaround is to explicitly add this directory to your path which contains a copy of `filecmp.py` downloaded from the Python repository (https://raw.githubusercontent.com/python/cpython/master/Lib/filecmp.py).

```shell
export PYTHONPATH=/usr/local/temp-python-filecmp-workaround:$PYTHONPATH
```