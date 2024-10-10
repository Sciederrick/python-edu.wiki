# Python Overview

<table>
  <tr>
    <td>
      <img src="https://github.com/Sciederrick/python-edu/blob/main/guido-van-rossum.webp" alt="Guido van Rossum" width="250">
    </td>
    <td>
      Python was created in the late 1980s by Guido van Rossum, a Dutch programmer, as a successor to the ABC programming language, which had limitations in handling system tasks. Guido wanted to create a language that was easy to read and write while still powerful enough for various tasks. He began working on Python as a hobby project during the Christmas holidays of 1989 and released the first version, Python 0.9.0, in February 1991.

      He named the language after "Monty Python's Flying Circus," a British comedy show he enjoyed, aiming to reflect the fun and approachable nature he wanted the language to embody. Python gained popularity because of its simple syntax, making it accessible to beginners, while still being versatile enough for advanced users in fields like web development, data science, and automation. Over time, Python evolved into one of the most widely used programming languages, thanks to its readability, flexibility, and large supportive community.
    </td>
  </tr>
</table>

<div style="float: left; margin-right: 20px;">
    <img src="https://github.com/Sciederrick/python-edu/blob/main/guido-van-rossum.webp" alt="Guido van Rossum" width="250">
</div>

Python was created in the late 1980s by Guido van Rossum, a Dutch programmer, as a successor to the ABC programming language, which had limitations in handling system tasks. Guido wanted to create a language that was easy to read and write while still powerful enough for various tasks. He began working on Python as a hobby project during the Christmas holidays of 1989 and released the first version, Python 0.9.0, in February 1991.

He named the language after "Monty Python's Flying Circus," a British comedy show he enjoyed, aiming to reflect the fun and approachable nature he wanted the language to embody. Python gained popularity because of its simple syntax, making it accessible to beginners, while still being versatile enough for advanced users in fields like web development, data science, and automation. Over time, Python evolved into one of the most widely used programming languages, thanks to its readability, flexibility, and large supportive community.


Python is a dynamic, interpreted (bytecode-compiled) language. There are no type declarations of variables, parameters, functions, or methods in source code. 
This makes the code short and flexible, and you lose the compile-time type checking of the source code. 
Python tracks the types of all values at runtime and flags code that does not make sense as it runs.
Since Python code is interpreted, you don’t have to wait for the code to be compiled before you can run it. 
You can write and execute Python code immediately, which is why it’s so useful for **scripting**, **rapid prototyping**, and **interactive programming**.

Python is dynamically typed 👇🏽


```python
a = 6
print(a)
a = 'hi'
print(a)
# print(a + len(a)) # doesn't work
print(a + str(len(a)))
# print(bar) # doesn't work
```

    6
    hi
    hi2



```python
a = 'banana'
print(a)
```

    banan
    banana


## Python Source Code

Python source files use the `.py` extension and are called "modules." 
With a Python module `hello.py`, the easiest way to run it is with the shell command `python hello.py Doe"`
which calls the Python interpreter to execute the code in `hello.py`, passing it the command line argument "Doe". 

```Python
#!/usr/bin/python3

# import modules used here -- sys is a very standard one
import sys

# Gather our code in a main() function
def main():
    print('Hello there', sys.argv[1])
    # Command line args are in sys.argv[1], sys.argv[2] ...
    # sys.argv[0] is the script name itself and can be ignored

# Standard boilerplate to call the main() function to begin
# the program.
if __name__ == '__main__':
    main()
```

# User-defined Functions


```python
# Defines a "repeat" function that takes 2 arguments.
def repeat(s, exclaim):
    """
    Returns the string 's' repeated 3 times.
    If exclaim is true, add exclamation marks.
    """

    result = s * 3 # can also use "s * 3" which is faster (Why?)
    if exclaim:
        result = result + '!!!'
    return result
```


```python
def main():
    print(repeat('Yay', False))      ## YayYayYay
    print(repeat('Woo Hoo', True))   ## Woo HooWoo HooWoo Hoo!!!
```


```python
main()
```

    YayYayYay
    Woo HooWoo HooWoo Hoo!!!


**Notice**:
- The comment `can also use "s * 3" which is faster (Why?)`
- The docstring (can be single-line or multi-line)
- Variables defined in the function are local to that function, so the "result" in the above function is separate from a "result" variable in another function
- The whitespace indentation of a piece of code affects its meaning, and misuse results in a syntax errors. "How many spaces should I indent?" According to the official Python style guide (PEP 8), you should indent with 4 spaces. (Fun fact: Google's internal style guideline dictates indenting by 2 spaces!)

# Code Checked at Runtime


```python
first_name = 'Spencer'
last_name = 'Nyabuto'

# name = 'Guido'
def main():
    if name == 'Guido':
        print(repeaoooooooooooat(name) + '!!!')
    else:
        print(repeat(name, True))

```


```python
main()
```

    SpencerSpencerSpencer!!!



```python
dir()
```

**Notice:**
- The Python Interpreter does lazy checks (it does not check every line of code from top to bottom)
  *This is one area where languages with a more verbose type system, like Java, have an advantage ... they can catch such errors at compile time (but of course you have to maintain all that type information ... it's a tradeoff). However, Python has type hints. For example, in the annotated function `def is_positive(n: int) -> bool:`. It helps IDE run checks to verify that your functions are called with the right argument types. They can even suggest and validate arguments as you edit code*

# Variable Names

- Variable names should be memorable depicting what they hold or do
- **lower_case_names_with_underscores_are_preferred_in_python**
- Watch out for built-ins like `print`, `str` which are already in use by the python ecosystem. You might get a syntax error or potentially over-ride them.

# Modules and Namespaces

- `example1.foo` is different from `example2.foo`
- You can access definitions of a module by importing


```python
  import sys

  # Now can refer to sys.xxx facilities
  sys.exit(0)
```

- There is another import form that looks like this: `from sys import argv, exit`. That makes argv and exit() available by their short names; however, we recommend the original form with the fully-qualified names because it's a lot easier to determine where a function or attribute came from.


```python
from sys import argv, exit

exit(0)
```


    An exception has occurred, use %tb to see the full traceback.


    SystemExit: 0



    /home/derrick/anaconda3/lib/python3.12/site-packages/IPython/core/interactiveshell.py:3585: UserWarning: To exit: use 'exit', 'quit', or Ctrl-D.
      warn("To exit: use 'exit', 'quit', or Ctrl-D.", stacklevel=1)


There are many modules and packages which are bundled with a standard installation of the Python interpreter, so you don't have to do anything extra to use them. These are collectively known as the "Python Standard Library." Commonly used modules/packages include:

- sys — access to exit(), argv, stdin, stdout, ...
- re — regular expressions
- os — operating system interface, file system

  [http://docs.python.org/library](http://docs.python.org/library)


## Topics

1. Introduction to programming concepts
2. Basic syntax and data types (strings, lists, dictionaries)
3. Control structures (if-else statements, loops, conditional statements)
4. Functions and modules
5. Object-oriented programming (classes, objects, inheritance)
6. File input/output and working with text files
7. Data manipulation and analysis (pandas, NumPy)
8. Web development basics (Flask, Django)
9. GUI programming (Tkinter, PyQt)
10. Advanced topics (regular expressions, data visualization, machine learning)


# How to Find Help

- [StackOverflow](http://stackoverflow.com/questions/tagged/python)
- [The Official Documentation](http://docs.python.org/)