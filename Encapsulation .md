# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM
To implement Encapsulation in Python by defining a class `Rectangle` with private member variables `__length` and `__breadth`.

## 🧠 ALGORITHM
1. **Define the Class:**
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.
2. **Initialize Variables:**
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.
3. **Print Values:**
   - Display the private variables from within the class to demonstrate access.
4. **Instantiate the Object:**
   - Create an object of the `Rectangle` class to trigger the constructor.

## 💻 Program

```python
class Rectangle:
    def __init__(self, length=8, breadth=5):
        self.__length = length
        self.__breadth = breadth
        self.display()

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


rect = Rectangle()
```

## Output

```text
Length: 8
Breadth: 5
```

## Result
Thus, the Python program implementing encapsulation by defining a `Rectangle` class with private attributes `__length` and `__breadth`, initializing them in `__init__()`, printing them from within the class, and instantiating `Rectangle` to trigger the constructor was written, executed, and verified successfully.
