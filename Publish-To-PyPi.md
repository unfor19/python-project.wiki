## Goal

Publishing a Python package to PyPi and Test-PyPi.

## Requirements
1. `dist/` directory - contains the artifacts of `sdist` and `bdist_wheel`, see [Build A Package](https://github.com/unfor19/python-project/wiki/build-a-package)
1. [PyPi account](https://pypi.org/account/register/) - to host the Python package
1. [twine](https://twine.readthedocs.io/en/latest/#why-should-i-use-this) - A CLI for publishing Python packages to PyPi
   ```
   $ pip install -U twine
   ```

## Getting Started

### Publish To PyPi

1. Generate an API token for PyPi
   - [Login to PyPi](https://pypi.org/account/login/) > **Account Settings** > **[Add API Token](https://pypi.org/manage/account/token/)**
   - **Token name**: `temp-global`
   - **Scope**: `Entire account (all projects)`
   - Click **Add token**
   - Save the token in a safe place, we'll use it in the next step
1. Publish to PyPi with twine - the username should be hardcoded to `__token__`, do **NOT** use your username
   ```
   $ twine upload --username __token__ dist/*
   password: pypi-your_token...
   ```
1. Create an API token and set its scope to the newly published package - replace `appy` with the package name
   - [Login to PyPi](https://pypi.org/account/login/) > **Account Settings** > **[Add API Token](https://pypi.org/manage/account/token/)**
   - **Token name**: `appy`
   - **Scope**: `appy`
   - Click **Add token**
   - Save the token in a safe place, we'll get to that
1. Remove `temp-global` API token - we don't need it anymore
   - [Login to PyPi](https://pypi.org/account/login/) > **Account Settings**
   - Next to `temp global` > Click **Options** > Click **Remove token**
1. Install the package from PyPi
   ```
   $ pip install --upgrade --force-reinstall --no-deps YOUR_PACKAGE_NAME
   ```
   **NOTE**: If you have previously installed the package in development mode, you might want to add `--upgrade` to upgrade to the latest version, `--force-reinstall` to re-install version 0.0.1, or any other existing version, and  `--no-deps` will prevent re-installing dependencies

### Publish To Test-PyPi

In some cases, you'll want to publish the package to a testing environment before distributing it to your end-users.

Test-PyPi to the rescue!
> a separate instance of the Python Package Index that allows you to try distribution tools and processes without affecting the real index.

1. Register for [Test-PyPi](https://test.pypi.org/account/register/)
1. Do the same process as in `Publish to PyPi`, and add to twine's upload command the `--repository testpypi` flag
   ```
   $ twine upload --username __token__ --repository testpypi dist/*
   password: pypi-your_token...
   ```
1. Install the package from Test PyPi
   ```
   $ pip install --upgrade --force-reinstall --no-deps --index-url https://test.pypi.org/simple/ YOUR_PACKAGE_NAME
   ```
   **NOTE**: Don't let it fool you, the string `simple/` is part of the URL, it's not part of the example so don't omit it

### Using A CI/CD Service

In the previous sections, the upload was done by using prompts. We should skip prompts when using an automated process such as CI/CD. There are several ways to do so, here's how I do it

1. Create two secrets in your CI/CD service (GitHub Actions, drone.io, CircleCi, etc.)
   - **PIP_USERNAME**: `__token__`
   - **PIP_PASSWORD**: `pypi-your_token...`
1. Step the pipeline in your CI/CD service to be triggered by [release](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/managing-releases-in-a-repository) (edited or published)
1. Add the **Publish to PyPi** step to your pipeline. Here's a snippet from [GitHub Actions](https://github.com/unfor19/python-project/blob/master/.github/workflows/release.yml)
```yaml
      steps:
      - name: Build # omitted build step of sdist and bdist_wheel
      - name: Publish to PyPi
        env:
          RELEASE_REF: ${{ github.ref }} # varies between different CI/CD services
          TWINE_USERNAME: ${{ secrets.PIP_USERNAME }}
          TWINE_PASSWORD: ${{ secrets.PIP_PASSWORD }}
          TWINE_NON_INTERACTIVE: true
        run: |
          RELEASE_VERSION=$(echo "$RELEASE_REF" | sed "s|refs\/tags\/v||g")
          [[ $RELEASE_VERSION = *.*.* ]] && twine upload ./dist/* || true
```

## Release Version Validation

Following [PEP 440 -- Version Identification and Dependency Specification](https://www.python.org/dev/peps/pep-0440/), it's important to check the semantics of the release version before publishing to PyPi.

I've created [scripts/version_validation.sh](https://github.com/unfor19/python-project/blob/master/scripts/version_validation.sh), which makes sure that the release version is according to PEP 440.

The required pattern
```bash
[N!]N(.N)*[{a|b|rc}N][.postN][.devN]
```

To check whether the provided version matches this pattern, with a regular expression

```bash
^[0-9]+(\.[0-9]*)*(\.[0-9]+(a|b|rc)|(\.post)|(\.dev))*[0-9]+$
```

An online example including tests is available at https://regexr.com/5fb9q

### Explaining The Regular Expression

We'll go over it bit by bit

- `^[0-9]+` - String must **start** `^` with at least one or more `+` digits `[0-9]`. Matching patterns: `0`, `23`, `200`
- `(...)*` - This group `()` can repeat zero to infinite times `*`
- `\.[0-9]*` - The previous group must start with `.` (`\` backslash escapes `.`), and zero to infinite number `*` of digits `[0-9]`. Matching patterns: `.`, `.1`, `.23`
- `(...)*` - This group `()` can repeat zero to infinite times `*`
- `\.[0-9]+(a|b|rc)` or `\.post` or `\.dev` - The previous group must match **one** of the following patterns: `.1a`,  `.1b`, `.1rc`, `.post`, `.dev`
- `[0-9]+$` - String must **end** (`$`) with at least one digit. Matching patterns: `3`, `03`, `92`

### Matching Patterns

[PyPa - Packaging and distributing projects](https://packaging.python.org/guides/distributing-packages-using-setuptools/#choosing-a-versioning-scheme)

```bash
1.2.0.dev1  # Development release
1.2.0a1     # Alpha Release
1.2.0b1     # Beta Release
1.2.0rc1    # Release Candidate
1.2.0       # Final Release
1.2.0.post1 # Post Release
15.10       # Date based release
23          # Serial release
```

### Thoughts

- Why have I used `[0-9]` instead of `\d`? - I found out the hard way that some versions of Bash don't support `\d`, so sticking with `[0-9]` is better
- Initially, I used `(?<=[0-9])` at the end of the string, instead of `[0-9]+$`. And again, I found out the hard way that [positive lookbehind](https://www.regular-expressions.info/lookaround.html#lookbehind) is not supported in some versions of Bash. Also, it's better to keep it simple, using positive lookahead might look weird to future you



## References

- [Using Test-PyPi](https://packaging.python.org/guides/using-testpypi/)
