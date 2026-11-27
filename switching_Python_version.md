
## This covers working with [pyenv](https://github.com/pyenv/pyenv)


**Check the Python version**

```python --version```

**List versions of Python that are available**

```pyenv versions```

**Check which Python version is being pointed at**

```pyenv which python```

**Configure the zsh shell so that pyenv can control the version of Python that is used. It adds pyenv to your past and then runs it.
This will not last permanently.**

```
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init - zsh)"
```

**Setting the Python version for a folder**

```pyenv local 3.11 ```

**Setting a Python version for the shell**

```pyenv shell 3.14 ```   

**How to create a Python version for a virtual environment**:

```1. Set the Python version for the folder with the virtual environment using local```\
```2. Create the virtual environment```\
```3. Activate and check the Python version```

**Use the Pyenv selected version of Python to create the virtual environment**

```$(pyenv which python) -m venv python_ver_env```
