## Goal

Full coverage of how to create a Python package, before publishing to [PyPi](https://pypi.org/)

## Requirements
1. Install [setuptools](https://setuptools.readthedocs.io/en/latest/) and [wheel](https://wheel.readthedocs.io/en/stable/)
   ```bash
   $ pip install -U setuptools wheel
   ```
1. The following files in your Python project
   - **[version](https://github.com/unfor19/python-project/blob/master/version)**: set its initial value to `0.0.1`
   - **[src/{PACKAGE_NAME}/\_\_init\_\_.py](https://github.com/unfor19/python-project/blob/master/src/appy/__init__.py)**: set its initial value to `__version__ = '0.0.1'`
   - **[README.md](https://github.com/unfor19/python-project/blob/master/README.md)**: this will appear both in GitHub (or any other git host) and PyPi
   - **[setup.cfg](https://github.com/unfor19/python-project/blob/master/setup.cfg)**: static package metadata
   - **[setup.py](https://github.com/unfor19/python-project/blob/master/setup.py)**: dynamic package metadata
1. (Optional) [Use this project as a template](https://github.com/unfor19/python-project/generate) if you haven't previously created a Python project

## Getting Started

### Project Structure

This project's tree

```bash
.
├── .dockerignore
├── .github
│   └── workflows
│       ├── docker-latest.yml
│       └── release.yml
├── .gitignore
├── Dockerfile
├── MANIFEST.in
├── README.md
├── main.py
├── pyproject.toml
├── requirements.txt
├── scripts
│   ├── gh_create_release.sh
│   └── version_validation.sh
├── setup.cfg
├── setup.py
├── src
│   └── appy
│       ├── __init__.py
│       ├── __main__.py
│       ├── assets
│       │   ├── __init__.py
│       │   └── meirg-logo.jpg
│       ├── core
│       │   ├── __init__.py
│       │   └── app.py
│       └── utils
│           ├── __init__.py
│           ├── img_ascii.py
│           └── message.py
├── tests
│   ├── test_api.py
│   ├── test_greet.py
│   └── test_img_to_ascii.py
└── version

9 directories, 27 files
```

### The `__init__.py` file

In previous versions of Python, you had to create the `__init__.py` file in each directory that you want to import as a package, they were called _regular packages_. From version 3.3+ [Implicit Namespace Packages](https://www.python.org/dev/peps/pep-0420/) were introduced, which means that any directory without an `__init__.py` file is defined as a _namespace package_.

When creating a Python package with [setuptools](https://pypi.org/project/setuptools/), you'll need to add `__init__.py` to all of the `packages`, so the function [find_packages](https://setuptools.readthedocs.io/en/latest/userguide/package_discovery.html?highlight=find_packages#using-find-or-find-packages) will be able to automatically import them. Read more about it here in the docs - [Listing whole packages](https://docs.python.org/3/distutils/setupscript.html#listing-whole-packages)

Another use for the `__init__.py` file is for declaring the `__version__` attribute of your package. This step will be covered in the following sections.

### Package Discovery

The best way to discover packages in the project (root dir) is to add the `__init__.py` file to every directory that is considered as a package. By doing so, we can use the `options.packages.find` in [setup.cfg](https://github.com/unfor19/python-project/blob/master/setup.cfg#L14-L24). Here's the relevant snippet:

```bash
### Keep the same structure, Should NOT be changed
### Remember - create __init__.py in each directory that is a package
# [options] <--- we're here
packages = find:
package_dir =
    =src
include_package_data = True

[options.packages.find]
where = src
### ------------------------------------------------------------------
```

The above snippet instructs [setuptools](https://setuptools.readthedocs.io/en/latest/userguide/quickstart.html?highlight=options.packages.find#automatic-package-discovery) to search in the [src](https://github.com/unfor19/python-project/tree/master/src/) directory, for `__init__.py` files. If a directory contains the `__init__.py` file, then it's considered as a package.

### `setup.cfg` and `setup.py`

The file [setup.cfg](https://github.com/unfor19/python-project/blob/master/setup.cfg) contains the package's **static** metadata, which includes all the information and instructions that are required by `pip` to install your package. 

So why do we need [setup.py](https://github.com/unfor19/python-project/blob/master/setup.py)? The main reason is, to generate metadata values or perform a special task upon build time. This is how it's being used in this project:

- Getting the package version from [version](https://github.com/unfor19/python-project/blob/master/version) - this file is updated automatically as part of the CI/CD process, more on that in the next blog posts
- Update [src/appy/\_\_init\_\_.py](https://github.com/unfor19/python-project/blob/master/src/appy/__init__.py) with the current package version
- Set the attributes `version` and `download_url` dynamically, according to the version

The important thing to remember here - `setup.py` and `setup.cfg` complement each other, so you shouldn't maintain the same attribute in both files. The separation should be according to the attribute, if it's never going to change then set it in `setup.cfg`, if the attribute has a dynamic value then it should be set in `setup.py`.

### `MANIFEST.in`

The [MANIFEST.in](https://github.com/unfor19/python-project/blob/master/MANIFEST.in) file is optional and is relevant only if you want to include non-Python files in your package. For example, in this project, we have the file [src/appy/assets/meirg-logo.jpg](https://github.com/unfor19/python-project/blob/master/src/appy/assets/meirg-logo.jpg), this file won't be included in the package unless we specifically set it in [MANIFEST.in](https://github.com/unfor19/python-project/blob/master/MANIFEST.in)

The below snippet is a very simple and generic implementation that should fit most Python packages. To apply it in your Python package, replace `appy` with your package's name.

```bash
graft src/appy
include version main.py requirements.txt
global-exclude *.py[cod] __pycache__ *.so Dockerfile.* .dockerignore
```

To read more about MANIFEST.in see the official docs - [Using MANIFEST.in](https://packaging.python.org/guides/using-manifest-in/)

### The difference between __install\_packages__ and __requirements.txt__

- **[install_requires](https://github.com/unfor19/python-project/blob/master/setup.cfg#L7-L9)**: An abstraction of the required packages, without constraining to a specific version, but only setting the minimum required version, for example, `requests>=2.24.0`
- **[requirements.txt](https://github.com/unfor19/python-project/blob/master/requirements.txt)**: Constraining the required packages to a specific version for perfect compatibility. This is good for a package that is deployed as an application, for example, a Django web application. An example of how to constrain to a specific version `requests==2.24.0`


### Build A Package

Once your project is ready to be built, execute the following command

```bash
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

The following Bash script will search for `*.whl` in `dist/`, there should be only one file. If you're building for a specific operating system, like macOS, Windows, or Linux, then change `*.whl` to `*{SPECIFIC_OS_NAME}*.whl`. The `{}` represents the name of the `*.whl` file that was found and `\;` means it's the end of an `-exec`.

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
  - Read more about the available Python CLI frameworks in this great blog post - [Building Beautiful Command Line Interfaces with Python](https://codeburst.io/building-beautiful-command-line-interfaces-with-python-26c7e1bb54df)
