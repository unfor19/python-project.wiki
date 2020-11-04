## Goal

Get familiar with the fundamental terms of a Python project.


### Project, Packages, Modules, And Scripts

- **Project**: A directory, also known as the top-level package, which contains packages and modules
- **Package (in a project)**: a directory which contains modules and/or packages (sub-directories)
- **Module**: a Python script (`.py`) which can be imported with `import` and `from`
- **Script**: a Python script (`.py`) which can be exected from the terminal. This will be the only reference to the word _script_, since we're not scripting, we're developing a Python package

### Packages Which Are Not Part Of The Project

- **Package (built-in)**: A package that is shipped with Python and can be imported with `import` and `from`. For example, [os](https://docs.python.org/3/library/os.html), [pathlib](https://docs.python.org/3/library/pathlib.html), etc.
- **Package (pip)**: A package that was installed by [pip](https://pypi.org/project/pip/) and can be either imported with `import` and `from`, or get executed from the command-line (terminal). Think about it, pip stands for **P**ackage **I**nstaller for **P**ython. For example [numpy](https://numpy.org/), [pillow](https://pypi.org/project/Pillow/), etc.

### Importing Project Modules

- Python project's packages and modules can be (and should be) imported with **relative paths** from any module which is **part of the same project**. An example is available in [src/appy/core/app.py](https://github.com/unfor19/python-project/blob/master/src/appy/core/app.py#L1)
  ```python
  from ..utils import message, img_ascii
  ```

- If you intend to import a package or a module that is **not part of the same project**, you'll have to use **absolute paths**. This can be done with [importlib](https://docs.python.org/3/library/importlib.html), see this [StackOverflow Question](https://stackoverflow.com/questions/67631/how-to-import-a-module-given-the-full-path).


### Why do relative imports raise a problem in pylint?

**I don't know**, all I can say is that it doesn't happen with [flake8](https://flake8.pycqa.org/en/latest/), I'm referring to the following warning
```bash
Attempted relative import beyond top-level-package pylint(relative-beyond-top-level)
```