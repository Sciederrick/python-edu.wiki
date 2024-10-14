# Data Structures

All data structures are instances of the `object` class. This is because **Python is an object-oriented language** where everything, including built-in data types and data structures, is implemented as an object.

Everything is an Object: Whether it’s a number, string, list, tuple, set, dictionary, or even a function, everything in Python is an object that is either directly or indirectly derived from the base class object.

Built-in Data Structures: Lists, tuples, sets, dictionaries, etc., are all classes internally, and their instances are objects of those classes.


```python
my_list = [1, 2, 3]
print(isinstance(my_list, object))  # Output: True

my_dict = {"key": "value"}
print(isinstance(my_dict, object))  # Output: True

num = 42 # integers, floats, double
print(isinstance(num, object))  # Output: True

my_string = "Hello"
print(isinstance(my_string, object))  # Output: True

def my_function():
    pass

print(isinstance(my_function, object))  # Output: True
```

    True
    True
    True
    True
    True


## 1. Strings

Python has a built-in string class named `str` with many handy features.
- Its value can be represented by `"value"` or `'value'` or `"""value"""`
- Python strings are **immutable** which means they cannot be changed after they are created
- Python strings are regarded as a **sequence of chars** but Python does not have a separate scalar **char** type.


```python
  s = 'hi'
  print(s[1])          ## i
  print(len(s))        ## 2
  print(s + ' there')  ## hi there
  pi = 3.14
  ##text = 'The value of pi is ' + pi      ## NO, does not work
  text = 'The value of pi is '  + str(pi)  ## yes

  raw = r'this\t\n and that'

  # this\t\n and that
  print(raw)

  multi = """It was the best of times.
  It was the worst of times."""

  # It was the best of times.
  #   It was the worst of times.
  print(multi)
```

    i
    2
    hi there
    this\t\n and that
    It was the best of times.
    It was the worst of times.


## String Methods

- s.lower(), s.upper() 
- s.strip() 
- s.isalpha()/s.isdigit()/s.isspace()
- s.startswith('other'), s.endswith('other')
- s.find('other')
- s.replace('old', 'new')
- s.split('delim')
- delimiter.join(list)


```python
"jane doe".split(' ')
```




    ['jane', 'doe']



## String Slices

![](https://github.com/Sciederrick/python-edu/blob/main/string-slices.png)
Applies to strings and lists. The slice s[start:end] is the elements beginning at start and extending up to but not including end. Suppose we have s = "Hello"
"Hello"
- s[1:4] is 'ell' -- chars starting at index 1 and extending up to but not including index 4
- s[1:] is 'ello' -- omitting either index defaults to the start or end of the string
- s[:] is 'Hello' -- omitting both always gives us a copy of the whole thing (this is the pythonic way to copy a sequence like a string or list)
- s[1:100] is 'ello' -- an index that is too big is truncated down to the string length
- s[-1] is 'o' -- last char (1st from the end)
- s[-4] is 'e' -- 4th from the end
- s[:-3] is 'He' -- going up to but not including the last 3 chars.
- s[-3:] is 'llo' -- starting with the 3rd char from the end and extending to the end of the string.
- `s[:n] + s[n:] == s`. This works even for n negative or out of bounds. Or put another way s[:n] and s[n:] always partition the string into two string parts, conserving all the characters.

## String Formatting

One neat thing python can do is automatically convert objects into a string suitable for printing.

Two built-in ways to do this are formatted string literals, also called "f-strings", and invoking str.format().


```python
  value = 2.791514
  print(f'approximate value = {value:.2f}')  # approximate value = 2.79

  car = {'tires':4, 'doors':2}
  print(f'car = {car}') # car = {'tires': 4, 'doors': 2}
```

    approximate value = 2.79
    car = {'tires': 4, 'doors': 2}



```python
address_book = [{'name':'N.X.', 'addr':'15 Jones St', 'bonus': 70},
  {'name':'J.P.', 'addr':'1005 5th St', 'bonus': 400},
  {'name':'A.A.', 'addr':'200001 Bdwy', 'bonus': 5},]

for person in address_book:
    print(f'{person["name"]:8} || {person["addr"]:20} || {person["bonus"]:>5}')

# Split the line into chunks, which are concatenated automatically by Python
text = (
"\n"
"%d little pigs come out, "
"or I'll %s, and I'll %s, "
"and I'll blow your %s down."
% (3, 'huff', 'puff', 'house'))
print(text)
```

    N.X.     || 15 Jones St          ||    70
    J.P.     || 1005 5th St          ||   400
    A.A.     || 200001 Bdwy          ||     5
    
    3 little pigs come out, or I'll huff, and I'll puff, and I'll blow your house down.


[String formatting reference](https://docs.python.org/3/library/string.html#formatspec)


```python
print('\nHello\nWorld\n!')

print(r'\nHello\nWorld\n!') # Python should not process the string
# Would be useful when composing a pattern for regular expressions, 
# or when passing raw text to an API or another process such as the cmd/terminal

print(b'Hello World!')

# Cryptographic functions and hashing algorithms (such as SHA-256, MD5) work with byte strings. You need to convert your data into bytes before hashing or encryption.
```

    
    Hello
    World
    !
    \nHello\nWorld\n!
    b'Hello World!'


The default string representation in Python3 is unicode. This allows for multi-lingual support.

![](https://github.com/Sciederrick/python-edu/blob/main/unicode-lookup.png)

Let’s say you're typing the letter 'A' in a text editor:

**Keyboard Input:** The keyboard sends the binary sequence 01000001 to the computer.
Text Editor: The text editor uses ASCII/Unicode encoding to interpret that binary sequence as the letter 'A', not the number 65.
If you’re working with raw data (for example, inside a binary file or a network protocol), whether the bits represent letters, numbers, or other types of data depends on how the software or system interprets those bits. This is why file formats and protocols need strict definitions.


## If Statement


```python
# Falsy values: 0, None, empty list, empty dictionary, empty string
time_hour = 10
mood = 'sleepy'
if time_hour >= 0 and time_hour <= 24:
    print('Suggesting a drink option...')
    if mood == 'sleepy' and time_hour < 10:
      print('coffee')
    elif mood == 'thirsty' or time_hour < 2:
      print('lemonade')
    else:
      print('water')
```

    Suggesting a drink option...
    water


**Problem: Reverse Words in a String**
    
Given an input string s, reverse the order of the words.

A word is defined as a sequence of non-space characters. The words in s will be separated by at least one space.

Return a string of the words in reverse order concatenated by a single space.

Note that s may contain leading or trailing spaces or multiple spaces between two words. The returned string should only have a single space separating the words. Do not include any extra spaces.

 
```Markdown
Example 1:

Input: s = "the sky is blue"
Output: "blue is sky the"
Example 2:

Input: s = "  hello world  "
Output: "world hello"
Explanation: Your reversed string should not contain leading or trailing spaces.
Example 3:

Input: s = "a good   example"
Output: "example good a"
Explanation: You need to reduce multiple spaces between two words to a single space in the reversed string.
 

Constraints:

1 <= s.length <= 104
s contains English letters (upper-case and lower-case), digits, and spaces ' '.
There is at least one word in s.

```

**Solution**

```python
    def reverse_words(s):
        """
        :type s: str
        :rtype: str
        """

        s = s.split()
        s.reverse()

        return ' '.join(s)
```

## 2. Lists

![](https://github.com/Sciederrick/python-edu/blob/main/python-list.png)


```python
colors = ['red','blue','green']
b = colors # Wrong 🟥
```

![](https://github.com/Sciederrick/python-edu/blob/main/copying-mistake.png)


```python
[1] + [2] + [3, [4,5]]
```




    [1, 2, 3, [4, 5]]



### For..in


```python
  squares = [1, 4, 9, 16]
  sum = 0
  for num in squares:
    sum += num
  print(sum)  ## 30
```

    30



```python
  list = ['larry', 'curly', 'moe']
  if 'curly' in list:
    print('yay') ## yay
```

    yay


### Range


```python
  ## print the numbers from 0 through 99
  for i in range(100):
    print(i, end=",")
```

    0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,49,50,51,52,53,54,55,56,57,58,59,60,61,62,63,64,65,66,67,68,69,70,71,72,73,74,75,76,77,78,79,80,81,82,83,84,85,86,87,88,89,90,91,92,93,94,95,96,97,98,99,

### While


```python
  ## Access every 3rd element in a list
  a = range(30)
  i = 0
  while i < len(a):
    print(a[i], end=", ")
    i = i + 3
```

    0, 3, 6, 9, 12, 15, 18, 21, 24, 27, 

### List Methods


```python
  list = ['larry', 'curly', 'moe']
  list.append('shemp')         ## append elem at end
  list.insert(0, 'xxx')        ## insert elem at index 0
  list.extend(['yyy', 'zzz'])  ## add list of elems at end
  print(list)  ## ['xxx', 'larry', 'curly', 'moe', 'shemp', 'yyy', 'zzz']
  print(list.index('curly'))    ## 2

  list.remove('curly')         ## search and remove that element
  list.pop(1)                  ## removes and returns 'larry'
  print(list)  ## ['xxx', 'moe', 'shemp', 'yyy', 'zzz']
```

    ['xxx', 'larry', 'curly', 'moe', 'shemp', 'yyy', 'zzz']
    2
    ['xxx', 'moe', 'shemp', 'yyy', 'zzz']



```python
  # Common error: note that the above methods do not *return* the modified list, they just modify the original list.
  list = [1, 2, 3]
  print(list.append(4))   ## NO, does not work, append() returns None
  ## Correct pattern:
  list.append(4)
  print(list)  ## [1, 2, 3, 4]
```

    None
    [1, 2, 3, 4, 4]



```python
  list = ['a', 'b', 'c', 'd']
  print(list[1:-1])   ## ['b', 'c']
  list[0:2] = 'z'    ## replace ['a', 'b'] with ['z']
  print(list)         ## ['z', 'c', 'd']
```

    ['b', 'c']
    ['z', 'c', 'd']


### Sorting


```python
  a = [5, 1, 4, 3]
  print(sorted(a))  ## [1, 3, 4, 5]
  print(a)  ## [5, 1, 4, 3]
```

    [1, 3, 4, 5]
    [5, 1, 4, 3]



```python
  strs = ['aa', 'BB', 'zz', 'CC']
  print(sorted(strs))  ## ['BB', 'CC', 'aa', 'zz'] (case sensitive)
  print(sorted(strs, reverse=True))   ## ['zz', 'aa', 'CC', 'BB']
```

    ['BB', 'CC', 'aa', 'zz']
    ['zz', 'aa', 'CC', 'BB']



```python
  # Custom sorting
  strs = ['ccc', 'aaaa', 'd', 'bb']
  print(sorted(strs, key=len))  ## ['d', 'bb', 'ccc', 'aaaa']
```

    ['d', 'bb', 'ccc', 'aaaa']


![](https://github.com/Sciederrick/python-edu/blob/main/python-custom-sorting.png)


```python
  ## "key" argument specifying str.lower function to use for sorting
  print(sorted(strs, key=str.lower))  ## ['aa', 'BB', 'CC', 'zz']
```

    ['aaaa', 'bb', 'ccc', 'd']



```python
  ## Say we have a list of strings we want to sort by the last letter of the string.
  strs = ['xc', 'zb', 'yd' ,'wa']

  ## Write a little function that takes a string, and returns its last letter.
  ## This will be the key function (takes in 1 value, returns 1 value).
  def MyFn(s):
    return s[-1]

  ## Now pass key=MyFn to sorted() to sort by the last letter:
  print(sorted(strs, key=MyFn))  ## ['wa', 'zb', 'xc', 'yd']
```

    ['wa', 'zb', 'xc', 'yd']



```python
  from operator import itemgetter

  # (first name, last name, score) tuples
  grade = [('Freddy', 'Frank', 3), ('Anil', 'Frank', 100), ('Anil', 'Wang', 24)]
  sorted(grade, key=itemgetter(1,0))
  # [('Anil', 'Frank', 100), ('Freddy', 'Frank', 3), ('Anil', 'Wang', 24)]

  sorted(grade, key=itemgetter(0,-1))
  #[('Anil', 'Wang', 24), ('Anil', 'Frank', 100), ('Freddy', 'Frank', 3)]
```




    [('Anil', 'Wang', 24), ('Anil', 'Frank', 100), ('Freddy', 'Frank', 3)]



[sorting docs reference](https://docs.python.org/3/howto/sorting.html#operator-module-functions)


```python
  alist = [3,2,6,7,1,9,0]
  alist.sort()            ## correct
  alist = alist.sort()    ## Incorrect. sort() returns None
```

## 3. Tuples

Fixed size, immutable grouping of elements


```python
  tuple = (1, 2, 'hi')
  print(len(tuple))  ## 3
  print(tuple[2])    ## hi
  tuple[2] = 'bye'  ## NO, tuples cannot be changed
  tuple = (1, 2, 'bye')  ## this works
```

    3
    hi



    ---------------------------------------------------------------------------

    TypeError                                 Traceback (most recent call last)

    Cell In[60], line 4
          2 print(len(tuple))  ## 3
          3 print(tuple[2])    ## hi
    ----> 4 tuple[2] = 'bye'  ## NO, tuples cannot be changed
          5 tuple = (1, 2, 'bye')


    TypeError: 'tuple' object does not support item assignment



```python
  # To create a size-1 tuple, the lone element must be followed by a comma.
  tuple = ('hi',)   ## size-1 tuple
  # The comma is necessary to distinguish the tuple from the ordinary case of putting an expression in parentheses. 
  # In some cases you can omit the parenthesis and Python will see from the commas that you intend a tuple.
```


```python
  # If the tuples are not the same size, it throws an error. 
  (x, y, z) = (42, 13, "hike")
  print(z)  ## hike
  # (err_string, err_code) = Foo()  ## Foo() returns a length-2 tuple
```

    hike


  ### List Comprehension


```python
  nums = [1, 2, 3, 4]

  squares = [ n * n for n in nums ]   ## [1, 4, 9, 16]
```


```python
  strs = ['hello', 'and', 'goodbye']

  shouting = [ s.upper() + '!!!' for s in strs ]
  ## ['HELLO!!!', 'AND!!!', 'GOODBYE!!!']
```


```python
  ## Select values <= 2
  nums = [2, 8, 1, 6]
  small = [ n for n in nums if n <= 2 ]  ## [2, 1]

  ## Select fruits containing 'a', change to upper case
  fruits = ['apple', 'cherry', 'banana', 'lemon']
  afruits = [ s.upper() for s in fruits if 'a' in s ]
  ## ['APPLE', 'BANANA']
```

## Exercise 1

### Reverse Vowels in a String

Given a string s, reverse only all the vowels in the string and return it.

The vowels are 'a', 'e', 'i', 'o', and 'u', and they can appear in both lower and upper cases, more than once.
 

**Example 1:**

**Input:** `s = "IceCreAm"`

**Output:** `"AceCreIm"`

**Explanation:**

The vowels in s are ['I', 'e', 'e', 'A']. On reversing the vowels, `s` becomes `"AceCreIm".`

**Example 2:**

**Input:** `s = "leetcode"`

**Output:** `"leotcede"`

 

**Constraints:**

1 <= s.length <= 3 * 105

s consist of printable ASCII characters.Problem

## 4. Dict

Key/value hash table structure where `dict = {key1:value1, key2:value2}`.

![](https://github.com/Sciederrick/python-edu/blob/main/python-dict.png)

Keys should be immutable (strings, tuples, numbers).

Keys appear in arbitrary order.

Great for retrieval performance when you know the identifier/key for the resource (O(1)).


```python
  ## Can build up a dict by starting with the empty dict {}
  ## and storing key/value pairs into the dict like this:
  ## dict[key] = value-for-that-key
  dict = {}
  dict['a'] = 'alpha'
  dict['g'] = 'gamma'
  dict['o'] = 'omega'

  print(dict) ## {'a': 'alpha', 'o': 'omega', 'g': 'gamma'}

  print(dict['a'])     ## Simple lookup, returns 'alpha'
  dict['a'] = 6       ## Put new key/value into dict
  'a' in dict         ## True
  ## print(dict['z'])                  ## Throws KeyError
  if 'z' in dict: print(dict['z'])     ## Avoid KeyError
  print(dict.get('z'))  ## None (instead of KeyError)
```

    {'a': 'alpha', 'g': 'gamma', 'o': 'omega'}
    alpha
    None



```python
  ## By default, iterating over a dict iterates over its keys.
  ## Note that the keys are in a random order.
  for key in dict:
    print(key)
  ## prints a g o

  ## Exactly the same as above
  for key in dict.keys():
    print(key)

  ## Get the .keys() list:
  print(dict.keys())  ## dict_keys(['a', 'o', 'g'])

  ## Likewise, there's a .values() list of values
  print(dict.values())  ## dict_values(['alpha', 'omega', 'gamma'])

  ## Common case -- loop over the keys in sorted order,
  ## accessing each key/value
  for key in sorted(dict.keys()):
    print(key, dict[key])

  ## .items() is the dict expressed as (key, value) tuples
  print(dict.items())  ##  dict_items([('a', 'alpha'), ('o', 'omega'), ('g', 'gamma')])

  ## This loop syntax accesses the whole dict by looping
  ## over the .items() tuple list, accessing one (key, value)
  ## pair on each iteration.
  for k, v in dict.items(): print(k, '>', v)
  ## a > alpha    o > omega     g > gamma
```

    a
    g
    o
    a
    g
    o
    dict_keys(['a', 'g', 'o'])
    dict_values([6, 'gamma', 'omega'])
    a 6
    g gamma
    o omega
    dict_items([('a', 6), ('g', 'gamma'), ('o', 'omega')])
    a > 6
    g > gamma
    o > omega



```python
  # Dict Formatting
  h = {}
  h['word'] = 'garfield'
  h['count'] = 42
  s = 'I want %(count)d copies of %(word)s' % h  # %d for int, %s for string
  # 'I want 42 copies of garfield'
```


```python
  # Del
  var = 6
  del var  # var no more!

  list = ['a', 'b', 'c', 'd']
  del list[0]     ## Delete first element
  del list[-2:]   ## Delete last two elements
  print(list)      ## ['b']

  dict = {'a':1, 'b':2, 'c':3}
  del dict['b']   ## Delete 'b' entry
  print(dict)      ## {'a':1, 'c':3}
```

    ['b']
    {'a': 1, 'c': 3}


## Exercise 2

Given an array of integers arr, return true if the number of occurrences of each value in the array is unique or false otherwise.
 

**Example 1:**

**Input:** `arr = [1,2,2,1,1,3]`
**Output:** `true`

**Explanation:** The value 1 has 3 occurrences, 2 has 2 and 3 has 1. No two values have the same number of occurrences.
    
**Example 2:**

**Input:** `arr = [1,2]`
**Output:** `false`

**Example 3:**

**Input:** `arr = [-3,0,1,-3,1,1,1,-3,10,0]`
**Output:** `true` 

**Constraints:**

1 <= arr.length <= 1000

-1000 <= arr[i] <= 1000

## 5. Set
A set is an unordered collection with no duplicate elements.

Curly braces or the [set()](https://docs.python.org/3/library/stdtypes.html#set) function can be used to create sets. Note: to create an empty set you have to use set(), not {}; the latter creates an empty dictionary.

```Python
basket = {'apple', 'orange', 'apple', 'pear', 'orange', 'banana'}
print(basket)                      # show that duplicates have been removed

'orange' in basket                 # fast membership testing

'crabgrass' in basket


# Demonstrate set operations on unique letters from two words

a = set('abracadabra')
b = set('alacazam')
a                                  # unique letters in a

a - b                              # letters in a but not in b

a | b                              # letters in a or b or both

a & b                              # letters in both a and b

a ^ b                              # letters in a or b but not both
```
