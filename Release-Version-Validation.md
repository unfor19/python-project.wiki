## Release Version Validation

Following [PEP 440 -- Version Identification and Dependency Specification](https://www.python.org/dev/peps/pep-0440/), it's important to check the semantics of the release version before publishing to PyPi.

I've created [scripts/version_validation.sh](https://github.com/unfor19/python-project/blob/master/scripts/version_validation.sh), which makes sure that the release version is according to PEP 440. Here is the regular expression
```bash
^[0-9]{1,}(\.[0-9]*)*(\.(a|b|rc)[0-9]{1,}|(\.post[0-9]{1,})|(\.dev[0-9]{1,})){0,1}$
```

An online example including tests is available at https://regexr.com/5fb9q