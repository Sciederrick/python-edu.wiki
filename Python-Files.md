# Files

Open files in:
- read
- write
- append
mode.

Read or Write in:
- binary
- text
mode.

Use:
- `read` which reads the whole file into a single string
- `readlines` which reads the whole file line by line into a list of strings
- `for` loop on the file object, reading one line at a time.

The choice you make will impact the memory-efficiency of your algorithm.


```python
  # Echo the contents of a text file
  f = open('demo1.py', 'rt', encoding='utf-8')
  for line in f:   ## iterates over the lines of the file
    print(line, end='')    ## end='' so print does not add an end-of-line char
                           ## since 'line' already includes the end-of-line.
  f.close()
```

Common Modes:

- "r": Read (default) - Opens a file for reading; an error occurs if the file doesn’t exist.
- "w": Write - Opens a file for writing, creating it if it doesn’t exist. It overwrites the file if it exists.
- "a": Append - Opens a file for writing; adds to the end without overwriting.
- "r+": Read and Write - Allows both reading and writing in the same file.
- "b": Binary - Add to any mode to handle binary files like images (e.g., "rb" for binary read).