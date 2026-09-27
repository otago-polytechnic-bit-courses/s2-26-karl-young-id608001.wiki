Four principles worth knowing the names of now, even before you've seen them in code:

| Principle                                 | Short version                                                                                                  |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| DRY, short for Don't Repeat Yourself      | The same piece of knowledge shouldn't be written out twice in your codebase                                    |
| KISS, short for Keep It Simple            | The simplest design that solves the problem is usually the right one                                           |
| YAGNI, short for You Aren't Gonna Need It | Don't build flexibility for a future requirement you don't actually have yet                                   |
| SOLID                                     | Five principles about structuring classes and dependencies well; you'll meet each one properly, with real code |

A junior developer copies a validation function into three different files because it was faster than figuring out how to share it. Which principle does this break? _Answer: DRY._


## Paradigms

A **programming paradigm** is a style of thinking about how to structure a solution. Most languages let you mix these, but it's worth seeing each one in isolation first, since Django and React Native lean on different ones at different moments.

### 3.1 Procedural

A straight list of steps, executed in order. This is probably how your very first programs looked.

```python
def calculate_total(price, quantity):
    subtotal = price * quantity
    tax = subtotal * 0.15
    return subtotal + tax

total = calculate_total(19.99, 3)
print(total)
```

### Object-oriented

Data and the behaviour that acts on it are bundled together into objects. You've done a full semester of this already, in an earlier course, using C#. Python supports it too, with a noticeably lighter syntax.

```python
class ShoppingCart:
    def __init__(self):
        self.items = []

    def add_item(self, price, quantity):
        self.items.append((price, quantity))

    def total(self):
        return sum(price * quantity for price, quantity in self.items)

cart = ShoppingCart()
cart.add_item(19.99, 3)
print(cart.total())
```

### Functional

Programs built from small, pure functions that take input and return output, without changing anything outside themselves. JavaScript leans on this more than Python does, and you've already been using it without necessarily naming it, every time you've written `.map()`, `.filter()`, or `.reduce()`.

```javascript
const prices = [19.99, 25.5, 8.0];
const withTax = prices.map((price) => price * 1.15);
const total = withTax.reduce((sum, price) => sum + price, 0);
```

Django is heavily object-oriented: models, views, and serializers are almost all classes. React Native, and the state management you'll be introduced to, leans functional: components are functions, and a lot of state logic is built from small, composable functions rather than objects with methods. Neither approach is more correct. Recognising which one a piece of code is using helps you predict how it's going to be structured before you've read all of it.

| Key terms      |                                                                                                            |
| -------------- | ---------------------------------------------------------------------------------------------------------- |
| Design pattern | A named, reusable solution to a recurring software problem                                                 |
| Principle      | A rule of thumb for keeping code maintainable as it grows                                                  |
| Paradigm       | A style of thinking about how to structure a solution: procedural, object-oriented, functional, and others |

---

## Python for people who already know C# and JavaScript

You're not starting from zero. You already understand variables, functions, conditionals, loops, and objects, from C# and JavaScript. What follows is a translation guide, not a first introduction.

| Concept                 | C#                                                                                                            | JavaScript                                              | Python                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Variable                | `int age = 25;`                                                                                               | `let age = 25;`                                         | `age = 25`                                                                                                       |
| Constant                | `const string name = "Maya";`                                                                                 | `const name = "Maya";`                                  | `name = "Maya"`. Python has no true constant, though `ALL_CAPS` is the convention for treating a variable as one |
| String interpolation    | `$"Hello, {name}"`                                                                                            | `` `Hello, ${name}` ``                                  | `f"Hello, {name}"`                                                                                               |
| Function                | `int Add(int a, int b) { return a + b; }`                                                                     | `function add(a, b) { return a + b; }`                  | `def add(a, b):` then an indented `return a + b`                                                                 |
| Lambda / Arrow function | `(a, b) => a + b`                                                                                             | `(a, b) => a + b`                                       | `lambda a, b: a + b`. This style is rare in Python and used sparingly                                            |
| Array / list            | `List<int> nums = new List<int>() { 1, 2, 3 };`                                                               | `const nums = [1, 2, 3];`                               | `nums = [1, 2, 3]`                                                                                               |
| Object / dict           | `Dictionary<string, object> person = new Dictionary<string, object>() { { "name", "Liam" }, { "age", 20 } };` | `const person = { name: "Liam", age: 20 };`             | `person = {"name": "Liam", "age": 20}`                                                                           |
| Class                   | `class Dog { public Dog(string name) { Name = name; } public string Name { get; set; } }`                     | `class Dog { constructor(name) { this.name = name; } }` | `class Dog:` with `def __init__(self, name): self.name = name`                                                   |
| `this`                  | `this.Name`                                                                                                   | `this.name`                                             | `self.name`, and `self` is always an explicit parameter, never implicit                                          |
| Equality                | `==` (value equality for primitives)                                                                          | `===`                                                   | `==`. Python doesn't have a separate strict-equality operator                                                    |
| Block delimiters        | Curly braces `{ }`                                                                                            | Curly braces `{ }`                                      | Indentation. There are no braces at all                                                                          |
| Package manager         | NuGet                                                                                                         | npm                                                     | pip                                                                                                              |

Two things trip people up immediately. First, indentation isn't a style choice in Python, it's the syntax. A wrongly indented line is a genuine error, not a warning. Second, `self` in Python does the same job as `this` in C# and JavaScript, but it's never implicit: every instance method takes `self` as its first written parameter, on purpose.

```python
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def bark(self):
        return "Woof woof!"

my_dog = Dog("Max", 3)
print(my_dog.bark())
```
self - this

If that constructor pattern looks familiar, it should: it's the same private-field-and-constructor shape you already know from an earlier course, just without an access modifier keyword. Python doesn't enforce `private` the way C# does. Instead, a leading underscore, as in `self._name`, is a convention meaning treat this as internal, trusted rather than enforced.


| Key terms    |                                                                            |
| ------------ | -------------------------------------------------------------------------- |
| `self`       | Python's equivalent of `this`, always an explicit first parameter          |
| `f"{value}"` | Python's string interpolation, equivalent to a JavaScript template literal |
| Indentation  | In Python, indentation defines code blocks; there are no braces            |

Below is a list of Python concepts that don't map cleanly onto anything you've used in JavaScript. Pick **one** from the list, not more.

**List comprehensions**

```python
squares = [n ** 2 for n in range(10)]
```

**Dictionary comprehensions**

```python
squares = {n: n ** 2 for n in range(5)}
```

**Decorators**

```python
def shout(func):
    def wrapper():
        return func().upper()
    return wrapper

@shout
def greet():
    return "hello"
```

**Context managers**

```python
with open("notes.txt", "w") as file:
    file.write("Hello, file!")
```

**`*args` and `**kwargs`\*\*

```python
def describe(*args, **kwargs):
    print(args)
    print(kwargs)

describe(1, 2, name="Alex")
```

**Unpacking**

```python
first, *rest = [1, 2, 3, 4]
```

**Generators**

```python
def count_up_to(n):
    i = 1
    while i <= n:
        yield i
        i += 1
```

**Lambda functions**

```python
square = lambda n: n ** 2
```

**`enumerate` and `zip`**

```python
names = ["Alex", "Sam", "Jo"]
for index, name in enumerate(names):
    print(index, name)
```

**Exception handling**

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    result = None
```

**Slicing**

```python
letters = ["a", "b", "c", "d", "e"]
middle = letters[1:4]
```

**Ternary conditional expressions**

```python
status = "adult" if age >= 18 else "minor"
```

**Sets**

```python
unique_numbers = {1, 2, 2, 3, 3, 3}
```

**`classmethod` and `staticmethod`**

```python
class Studio:
    count = 0

    @classmethod
    def register(cls):
        cls.count += 1
```

**Dunder methods**

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"({self.x}, {self.y})"
```

**The walrus operator**

```python
while (line := input("Enter something: ")) != "quit":
    print(line)
```

---

## Setting up your Python environment

Install **Python 3.14 or later** from [python.org](https://www.python.org/downloads/) if it isn't already on your machine. Then create a **virtual environment** for this course's project, a self-contained folder holding just the Python packages this project needs, kept separate from anything else on your machine.

```bash
python -m venv venv
```

Activate it. You'll do this every time you open a terminal to work on the project.

On macOS or Linux, run the following.

```bash
source venv/bin/activate
```

On Windows, run the following instead.

```bash
venv\Scripts\activate
```

Your terminal prompt should now show `(venv)` at the start of the line. Install packages with `pip`, Python's package manager and npm's rough equivalent.

```bash
pip install django
```


| Key terms           |                                                              |
| ------------------- | ------------------------------------------------------------ |
| Virtual environment | An isolated set of Python packages for one project           |
| `pip`               | Python's package manager                                     |
| `venv`              | The standard library tool for creating a virtual environment |
