## Requirements
1. `dist/` directory - contains the artifacts of `sdist` and `bdist_wheel`, see [Create A Package](https://github.com/unfor19/python-project/wiki/create-a-package)
1. [PyPi account](https://pypi.org/account/register/) - to host the package
1. [twine](https://twine.readthedocs.io/en/latest/#why-should-i-use-this) - use this tool for publish packages to PyPi
   ```
   $ pip install -U twine
   ```

## Getting Started

1. Generate an API token for PyPi
   - [Login to PyPi](https://pypi.org/account/login/) > **Account Settings** > **[Add API Token](https://pypi.org/manage/account/token/)**
   - **Token name**: `temp-global`
   - **Scope**: `Entire account (all projects)`
   - Click **Add token**
   - Save the token in a safe place, we'll use it in the next step
1. Publish to PyPi with twine
   ```
   $ twine upload dist/*
   username: __token__   # <-- this is the username when using a token, do NOT use your username
   password: pypi-your_token...
   ```
1. Create an API token and scope it to the newly published package - replace `appy` with the package name
   - [Login to PyPi](https://pypi.org/account/login/) > **Account Settings** > **[Add API Token](https://pypi.org/manage/account/token/)**
   - **Token name**: `appy`
   - **Scope**: `appy`
   - Click **Add token**
   - Save the token in a safe place, we'll get to that
1. Remove `temp-global` API token - we don't need it anymore
   - [Login to PyPi](https://pypi.org/account/login/) > **Account Settings**
   - Next to `temp global` > Click **Options** > Click **Remove token**
