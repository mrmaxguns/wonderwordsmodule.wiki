# The random_sentence class
The random_sentence class allows you to easily generate random sentences. So far there is only one function available:
* **bare_bone_sentence()** is a function that generates a two-word sentence (minus articles) with one noun and one verb.

## Table of contents
* [Import](#Import)
* [bare_bone_sentence()](#bare_bone_sentence)


***
## Import
To import random_sentence:
```python
import wonderwords.getword.random_sentence
```
Or
```Python
from wonderwords.getword import random_sentence
```

***
## bare_bone_sentence()
The function bare_bone_sentence returns a randomly generated sentence made up of one noun and one verb (plus articles). Usage:
```python
my_sentence = random_sentence()
# Returns a random bare-bone sentence
bare_bone_sentence = my_sentence.bare_bone_sentence()
```
Or can be used alternatively:
```python
# Returns a bare-bone sentence
bare_bone_sentence = random_sentence().bare_bone_sentence()
```