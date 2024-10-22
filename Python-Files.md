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

    #!/usr/bin/python3
    
    # import modules used here -- sys is a very standard one
    import sys
    
    
    # Gather our code in a main() function
    def main():
        print("Hello there", sys.argv[1])
        # Command line args are in sys.argv[1], sys.argv[2] ...
        # sys.argv[0] is the script name itself and can be ignored
    
    
    # Standard boilerplate to call the main() function to begin
    # the program.
    if __name__ == "__main__":
        main()
