## Goal

Going over a Python project structure, up to a point where you are able to create a Python package.

## Getting Started

We'll go through each file and directory of this project.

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


### [main.py](https://github.com/unfor19/python-project/blob/master/main.py) and [src/appy/\_\_main\_\_.py](https://github.com/unfor19/python-project/blob/master/src/appy/__main__.py)

The **[main.py](https://github.com/unfor19/python-project/blob/master/main.py)** file enables running the application as a module from the source code. It's possible to run a module from another module with [runpy](https://docs.python.org/3/library/runpy.html), which is great since this package is shipped with Python so no installation is required.

The file which declares `appy` as a module is [src/appy/\_\_main\_\_.py](https://github.com/unfor19/python-project/blob/master/src/appy/__main__.py), and the path from `main.py` to appy is `src.appy`.

See examples below

```bash
# Excuting as a script - works as long as there are no relative imports of parent packages
# main.py uses runpy on src.appy > invokes __main__.py
(python-project) $ python main.py
My Path: python-project/main.py
Created the file: /Users/meirgabay/python-project/meirg-ascii.txt  Insert your name: willy wonka

Hello Willy Wonka, here's the cat fact of the day:
Jaguars are the only big cats that don't roar.

# Excuting as a module - works because of the __main__.py file
# invokes __main__.py
(python-project) $ python -m src.appy
My Path: python-project/src/appy/__main__.py  Created the file: /Users/meirgabay/python-project/meirg-ascii.txt
Insert your name: willy wonka
Hello Willy Wonka, here's the cat fact of the day:

A cat has more bones than a human being; humans have 206 and the cat has 230 bones.
```


### [src/](https://github.com/unfor19/python-project/tree/master/src/)

Contains packages (directories with `__init__.py`) and modules (`*.py`). This is also where you store files that you want to include in the package, such as `*.jpg`, `*.json`, etc. More about it in the next section - `MANIFEST.in`

You might be wondering why the only thing you see under `src/` is [appy/](https://github.com/unfor19/python-project/tree/master/src/appy), and I'm glad that you find it interesting. I truly do.

It's very tricky to include `__main__.py` when your application package is in the project's root dir `project-dir/appy`. Using this structure `project-dir/src/appy` guarantees that the file `__main__.py` will be included in the package. This is considered as a [Best Practice](https://github.com/pypa/sampleproject) by [PyPa](https://www.pypa.io/en/latest/).


### [MANIFEST.in](https://github.com/unfor19/python-project/blob/master/MANIFEST.in)

This file is optional and is relevant only if you want to include non-Python files in your package. For example, in this project, we have the file [src/appy/assets/meirg-logo.jpg](https://github.com/unfor19/python-project/blob/master/src/appy/assets/meirg-logo.jpg), this file is included in the package because it matched the expressions that were declared in [MANIFEST.in](https://github.com/unfor19/python-project/blob/master/MANIFEST.in), the exact pattern is `graft src/appy`

The below snippet is a very simple and generic implementation that should fit most Python packages. To apply it in your Python package, replace `appy` with your package's name.

```bash
graft src/appy
include version main.py requirements.txt
global-exclude *.py[cod] __pycache__ *.so Dockerfile.* .dockerignore
```

To read more about MANIFEST.in see the official docs - [Using MANIFEST.in](https://packaging.python.org/guides/using-manifest-in/)


###  [version](https://github.com/unfor19/python-project/blob/master/version)

The source of truth of the package's version. This value is updated automatically by a CI/CD process, more on that in the next blog posts. Its initial value is`0.0.1`.


### [src/appy/\_\_init\_\_.py](https://github.com/unfor19/python-project/blob/master/src/appy/__init__.py) and `src/appy/*/__init__.py` 

When creating a Python package with [setuptools](https://pypi.org/project/setuptools/), you'll need to add `__init__.py` to all of the `packages`, so the function [find_packages](https://setuptools.readthedocs.io/en/latest/userguide/package_discovery.html?highlight=find_packages#using-find-or-find-packages) will be able to automatically import them. Read more about it here in the docs - [Listing whole packages](https://docs.python.org/3/distutils/setupscript.html#listing-whole-packages).

The main purpose of [src/appy/\_\_init\_\_.py](https://github.com/unfor19/python-project/blob/master/src/appy/__init__.py) file is to define the `__version__` attribute of your package. This step will be covered in the following sections.


### [setup.cfg](https://github.com/unfor19/python-project/blob/master/setup.cfg) and [setup.py](https://github.com/unfor19/python-project/blob/master/setup.py)

The file [setup.cfg](https://github.com/unfor19/python-project/blob/master/setup.cfg) contains the package's **static** metadata, which includes all the information and instructions that are required by `pip` to install your package. The purpose of [setup.py](https://github.com/unfor19/python-project/blob/master/setup.py) is to generate metadata values **dynamically**, or perform a special task during build time. In this project, these are the tasks that [setup.py](https://github.com/unfor19/python-project/blob/master/setup.py) is doing during build time:
- Getting the package version from [version](https://github.com/unfor19/python-project/blob/master/version) file - this file is updated automatically as part of the CI/CD process, more on that in the next blog posts
- Update [src/appy/\_\_init\_\_.py](https://github.com/unfor19/python-project/blob/master/src/appy/__init__.py) to the current package version
- Set the attributes `version` and `download_url` dynamically, according to the [version](https://github.com/unfor19/python-project/blob/master/version)

The important thing to remember here - `setup.py` and `setup.cfg` complement each other, so you shouldn't maintain the same attribute in both files. The separation should be according to the attribute, if it's never going to change then set it in `setup.cfg`, if the attribute has a dynamic value then it should be set in `setup.py`.
To learn more about [setup.cfg](https://github.com/unfor19/python-project/blob/master/setup.cfg) and [setup.py](https://github.com/unfor19/python-project/blob/master/setup.py), go over them, I've added a bunch of comments in these files.

#### Package Discovery

The best way to automatically discover packages in the project (root dir) is to add the `__init__.py` file to every directory that is considered as a package. By doing so, we can use the `options.packages.find` in [setup.cfg](https://github.com/unfor19/python-project/blob/master/setup.cfg#L14-L24).

The below snippet instructs [setuptools](https://setuptools.readthedocs.io/en/latest/userguide/quickstart.html?highlight=options.packages.find#automatic-package-discovery) to search in the [src](https://github.com/unfor19/python-project/tree/master/src/) directory, for `__init__.py` files. If a directory contains the `__init__.py` file, then it's considered as a package.

```bash
### Keep the same structure, Should NOT be changed
### Remember - create __init__.py in each directory that is a package
# [options] <--- we're here
packages = find:package_dir =    =srcinclude_package_data = True

[options.packages.find]
where = src
### ------------------------------------------------------------------```
```

### [requirements.txt](https://github.com/unfor19/python-project/blob/master/requirements.txt)

A list of packages including version constraints, that are required for **running** the package. This file is usually generated in a [Python Virtual Environment](https://docs.python.org/3/tutorial/venv.html), by executing the following command

```bash
$ (python-project) pip freeze > requirements.txt
```

#### The difference between __install\_packages__ and __requirements.txt__

- **[install_requires](https://github.com/unfor19/python-project/blob/master/setup.cfg#L7-L9)**: An abstraction of the required packages, without constraining to a specific version, but only setting the minimum required version, for example, `requests>=2.24.0`
- **[requirements.txt](https://github.com/unfor19/python-project/blob/master/requirements.txt)**: Constraining the required packages to a specific version for perfect compatibility. This is good for a package that is deployed as an application, for example, a Django web application. An example of how to constrain to a specific version `requests==2.24.0`


### [pyproject.toml](https://github.com/unfor19/python-project/blob/master/pyproject.toml)

In this file we declare which build tools, such as [setuptools](https://pypi.org/project/setuptools/) and [wheel](https://pypi.org/project/wheel/), are required for **building** this project. Read more about it in  [What the heck is pyproject.toml](https://snarky.ca/what-the-heck-is-pyproject-toml/) and [PEP 518](https://www.python.org/dev/peps/pep-0518/)


### [README.md](https://github.com/unfor19/python-project/blob/master/README.md)

The contents of this file will appear both in GitHub (or any other git host) and PyPi.


### [tests/](https://github.com/unfor19/python-project/tree/master/tests)

It's a great practice to write tests during the development process. This way you can check that you haven't broken anything. Each time that I add a new feature, I add tests, even though it sounds like an overkill, it's totally worth it. 

In this project, I'm using the built-in package [unittest](https://docs.python.org/3/library/unittest.html) to test my application.


### [scripts/](https://github.com/unfor19/python-project/tree/master/scripts)

Scripts that are not specifically related to the source code. These scripts are usually written in Bash, Python, Go or any other scripting language. In this project, we have two scripts

- **[scripts/version_validation.sh](https://github.com/unfor19/python-project/blob/master/scripts/version_validation.sh)**: Makes sure that the provided release version accommodates with [PEP 440 - Version Identification and Dependency Specification](https://www.python.org/dev/peps/pep-0440/). It's being used as part of the CI/CD process, more on that in the next blog posts.
- **[scripts/gh_create_release.sh](https://github.com/unfor19/python-project/blob/master/scripts/gh_create_release.sh)**: Create a new GitHub release via command-line (terminal).


### CI/CD, git And Docker Related

We'll cover the use of each file in the next blog posts.

- **[Dockerfile](https://github.com/unfor19/python-project/blob/master/Dockerfile)**: The recipe for creating a Docker image of the package.
- **[.github/](https://github.com/unfor19/python-project/blob/master/.github)**: Contains [GitHub Actions workflows](https://docs.github.com/en/free-pro-team@latest/actions/learn-github-actions).
- **[.gitignore](https://github.com/unfor19/python-project/blob/master/.gitignore)**: Specifies intentionally untracked files that Git should ignore. More about in the [git-scm](https://git-scm.com/docs/gitignore)
- **[.dockerignore](https://github.com/unfor19/python-project/blob/master/.dockerignore)**: Same as `.gitignore` but for Docker build context.


## References

- Well-structured Python projects  
  - [sampleproject](https://github.com/pypa/sampleproject) - the official Python sample project
  - [Django](https://github.com/django/django) - a complex Python project
  - [requests](https://github.com/psf/requests) - a non-complex Python project
- Frameworks for creating a Python CLI 
  - The [Click Framework](https://click.palletsprojects.com/en/7.x/) is amazing! I used it in [githubsecrets](https://github.com/unfor19/githubsecrets) and [frigga](https://github.com/unfor19/frigga)
  - Read more about the available Python CLI frameworks in this great blog post - [Building Beautiful Command Line Interfaces with Python](https://codeburst.io/building-beautiful-command-line-interfaces-with-python-26c7e1bb54df)