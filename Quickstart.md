### Loading .txt data

The most important functions and classes may be imported via the `pyradox` package directly. You can use `pyradox.parse(s)` to parse a string into a `pyradox.struct.Tree`. For example:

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

### Accessing trees

Trees can be used much like dictionaries:
```python
>>> tree['lorem']
'ipsum'
>>> tree['lorem'] = 10.0; print(tree)
lorem = 10.0
dolor = {
    sit = arnet
}
consectetur = {
    1 2 3 4 
}
>>> list(tree.keys())
['lorem', 'dolor', 'consectetur']
```

However, unlike dictionaries they are ordered and may include duplicate keys:
```python
>>> tree.append('lorem', 20.0); print(tree)
lorem = 10.0
dolor = {
    sit = arnet
}
consectetur = {
    1 2 3 4 
}
lorem = 20.0
>>> list(tree.findAll('lorem'))
[10.0, 20.0]
```