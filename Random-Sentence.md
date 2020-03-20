# The random_sentence Sub-module
The random_sentence sub-module is the newest module and so far only has one function in the random_sentence class. This sub-module deals with randomly generating sentences. We are working toward making them more advanced and grammatically correct rather than using a sentence template. This page contains information on how to import this sub-module as well as how to use the functions in it.

***
## Table of contents
* [Import](#Import)
* [bare_bone_sentence()](#bare_bone_sentence)

***
## Import
Before use, make sure to import this sub-module. Do so in the following way:
```python
from wonderwords import random_sentence
```
Another way you can do this is:
```python
import wonderwords.random_sentence
```

***
## bare_bone_sentence()
The bare_bone_sentence function randomly generates a sentence composed of one article, a noun and a verb such as: The dog pouts.
### Syntax
```python
bare_bone_sentence()
```
### Parameters
None
### Returns
A bare bone sentence with a noun, verb and article.
### Example
```python
from wonderwords import random_sentence
english_sentence = random_sentence.random_sentence()

# Set variable random_bare_bone_sentence to a randomly generated bare bone sentence
random_bare_bone_sentence = english_sentence.bare_bone_sentence()
```