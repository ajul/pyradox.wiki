### Loading .txt data

The most important functions and classes may be imported via the `pyradox` package directly. You can use `pyradox.parse(s)` to parse a string. For example:

```python
>>> import pyradox
>>> tree = pyradox.parse('lorem = ipsum dolor = {sit = arnet} consectetur = {1 2 3 4}')
>>> print(tree)
```

produces:

```
lorem = ipsum
dolor = {
    sit = arnet
}
consectetur = {
    1 2 3 4 
}
```

You can parse from a .txt file using `pyradox.parseFile(filepath)`.