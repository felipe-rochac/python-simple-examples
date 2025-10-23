

# 1. Core Language Concepts

## Data Structures
Focus on performance and mutability. For example: Lists are fast for appending but slow for prepending/inserting in the middle (O(n)). Dictionaries offer near-constant time (O(1)) lookups, making them the default choice for mapping or unique key storage. Tuples are immutable, making them safe for dictionary keys or passing around data that shouldn't change.

```python
# Lists: Fast append, slow insert at start
lst = [1, 2, 3]
lst.append(4)  # O(1)
lst.insert(0, 0)  # O(n)

# Dictionaries: Fast lookups
d = {'a': 1, 'b': 2}
print(d['a'])  # O(1)

# Tuples: Immutable, safe for keys
t = (1, 2)
d2 = {t: "tuple as key"}
```

## OOP
It's the standard for structuring larger applications. Inheritance (a class acquiring properties/methods from another), Polymorphism (objects of different classes responding to the same method call differently), and Encapsulation using properties (@property) to control access and modification of internal state.

```python
class Animal:
    def speak(self):
        return "Generic sound"

class Dog(Animal):
    def speak(self):
        return "Woof"  # Polymorphism

class Cat(Animal):
    def speak(self):
        return "Meow"

class Person:
    def __init__(self, name):
        self._name = name

    @property
    def name(self):  # Encapsulation
        return self._name
```

## Dunder Methods
These "Magic Methods" (e.g., __init__, __str__, __repr__) allow you to define how custom objects behave with built-in operations. __repr__ is essential for debugging, giving an unambiguous representation of an object.

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"

    def __str__(self):
        return f"({self.x}, {self.y})"
```

## Functions & Scope
The LEGB Rule dictates the order Python looks for names: Local → Enclosing → Global → Built-in. Use *args for arbitrary positional arguments and **kwargs for arbitrary keyword arguments.

```python
def func(a, *args, **kwargs):
    print("a:", a)
    print("args:", args)
    print("kwargs:", kwargs)

func(1, 2, 3, x=10, y=20)
# LEGB: Local, Enclosing, Global, Built-in
```

## Generators & Iterators
Iterators implement __iter__ and __next__. Generators use yield for memory efficiency, producing values on demand.

```python
def count_up_to(n):
    i = 0
    while i < n:
        yield i
        i += 1

for num in count_up_to(3):
    print(num)
```

## Data structures

```python
# Lists: Fast append, slow insert at start
lst = [1, 2, 3]
lst.append(4)  # O(1)
lst.insert(0, 0)  # O(n)

# Dictionaries: Fast lookups
d = {'a': 1, 'b': 2}
print(d['a'])  # O(1)

# Tuples: Immutable, safe for keys
t = (1, 2)
d2 = {t: "tuple as key"}
```

## OOP

```python
class Animal:
    def speak(self):
        return "Generic sound"

class Dog(Animal):
    def speak(self):
        return "Woof"  # Polymorphism

class Cat(Animal):
    def speak(self):
        return "Meow"

class Person:
    def __init__(self, name):
        self._name = name

    @property
    def name(self):  # Encapsulation
        return self._name
```

## Dunder methods

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"

    def __str__(self):
        return f"({self.x}, {self.y})"
```

## Functions and scope

```python
def func(a, *args, **kwargs):
    print("a:", a)
    print("args:", args)
    print("kwargs:", kwargs)

func(1, 2, 3, x=10, y=20)
# LEGB: Local, Enclosing, Global, Built-in
```

## Generators and iterators

```python
def count_up_to(n):
    i = 0
    while i < n:
        yield i
        i += 1

for num in count_up_to(3):
    print(num)
```




# 2. Modern Python Features & Idioms

## Comprehensions
Concise, readable, and often faster way to create sequences. More Pythonic than verbose for loops.

```python
squares = [x*x for x in range(5) if x % 2 == 0]
```

## Context Managers (with)
Guarantee cleanup actions are executed, crucial for resource management.

```python
with open('file.txt', 'w') as f:
    f.write('Hello')
# File is closed automatically
```

## Decorators
Function that takes another function and extends/modifies its behavior. Common use: @functools.lru_cache for memoization.

```python
import functools

@functools.lru_cache
def fib(n):
    if n < 2:
        return n
    return fib(n-1) + fib(n-2)
```

## Type Hinting
Type hints add optional static typing for readability and static analysis.

```python
def greet(name: str) -> str:
    return f"Hello, {name}"
```

## f-Strings
Formatted String Literals: modern, fast, and readable way to embed expressions in strings.

```python
name = "Alice"
age = 30
print(f"{name} is {age} years old")
```

## Comprehensions

```python
squares = [x*x for x in range(5) if x % 2 == 0]
```

## Context managers

```python
with open('file.txt', 'w') as f:
    f.write('Hello')
# File is closed automatically
```

## Decorators

```python
import functools

@functools.lru_cache
def fib(n):
    if n < 2:
        return n
    return fib(n-1) + fib(n-2)
```

## Type hinting

```python
def greet(name: str) -> str:
    return f"Hello, {name}"
```

## Strings

```python
name = "Alice"
age = 30
print(f"{name} is {age} years old")
```


# 3. Concurrency and Asynchronous Programming

## The GIL
The Global Interpreter Lock is a mutex that protects access to Python objects, preventing multiple native threads from executing Python bytecodes simultaneously on multiple CPU cores.

```python
# The GIL is internal; you can't see it directly, but it affects threading.
```

## Threading vs. Multiprocessing
Threading is best for I/O-bound tasks; Multiprocessing is best for CPU-bound tasks.

```python
import threading
import multiprocessing

def task():
    print("Running in thread/process")

# Threading (I/O-bound)
t = threading.Thread(target=task)
t.start()

# Multiprocessing (CPU-bound)
p = multiprocessing.Process(target=task)
p.start()
```

## Async/Await (asyncio)
Single-threaded, concurrent programming model using event loop and coroutines.

```python
import asyncio

async def main():
    await asyncio.sleep(1)
    print("Async done!")

asyncio.run(main())
```

```
# The GIL is internal; you can't see it directly, but it affects threading.
```

## Threading vs Multiprocessing

```python
import threading
import multiprocessing

def task():
    print("Running in thread/process")

# Threading (I/O-bound)
t = threading.Thread(target=task)
t.start()

# Multiprocessing (CPU-bound)
p = multiprocessing.Process(target=task)
p.start()
```

## Async/await (asyncio)

```python
import asyncio

async def main():
    await asyncio.sleep(1)
    print("Async done!")

asyncio.run(main())
```


# 4. Development Practices

## Virtual Environments
Isolated environments for Python projects. Ensures dependencies do not conflict between projects.

```bash
python3 -m venv venv
source venv/bin/activate
```

## PEP 8
Official Python style guide. Use 4 spaces for indentation, snake_case for variables/functions, and limit line length.

```python
# Use 4 spaces, snake_case, line length <= 79
def my_function():
    pass
```

## Specific Exception Handling
Use specific exceptions to handle only anticipated errors, making code robust.

```python
try:
    open('nofile.txt')
except FileNotFoundError:
    print("File not found!")
```

## Key Libraries
os and sys for OS/interpreter interaction; collections for specialized containers.

```python
import os
import sys
from collections import Counter, defaultdict
```

## Virtual environments

```bash
python3 -m venv venv
source venv/bin/activate
```

## PEP 8

```python
# Use 4 spaces, snake_case, line length <= 79
def my_function():
    pass
```

## Specific Exception Handling

```python
try:
    open('nofile.txt')
except FileNotFoundError:
    print("File not found!")]
```

## Key libraries

```python
import os
import sys
from collections import Counter, defaultdict
```