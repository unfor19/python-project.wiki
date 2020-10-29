
### Project, Packages, Modules and Scripts, what are they?

- **Project**: A directory, also known as the top-level package, which contains packages and modules
- **Package (in a project)**: a directory which contains modules and/or packages (sub-directories)
- **Module**: a Python script (`.py`) which can be imported with `import` and `from`
- **Script**: a Python script (`.py`) which can be exected from the terminal. This will be the only reference to the word _script_, since we're not scripting, we're developing a Python packge


### What about Packages which are not part of a project?

- **Package (built-in)**: A package which is shipped with Python and can be imported with `import` and `from`
- **Package (pip)**: A package which is installed with [pip](https://pypi.org/project/pip/) and can be imported with `import` and `from`. Think about it, pip stands for **P**ackage **I**nstaller for **P**ython

### How do I import Packages and Modules that I've created?

- Python project's packages and modules can be imported with **relative paths** from any module which is **part of the same project**. An example is available in [appy/core/app.py](https://github.com/unfor19/python-project/blob/master/appy/core/app.py#L1)

- If you intend to import a package or a module which is **not part of the same project**, you'll have to use **absolute paths**. This can be done with [importlib](https://docs.python.org/3/library/importlib.html), see this [StackOverflow answer](https://stackoverflow.com/questions/67631/how-to-import-a-module-given-the-full-path).

### Why do relative imports raise a problem in pylint?

The error - `Attempted relative import beyond top-level packagepylint(relative-beyond-top-level)`

- Short answer - **I don't know**
- All I can say is that it doesn't happen with [flake8](https://flake8.pycqa.org/en/latest/)
