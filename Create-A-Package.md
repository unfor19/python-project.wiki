### Which tools are available for creating a Python package?

- The most common ones are [setuptools](https://setuptools.readthedocs.io/en/latest/) and [wheel](https://wheel.readthedocs.io/en/stable/)
- To read more about the differences between them - [Wheel vs Egg](https://packaging.python.org/discussions/wheel-vs-egg/) and [What Are Python Wheels and Why Should You Care?](https://realpython.com/python-wheels/)
- My preference is to use wheel. The main reasons - 
  - Compiles a single `.whl` file, which is essentially a ZIP file of the whole application. Meaning we're not installing from source code, but from a "slim distributed package"
  - It's much faster than installing from source (setuptools)
  - wheel's artifacts are much smaller
  - Read more about [wheel's advantages](https://realpython.com/python-wheels/#advantages-of-python-wheels)

### How do I start creating a package?

There are many tutorials out there, this is a TL;DR version of how to do it

- You need `setuptools` and `wheel` installed - `pip install -U setuptools wheel`
- Create a [version](https://github.com/unfor19/python-project/blob/master/version) file and set its initial value to `0.0.1`
- Create a [README.md](https://github.com/unfor19/python-project/blob/master/README.md) file, this will appear both in GitHub (or any other git host) and PyPi. See [githubsecrets](https://pypi.org/project/githubsecrets)'s README in PyPi
- Create a [setup.py](https://github.com/unfor19/python-project/blob/master/setup.py) - I'll explain more about it in the next question
- Create a [setup.cfg](https://github.com/unfor19/python-project/blob/master/setup.cfg) - I use it only for setuptools that the long description should be my README file and it's written in MarkDown language
- Once everything is set in `setup.py` and `setup.cfg`, run `python setup.py sdist bdist_wheel`

### What's `setup.py`? How do I use it?

- See this project's [setup.py](https://github.com/unfor19/python-project/blob/master/setup.py), we'll go through it
- First step is to read the `README` and `version`, so we can inject them to `setuptools`
- The `setup`! I'll go over the things that may not be so clear
- `packages` - a list of **your project's** packages. You can either name them one by one like I did, or use the `find_packages()` function, which relies on the fact you put `__init__.py` in each directory which is a package, your call.
- `include_package_data` - for adding [non-code files](https://python-packaging.readthedocs.io/en/latest/non-code-files.html), this also means you should add a `MANIFEST.in` file, I like to keep it `True`, just in case I need to add files in the future
- `url` - In PyPi it will be the HomePage of the package, usually it's a link to your GitHub repository
- `download_url` - 
- `entry_points` - relevant for a CLI package only, if your package is only imported then there's no need for that
- `install_requires` - I like to maintain the requirements **manually** - each package that is added to the project is a big deal, so **I don't parse/generate** my `requirements.txt` file

### What are `sdist` and `bdist_wheel`?

- `sdist` - you're creating `setuptools` artifacts - install from source code
- `bdist_wheel` - you're creating a `wheel` artifact - a single `.whl` file

### Why do I need both `sdist` and `bdist_wheel`? I thought I should use only `wheel`

- You are right, `wheel` is the preferred way of installing Python packages, and even `pip` prefers to install a package from its `wheel`
- Still didn't answer, why `sdist`? If the installation from `wheel` fails, for any reason, then `pip` falls back and installs from source code (setuptools)

### Is there a way to force pip to use `wheel`?

- Yes - `pip install --only-binary :all: numpy`
- `--only-binary` - attempts to install from `wheel`
- `:all:` - enables fallback to source code installation (setuptools)


