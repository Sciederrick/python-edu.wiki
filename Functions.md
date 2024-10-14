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

