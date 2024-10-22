# Regular Expressions


```python
import re

# syntax: match = re.search(pat, str)
# Where match is:
# - match object
# - None
```


```python
import re

str = 'an example word:cat!!'
match = re.search(r'word:\w\w\w', str)
# If-statement after search() tests if it succeeded
if match:
  print('found', match.group()) ## 'found word:cat'
else:
  print('did not find')
```

    found word:cat


## Patterns

- Ordinary characters match themselves exactly
- `.` matches a single character except `\n`
- `\w` matches a single word character `[a-zA-Z0-9_]
- `\W` matches non-word character
- `\b` matches boundary between word and non-word
- `\s` matches a single whitespace character`[\n\r\t\f]`
- `\S` matches any non-whitespace character
- `\t,\n,\r` matches tab, newline, return
- `\d` matches decimal digit `[0-9]`
- `^` matches the start of the string
- `$` matches the end of the string
- `\` to match special characters as regular word characters e.g., `\.` to match a period or `\\` to match a backslash

The search occurs from start to end of the string stopping at the first match found.


```python
  ## All of the pattern must match, but it may appear anywhere.
  ## On success, match.group() is matched text.
  match = re.search(r'iii', 'piiig') 
  match = re.search(r'igs', 'piiig')

  ## . = any char but \n
  match = re.search(r'..g', 'piiig')

  ## \d = digit char, \w = word char
  match = re.search(r'\d\d\d', 'p123g')
  match = re.search(r'\w\w\w', '@@abcd!!')
```

## Repetition

- `+` : 1 or more occurences of the pattern to its left
- `*` : 0 or more occurences of the pattern to its left
- `?` : 0 or 1 occurences of the pattern to its left

`+` and `*` are greedy, they go as far as possible.


```python
  match = re.search(r'pi+', 'piiig') 

  match = re.search(r'i+', 'piigiiii') 

  match = re.search(r'\d\s*\d\s*\d', 'xx1 2   3xx') 
  match = re.search(r'\d\s*\d\s*\d', 'xx12  3xx') 
  match = re.search(r'\d\s*\d\s*\d', 'xx123xx') 

  match = re.search(r'^b\w+', 'foobar') 
  match = re.search(r'b\w+', 'foobar') 
```

## Example: Email Address


```python
  str = 'purple alice-b@google.com monkey dishwasher'
  match = re.search(r'\w+@\w+', str)
  if match:
    print(match.group())  ## 'b@google'
```

    b@google


## Square Brackets


```python
  match = re.search(r'[\w.-]+@[\w.-]+', str)
  if match:
    print(match.group())  ## 'alice-b@google.com'

  # To invert 
  # [^ab] i.e any char except 'a' or 'b'
      
  # Use dash to indicate a range
  # [a-z]
  # To use dash without indicating a range
  # Put the dash last
  # [abc-]
```

    alice-b@google.com


## Group Extraction

Allows you to pick out parts of the matching text.


```python
  str = 'purple alice-b@google.com monkey dishwasher'
  match = re.search(r'([\w.-]+)@([\w.-]+)', str)
  if match:
    print(match.group())   ## 'alice-b@google.com' (the whole match)
    print(match.group(1))  ## 'alice-b' (the username, group 1)
    print(match.group(2))  ## 'google.com' (the host, group 2)
```

    alice-b@google.com
    alice-b
    google.com


## findall


```python
  ## Suppose we have a text with many email addresses
  str = 'purple alice@google.com, blah monkey bob@abc.com blah dishwasher'

  ## Here re.findall() returns a list of all the found email strings
  emails = re.findall(r'[\w\.-]+@[\w\.-]+', str) ## ['alice@google.com', 'bob@abc.com']
  for email in emails:
    # do something with each found email string
    print(email)
```

    alice@google.com
    bob@abc.com


## findall with Files


```python
  # Open file
  f = open('demo1.py', encoding='utf-8')
  # Feed the file text into findall(); it returns a list of all the found strings
  strings = re.findall(r'some pattern', f.read())
```

## findall and Groups


```python
  str = 'purple alice@google.com, blah monkey bob@abc.com blah dishwasher'
  tuples = re.findall(r'([\w\.-]+)@([\w\.-]+)', str)
  print(tuples)  ## [('alice', 'google.com'), ('bob', 'abc.com')]
  for tuple in tuples:
    print(tuple[0])  ## username
    print(tuple[1])  ## host
```

    [('alice', 'google.com'), ('bob', 'abc.com')]
    alice
    google.com
    bob
    abc.com



```python
  # Omitting one parenthesis
  str = 'purple alice@google.com, blah monkey bob@abc.com blah dishwasher'
  tuples = re.findall(r'([\w\.-]+)@[\w\.-]+', str)
  print(tuples)  ## ['alice', 'bob']
```

    ['alice', 'bob']



```python
  # Use `?:` to ignore grouping by the parenthesis
  str = 'purple alice@google.com, blah monkey bob@abc.com blah dishwasher'
  tuples = re.findall(r'(?:[\w\.-]+)@(?:[\w\.-]+)', str)
  print(tuples)  ## ['alice@google.com', 'bob@abc.com']
```

    ['alice@google.com', 'bob@abc.com']


### Options

The re functions take options to modify the behavior of the pattern match. The option flag is added as an extra argument to the search() or findall() etc., e.g. re.search(pat, str, re.IGNORECASE).

**IGNORECASE** -- ignore upper/lowercase differences for matching, so 'a' matches both 'a' and 'A'.

**DOTALL** -- allow dot (`.`) to match newline -- normally it matches anything but newline. This can trip you up -- you think `.*` matches everything, but by default it does not go past the end of a line. Note that `\s` (whitespace) includes newlines, so if you want to match a run of whitespace that may include a newline, you can just use `\s*`.

**MULTILINE** -- Within a string made of many lines, allow `^` and `$` to match the start and end of each line. Normally `^/$` would just match the start and end of the whole string.


```python
## Greedy vs Non-Greedy
```


```python
match = re.findall(r'<.*>', '<b>foo</b><i>so on</i>')
print(match)
```

    ['<b>foo</b><i>so on</i>']


By default `*` and `+` is greedy i.e., they go as far as they can instead of stopping at the first '>'

To make it **Non-Greedy**:


```python
match = re.findall(r'<.*?>', '<b>foo</b><i>so on</i>')
print(match)
```

    ['<b>', '</b>', '<i>', '</i>']


## Substitution

re.sub(pat, replacement, str) 


```python
  str = 'purple alice@google.com, blah monkey bob@abc.com blah dishwasher'
  ## re.sub(pat, replacement, str) -- returns new string with all replacements,
  ## \1 is group(1), \2 group(2) in the replacement
  print(re.sub(r'([\w\.-]+)@([\w\.-]+)', r'\1@yo-yo-dyne.com', str))
  ## purple alice@yo-yo-dyne.com, blah monkey bob@yo-yo-dyne.com blah dishwasher
```

    purple alice@yo-yo-dyne.com, blah monkey bob@yo-yo-dyne.com blah dishwasher
