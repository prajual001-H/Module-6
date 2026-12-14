# Python OOP: Abstract Class & Method Example

## 🎯 AIM
To create an abstract class named `Shape` with an abstract method `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

## 🧠 ALGORITHM
1. **Import `ABC` module:**
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.
2. **Create Abstract Class `Shape`:**
   - Define an abstract method `calculate_area()` with `@abstractmethod`.
3. **Create Subclass `Rectangle`:**
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.
4. **Create Subclass `Circle`:**
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.
5. **Create Objects & Call Methods:**
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

## 💻 Program

```python
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass


class Rectangle(Shape):
    def __init__(self, length=6, breadth=4):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth


class Circle(Shape):
    def __init__(self, radius=5):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius * self.radius


rect = Rectangle()
circle = Circle()

print("Rectangle Area:", rect.calculate_area())
print("Circle Area:", round(circle.calculate_area(), 2))
```

## Output

```text
Rectangle Area: 24
Circle Area: 78.54
```

## Result
Thus, the Python program defining an abstract base class `Shape` with an abstract `calculate_area()` method using `ABC` and `@abstractmethod`, implementing it in `Rectangle` and `Circle` with default dimensions, and invoking `calculate_area()` on instances of both subclasses was written, executed, and verified successfully.
