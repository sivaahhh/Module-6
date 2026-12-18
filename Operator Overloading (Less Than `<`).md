# 🐍 Python OOP: Operator Overloading (Less Than `<`)
# NAME: SIVA SAKTHI A 
# REG NO:212224223005
## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
~~~
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"

ob1 = A(2)
ob2 = A(3)

print(ob1 < ob2)
~~~
## Output
<img width="232" height="48" alt="image" src="https://github.com/user-attachments/assets/cf587ea0-7dcd-4546-8dbd-c94bdfc92c1c" />

## Result
Thus, the Python program was executed successfully to demonstrate operator overloading by redefining the less than (<) operator using the __lt__() method.
