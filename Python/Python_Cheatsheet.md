# Python Cheat Sheet

## 1. Python Basics
### Installation
- Download from [python.org](https://www.python.org/downloads/)

### Running Python Scripts
- `python script.py` or `python3 script.py`

## 2. Syntax
### Basic Syntax and Indentation
```python
if True:
    print("Hello, World!")
```

### Comments
```python
# This is a single-line comment
"""
This is a multi-line comment
"""
```

## 3. Data Types
### Numbers
```python
x = 5       # Integer
y = 3.14    # Float
```

### Strings
```python
name = 'Alice'
print(f'Hello, {name}!')
```

### Lists
```python
fruits = ['apple', 'banana', 'cherry']
fruits.append('orange')
```

### Tuples
```python
coordinates = (10.0, 20.0)
```

### Dictionaries
```python
person = {'name': 'Bob', 'age': 30}
```

### Sets
```python
unique_fruits = {'apple', 'banana', 'cherry'}
```

## 4. Functions
### Function Definition
```python
def greet(name):
    return f'Hello, {name}!'
```

### Parameters and Return Values
```python
def add(a, b):
    return a + b
```

### Lambda Functions
```python
double = lambda x: x * 2
```

## 5. Classes
### Creating a Class
```python
class Dog:
    def __init__(self, name):
        self.name = name

    def bark(self):
        return f'{self.name} says woof!'
```

### Inheritance
```python
class Animal:
    def speak(self):
        return 'Animal speaks'

class Dog(Animal):
    def speak(self):
        return 'Woof!'
```

### Class Methods and Instance Methods
```python
class MyClass:
    class_variable = 0

    def instance_method(self):
        return MyClass.class_variable
```

## 6. File Handling
### Reading from Files
```python
with open('file.txt', 'r') as file:
    content = file.read()
```

### Writing to Files
```python
with open('file.txt', 'w') as file:
    file.write('Hello World')
```

### Using with Statement
```python
with open('file.txt', 'a') as file:
    file.write('New line')
```

## 7. Libraries
### Standard Libraries
```python
import math

print(math.sqrt(16))
```

### Third-Party Libraries
```python
import numpy as np

a = np.array([1, 2, 3])
```

## 8. Best Practices
### Code Style (PEP 8)
- Follow PEP 8 guidelines for writing clean code.

### Documentation
- Comment your code and use docstrings.

### Version Control
- Use Git for version control to manage code changes.