Documentation for using this repository on Kiwi.

# Python
We recommend just not dealing with the system Python environment at all. As of 7/14/2018, `pip` seems to be broken in a strange way.  There are two recommended workaround. One is to use the shared Python environment setup by Lenny in `/usr/local`, this is the simplest option, but makes it trickier to customize your environment (because it is shared across multiple Kiwi users). A slightly less easy version is to use [miniconda](https://conda.io/miniconda.html) to setup a local Python environment for your user.  Instructions for both options are found below.

## Miniconda (local)
Download and run the installation script
```bash
$ wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
$ bash Miniconda3-latest-Linux-x86_64.sh
```

Follow the prompts to install Miniconda and add Python to your PATH:

```
...
Please, press ENTER to continue
>>> [ENTER]
...
<scroll down>
...
Do you accept the license terms? [yes|no]
[no] >>> yes
...
   - Press ENTER to confirm the location
   - Press CRTL-C to abort the installation
   - Or specify a different location below

[/Users/yourusername/miniconda3] >>> [ENTER]
...
Do you wish the installer to prepend the Miniconda3 install location
to PATH in your /Users/yourusername/.bash_profile ? [yes|no]
[yes] >>> yes
```

## Miniconda (shared)
Lenny has setup a shared Python environment based on miniconda. To use it, run the following command and add it to your shell configuration file (e.g. `.bashrc` if you're using bash). This has the benefit of maintaining a shared Python environment across project members. However, to customize the installation (e.g. using experimental versions of packages), you'll need to use a conda environment or virtual environment.
```shell
export PATH="/usr/local/miniconda3/bin:$PATH"
```

To verify you have configured your path appropriately, you should see 
```shell
❯ which python
/usr/local/miniconda3/bin/python
❯ python
Python 3.7.2 (default, Dec 29 2018, 06:19:36)
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> exit()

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

# CAD Tools
Run these commands and add them to your shell configuration file such as `.bashrc`
```
source /cad/modules/tcl/init/bash  # Change this based on your shell
module load base
module load genesis2
module load incisive
```

## Updating Python Dependencies

### From source
This describes the mechanism for updating `magma`. The steps should be identical for other Python packages that are installed from source (e.g. `mantle` and `loam`). For packages that are not installed by source (e.g. `bit_vector`, `fault`, `pycoreir`), you should use `pip` instead (see next section).

Clone the repo if you don't already have it

    ❯ git clone https://github.com/phanrahan/magma.git

Navigate to your copy of the clone, checkout master, and pull the latest
version

    ❯ git checkout master && git pull

Ensure you're using the system installed, miniconda python

    ❯ which python
    /usr/local/miniconda3/bin/python

Install the latest version of magma

    ❯ sudo python setup.py install

### Using pip

    ❯ sudo pip install --upgrade bit_vector fault pycoreir cosa