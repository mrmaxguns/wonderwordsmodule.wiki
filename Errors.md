# Welcome to the errors page
Here you can find the most common errors when installing and using the wonderwords module.

## Table of contents
* [Could not find a version that satisfies the requirement wonderwords-mrmaxguns](#could-not-find-a-version-that-satisfies-the-requirement-wonderwords-mrmaxguns)
* [Requirement already satisfied wonderwords-mrmaxguns in ...](#requirement-already-satisfied-wonderwords-mrmaxguns)
* [ModuleNotFoundError: No module named 'wonderwords'](#modulenotfounderror-no-module-named-wonderwords)
* [Other errors](#other-errors)

***
## Could not find a version that satisfies the requirement wonderwords-mrmaxguns

### Error message:
If you get an error similar to this one:
```
$ pip install -i https://test.pypi.org/simple/ wonderwords-mrmaxguns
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

***
## Requirement already satisfied: wonderwords-mrmaxguns

### Error message
If the last line of the shell looks similar to this:
```
Requirement already satisfied: wonderwords-mrmaxguns in /home/maxim/.local/lib/python3.6/site-packages (1.0.3)
```

### Solution
1. Look at the last number (the version number). If the version number is ```1.0.3``` you already have the latest version installed, and you are done. Otherwise, proceed to step 2.
2. If the version is less than ```1.0.3``` you can install the latest version in the following way:

```pip install -i https://test.pypi.org/simple/ wonderwords-mrmaxguns==1.0.3```

3. Contact us: [@mrmaxguns](https://github.com/mrmaxguns), if the error persists

***
## ModuleNotFoundError: No module named 'wonderwords'

### Error message
If the error in your python interpreter looks like this:
```python
Traceback (most recent call last):
  File "<pyshell#0>", line 1, in <module>
    import wonderwords
ModuleNotFoundError: No module named 'wonderwords'
```

### Solution
1. Make sure you imported it correctly:
```import wonderwords``` or ```from wonderwords import random_word``` or ```import wonderwords.random_word```
2. Make sure you installed the latest version of wonderwords:
```pip install -i https://test.pypi.org/simple/ wonderwords-mrmaxguns==1.0.3```
3. Contact us: [@mrmaxguns](https://github.com/mrmaxguns), if the error persists

## AttributeError: module 'wonderwords.random_word' has no attribute ...

### Error message:
If your error message is similar to this:
```python
Traceback (most recent call last):
  File "<pyshell#2>", line 1, in <module>
    random_word.word()
AttributeError: module 'wonderwords.random_word' has no attribute 'word'
```

### Solution
1. Make sure you created an object using the class. For example:
```python
from wonderwords import random_word

# Create an object called w:
w = random_word.random_word()

# Create a random word:
w.word()
```
3. Contact us: [@mrmaxguns](https://github.com/mrmaxguns), if the error persists


### Other errors
1. Make sure you are installing the latest version with python 3:

```pip3 install -i https://test.pypi.org/simple/ wonderwords-mrmaxguns==1.0.3```

2. Make sure you are correctly importing and using the module (see the documentation)

3. Contact us: [@mrmaxguns](https://github.com/mrmaxguns), if the error persists
