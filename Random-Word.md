# The random_word sub-module
## Table of contents
* Import
* word()
* words_list()
* starts_with()


***
## Import
To import random_word:
```python
import wonderwords.random_word
```
Or
```Python
from wonderwords import random_word
```

***
## word()
The word() function returns a random English word:
```python
my_word = random_word()
# Returns a random word
a_random_word = my_word.word()
```
or just:
```python
# Returns a random word
a_random_word = random_word().word()
```

***
## words_list()
The words_list(**number_of_words**) function returns a list of random words.
1. The first parameter is the amount of words in the list
```python
my_word = random_word()
# Returns a list of 5 random words:
list_of_five_words = my_word.words_list(5)
```
Alternatively, the shorter way:
```python
# Returns list of 5 random words
list_of_five_words = random_word().words_list(5)
```

***
## starts_with()
The function starts_with(**letter_the_word_starts_with**) returns a random word that starts with the letter you pass as a parameter.
1. The first parameter is the letter of the random word you want it to start with
```python
my_word = random_word()
# Random word that starts with c
random_word_that_starts_with_c = my_word.stars_with('c')
```
or the shorter way:
```python
random_word_that_starts_with_c = random_word().starts_with('c')