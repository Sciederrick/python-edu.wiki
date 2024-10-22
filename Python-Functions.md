# Functions

```Python
def fib(n):    # write Fibonacci series less than n
    """Print a Fibonacci series less than n."""
    a, b = 0, 1
    while a < n:
        print(a, end=' ')
        a, b = b, a+b
    print()

# Now call the function we just defined:
fib(2000)
```

- Keyword `def` introduces a function *definition*.
- Followed by the `function name`
- Statements start at the next line and must be indented.
- Use `docstrings` optionally to automatically produce online or printed documentation, or to interactively browse through code.

## `global` and `non-local` Statement

The `global` keyword is used to declare that a variable inside a function refers to a variable defined in the global scope, outside of any function. 

```Python
x = 10  # Global variable

def my_function():
    global x  # Declare x as global
    x = 20    # Modify the global variable
    print(x)  # Output: 20

my_function()
print(x)  # Output: 20
```

The `nonlocal` keyword is used within nested functions to refer to variables defined in an enclosing (but not global) scope. 

This is particularly useful when you want to modify a variable from an outer function within an inner function without affecting global variables.

```Python
def outer_function():
    x = 10  # Variable in outer function

    def inner_function():
        nonlocal x  # Declare x as nonlocal
        x = 20      # Modify the nonlocal variable
        print(x)    # Output: 20

    inner_function()
    print(x)  # Output: 20

outer_function()
```

## Default Arguments

Default values are evaluated at the point of function definition in the defining scope:

```Python
i = 5

def f(arg=i):
    print(arg)

i = 6
f()

# will print `5`
```

Default value is evaluated only once, but there is a difference when the default is a mutable object such as a list, dictionary or instances of most classes.

```Python
def f(a, L=[]):
    L.append(a)
    return L

print(f(1))
print(f(2))
print(f(3))

# [1]
# [1, 2]
# [1, 2, 3]
```

If you don't want the default to be shared between subsequent calls:

```Python
def f(a, L=None):
    if L is None:
        L = []
    L.append(a)
    return L
```

## positional & Keyword Arguments

Anatomy of a function definition:

def f(pos1, pos2, /, pos_or_kwd, *, kwd1, kwd2):
      -----------    ----------     ----------
        |             |                  |
        |        Positional or keyword   |
        |                                - Keyword only
         -- Positional only

Where `/` and `*` are optional.

```Python
def standard_arg(arg):
    print(arg)

def pos_only_arg(arg, /):
    print(arg)

def kwd_only_arg(*, arg):
    print(arg)

def combined_example(pos_only, /, standard, *, kwd_only):
    print(pos_only, standard, kwd_only)
```

## Arbitrary Argument Lists

```Python
def concat(*args, sep="/"):
    return sep.join(args)

concat("earth", "mars", "venus")

concat("earth", "mars", "venus", sep=".")

def foo(name, /, **kwds):
    return 'name' in kwds

foo(1, **{'name': 2})
```

## Lambda Expressions

```Python
def make_incrementor(n):
    return lambda x: x + n

f = make_incrementor(42)
f(0)

f(1)
```

## Documentation Strings

The first line should always be a short, concise summary of the object’s purpose. For brevity, it should not explicitly state the object’s name or type, since these are available by other means (except if the name happens to be a verb describing a function’s operation). This line should begin with a capital letter and end with a period.

If there are more lines in the documentation string, the second line should be blank, visually separating the summary from the rest of the description. The following lines should be one or more paragraphs describing the object’s calling conventions, its side effects, etc.

```Python
def my_function():
    """Do nothing, but document it.

    No, really, it doesn't do anything.
    """
    pass

print(my_function.__doc__)
```

## Function Annotations

```Python
def f(ham: str, eggs: str = 'eggs') -> str:
    print("Annotations:", f.__annotations__)
    print("Arguments:", ham, eggs)
    return ham + ' and ' + eggs

f('spam')
```

