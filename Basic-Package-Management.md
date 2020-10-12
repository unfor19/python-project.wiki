
### How do I install this package?

1. Clone this repository - `git clone https://github.com/unfor19/python-project.git`
1. Install from source - `pip install .`

```
meirgabay@~/python-project (master)$ pip install .
Processing /Users/meirgabay/python-project
Building wheels for collected packages: unfor19-python-project
...
Successfully installed unfor19-python-project-0.0.1
```

### How do I run the package after installing it?

- Run `appy` as a CLI

  ```
  meirgabay@~/python-project (master)$ appy
  Insert your name: willy
  Hello willy
  ```

- Run `appy` as a Python module

  ```
  meirgabay@~/python-project (master)$ python -m appy
  My Path: .pyenv/versions/3.8.2/Python.framework/Versions/3.8/lib/python3.8/site-packages/unfor19_python_project-0.0.1-py3.8.egg/appy/__main__.py
  Insert your name: willy
  Hello willy
  ```

### Is there a way to install in development mode?

- Short answer - Yes there is! `pip install --editable .` ([docs](https://pip.pypa.io/en/stable/reference/pip_install/#install-editable))
- Using the `--editable` flag means that the installed package gets updated on every change of the source code
- This is an awesome feature since you **don't need** to do `pip install .` after each code change. Simply run `pip install --editable .` once, and start developing your application!

### How do I import this package after installing it?

- Import `appy` as a package

  ```
  meirgabay@~/python-project (master)$ python
  ...
  >>> from appy.utils import message
  >>> message.greet("willy")
  Hello willy
  ```

### How do I remove/uninstall this package after installing it?

```
meirgabay@~/python-project (master)$ pip uninstall -y unfor19-python-project

Found existing installation: unfor19-python-project 0.0.1
Uninstalling unfor19-python-project-0.0.1:
  Successfully uninstalled unfor19-python-project-0.0.1
```

### Why do you have a weird path with `pyenv` when you run Python?

In some of the examples you might have seen that my Python binary is located in

```
/Users/meirgabay/.pyenv/versions/3.8.2/Python.framework/Versions/3.8/bin/python
```

This is because I'm using [pyenv](https://github.com/pyenv/pyenv), the official definition from the docs

> pyenv lets you easily **switch between multiple versions of Python**. It's simple, unobtrusive, and follows the UNIX tradition of single-purpose tools that do one thing well.

- pyenv great for checking backwards compatibility

- Switching to a different version

  1. Install relevant version - `pyenv install 3.7.7`
  2. Run `export PYENV_VERSION=3.7.7`

- For a day to day use

  1. Install relevant version - `pyenv install 3.8.2`
  2. Add `export PYENV_VERSION=3.8.2` to your terminal's `rc` or `_profile` (`$HOME/.bashrc`, `$HOME/.bash_profile`, `$HOME/.zshrc`)

<details><summary>Examples - Expand/Collapse

</summary>

```bash
meirgabay@~/python-project (master)$ export PYENV_VERSION=
meirgabay@~/python-project (master)$ pyenv versions
* system (set by /Users/meirgabay/.pyenv/version) # default OS Python
  3.7.7
  3.8.2
meirgabay@~/python-project (master)$ python --version
Python 2.7.16

# switching to a different version
meirgabay@~/python-project (master)$ export PYENV_VERSION=3.7.7
meirgabay@~/python-project (master)$ python --version
Python 3.7.7

# day to day use
meirgabay@~/python-project (master)$ source ~/.bash_profile
meirgabay@~/python-project (master)$ python --version
Python 3.8.2
```

</details>
