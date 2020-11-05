## Requirements
1. Install [setuptools](https://setuptools.readthedocs.io/en/latest/) and [wheel](https://wheel.readthedocs.io/en/stable/)
   ```
   $ pip install -U setuptools wheel
   ```
1. The following files in your Python project
   - **[version](https://github.com/unfor19/python-project/blob/master/version)**: set its initial value to `0.0.1`
   - **[src/{PACKAGE_NAME}/\_\_init\_\_.py](https://github.com/unfor19/python-project/blob/master/src/appy/__init__.py)**: set its initial value to `__version__ = '0.0.1'`
   - **[README.md](https://github.com/unfor19/python-project/blob/master/README.md)**: this will appear both in GitHub (or any other git host) and PyPi
   - **[setup.py](https://github.com/unfor19/python-project/blob/master/setup.py)**: more about it in the next section
   - **[setup.cfg](https://github.com/unfor19/python-project/blob/master/setup.cfg)**: I use to set the long description should be README.md file and it's written in MarkDown language
1. (Optional) [Use this project as a template](https://github.com/unfor19/python-project/generate) if you haven't previously created a Python project

## Getting Started

### The `__init__.py` file

In previous versions of Python, you had to create the `__init__.py` file in each directory that you want to import as a package, they were called _regular packages_. From version 3.3+ [Implicit Namespace Packages](https://www.python.org/dev/peps/pep-0420/) were introduced, which means that any directory without an `__init__.py` file is defined as a _namespace package_.

When creating a Python package with [setuptools](https://pypi.org/project/setuptools/), you'll need to add `__init__.py` to all of the `packages`, so the function [find_packages](https://setuptools.readthedocs.io/en/latest/userguide/package_discovery.html?highlight=find_packages#using-find-or-find-packages) will be able to automatically import them. Read more about it here in the docs - [Listing whole packages](https://docs.python.org/3/distutils/setupscript.html#listing-whole-packages)

An alternative for adding `__init__.py` file to each directory, is to manually add the names of the packages that you want to include in `setup.py`. More on that in the next section.

Another use for the `__init__.py` file is for declaring the `__version__` attribute of your package. This step will be covered in the following sections.

### Possible Methods For Discovering Packages

Use **ONE** of the following methods

- Add `__init__.py` to each package directory, and use `find_packages()`
  ```
  packages=find_packages()
  ```
- Declare the packages to include in [setup.py](https://github.com/unfor19/python-project/blob/master/setup.py)
  <br>I prefer this approach, it helps to keep the project clean from `__init__.py`, and the package management is solely managed in `setup.py`

  ```
  packages=['appy', 'appy.core', 'appy.utils']
  ```

### Understanding setup.py - WIP

This is your package's metadata, which includes all the information and instructions that are required by `pip` to install your package. See this project's [setup.py](https://github.com/unfor19/python-project/blob/master/setup.cfg), we'll go through it.

- The first two `with open` commands read `README.md` and `version`, so we can inject them to `setuptools`
- The third `with open` will automatically update `appy/__init__.py` with the package's version. The version attribute is accessible after importing `appy` by checking its version `appy.__version__`

### Understanding setup.cfg - WIP

- **packages**: a list of **your project's** packages. You can either name them one by one like I did or use the `find_packages()` function, which relies on the fact you put `__init__.py` in each directory which is a package, your call
- **include_package_data**: for adding [non-code files](https://python-packaging.readthedocs.io/en/latest/non-code-files.html), this also means you should add a `MANIFEST.in` file. I like to keep it `True`, just in case I need to add files in the future
- **url**: Will appear as the package's HomePage in PyPi, usually it's the URL of your GitHub repository
- **download_url**: The location of the package's `tar.gz`, it should be dynamic according to the release version
- **entry_points**: Relevant for a CLI package only. If your package is only imported then there's no need for that
- **install_requires**: pip packages that are required to run this package.

### The difference between __install\_packages__ and __requirements.txt__

- **install_requires**: And abstraction of the required packages, without constraining to a specific version, but only setting the minimum required version, for example, `requests>=2.24.0`
- **[requirements.txt](https://github.com/unfor19/python-project/blob/master/requirements.txt)**: Constraining the required packages to a specific version for perfect compatibility. This is good for a package that is deployed as an application, for example, a Django web application. An example of how to constrain to a specific version `requests==2.24.0`


### Build A Package

Once your project is ready to be built, execute the following command

```
$ python setup.py sdist bdist_wheel
```

- **sdist**: you're creating `setuptools` artifacts - enables installing from source code
- **bdist_wheel**: you're creating a `wheel` artifact - a single `.whl` file which is like a ZIP file of the whole package
- **Why sdist?**: If the installation from `wheel` fails, for any reason, then `pip` falls back and installs from source code (setuptools)

### Build Artifacts

The following directories will be created after the Build step

1. **.eggs**:  Contains eggs that were downloaded by setuptools to build, test, and run plug-ins.
1. **build**: Source files of the package that will be zipped into `.whl`, this is a temporary folder so you can simply ignore it
1. **{APP_NAME}.egg-info** - The metadata of the package - path to app source files, required packages, entrypoint (for Python CLI App), etc.
1. **dist**: - The artifacts that can be used by pip to install the Python app. The wheel file name is dependant on the [wheel's type](https://realpython.com/python-wheels/#different-types-of-wheels).  If you didn't specify anything, you'll probably generate this filename - `{APP_NAME}-{APP_VERSION}-py3-none-any.whl`

### Install A Wheel Package

The following Bash script will search for `.*` in `dist/`, there should be only one file. If you're building for a specific operating system, like macOS, Windows, or Linux, then change `.*` to `*{SPECIFIC_OS_NAME}*.whl`. The `{}` represents the name of the `*.whl` file that was found and `\;` means it's the end of an `-exec`.

```bash
$ find dist/ -type f -name *.whl -exec pip install {} \;
```

This is useful for checking whether the wheel package was built properly, before publishing it to PyPi.

## References
- [Wheel vs Egg (setuptools)](https://packaging.python.org/discussions/wheel-vs-egg/)
- [Advantages Of Python Wheel](https://realpython.com/python-wheels/#advantages-of-python-wheels)
- Well-structured Python projects
  - [sampleproject](https://github.com/pypa/sampleproject) - the official Python sample project
  - [Django](https://github.com/django/django) - a complex Python project
  - [requests](https://github.com/psf/requests) - a non-complex Python project
- Frameworks for creating a Python CLI
  - The [Click Framework](https://click.palletsprojects.com/en/7.x/) is amazing! I used it in [githubsecrets](https://github.com/unfor19/githubsecrets) and [frigga](https://github.com/unfor19/frigga)
  <br>_NOTE_: you'll discover that I have `__init__.py` files in my projects, that's a nasty old habit, I promise I will drop them, I promise
  - Read more about the available Python CLI frameworks in this great blog post - [Building Beautiful Command Line Interfaces with Python](https://codeburst.io/building-beautiful-command-line-interfaces-with-python-26c7e1bb54df)
