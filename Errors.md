# Welcome to the errors page
Here you can find the most common errors when installing and using the wonderwords module.

## Table of contents
* [Could not find a version that satisfies the requirement wonderwords-mrmaxguns](#Could-not-find-a-version-that satisfies-the-requirement-wonderwords-mrmaxguns)

***
## Could not find a version that satisfies the requirement wonderwords-mrmaxguns
### Error message:
```
pip install -i https://test.pypi.org/simple/ wonderwords-mrmaxguns
Collecting wonderwords-mrmaxguns
  Cache entry deserialization failed, entry ignored
  Could not find a version that satisfies the requirement wonderwords-mrmaxguns (from versions: )
No matching distribution found for wonderwords-mrmaxguns
```
### Solution
1. Make sure you have met all of the requirements:
    * At least python 3.6
    * The random module (usually in the python standard library)
    * importlib_resources OR importlib.resources (check README.md)
2. Make sure you are installing this with python 3. If your default version isn't python 3, try installing with this command:

```pip3 install -i https://test.pypi.org/simple/ wonderwords-mrmaxguns```

3. Contact us: [@mrmaxguns](https://github.com/mrmaxguns), if the error persists
