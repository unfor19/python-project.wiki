### Do I need the `__init__.py` file?

- Short answer - **it depends**
- In previous versions of Python, you had to create the `__init__.py` file in each directory that you want to import as a package, they were called _regular packages_. From version 3.3+ it is not required anymore - [Implicit Namespace Packages](https://www.python.org/dev/peps/pep-0420/), packages without an `__init__.py` file are called _namespace packages_
- When creating a Python package with [setuptools](https://pypi.org/project/setuptools/), you'll need to add `__init__.py` to all of the `packages`, so the functions [find_packages](https://setuptools.readthedocs.io/en/latest/userguide/package_discovery.html?highlight=find_packages#using-find-or-find-packages) will be able to automatically import them. Read more about here in the docs - [Listing whole packages](https://docs.python.org/3/distutils/setupscript.html#listing-whole-packages)
- An alternative for adding `__init__.py` file is to manually add the names of the packages that you want to include in `setup.py`. Finally the possible solutions for packaging -

  Add `__init__.py` to each package directory, and use `find_packages()`

  ```
  packages=find_packages()
  ```

  **OR** manually declare the packages to include in [setup.py](https://github.com/unfor19/python-project/blob/master/setup.py)
  <br>I prefer this approach, it helps keeping the project clean from `__init__.py`, and the package management is solely managed in `setup.py`

  ```
  packages=['appy', 'appy.core', 'appy.utils']
  ```

### Is there a good framework for creating a Python CLI?

- Short answer - **yes! more than a few!**
- The [Click Framework](https://click.palletsprojects.com/en/7.x/) is amazing! I used it in [githubsecrets](https://github.com/unfor19/githubsecrets) and [frigga](https://github.com/unfor19/frigga)
  <br>_NOTE_: you'll discover that I have `__init__.py` files in my projects, that's a nasty old habit, I promise I will drop them, I promise
- Read more about the available Python CLI frameworks in this great blog post - [Building Beautiful Command Line Interfaces with Python](https://codeburst.io/building-beautiful-command-line-interfaces-with-python-26c7e1bb54df)

### Where can I find a well-structured Python project?

- [sampleproject](https://github.com/pypa/sampleproject) - the official Python sample project
- [Django](https://github.com/django/django) - a complex Python project
- [requests](https://github.com/psf/requests) - a non-complex Python project
