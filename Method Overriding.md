# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:
1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:

```python
class Fish:
    def type(self):
        print("fish")


class Shark(Fish):
    def type(self):
        print("shark")


obj_goldfish = Fish()
obj_hammerhead = Shark()

for animal in (obj_goldfish, obj_hammerhead):
    animal.type()
```

## OUTPUT

```text
fish
shark
```

## RESULT
Thus, the Python program demonstrating class inheritance and method overriding with a parent class `Fish` (`type()` printing `"fish"`), a subclass `Shark` overriding `type()` to print `"shark"`, instances `obj_goldfish` and `obj_hammerhead`, and iterating over both in a `for` loop to call `type()` was written, executed, and verified successfully.
