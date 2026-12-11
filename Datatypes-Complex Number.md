# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program

```python
a = int(input("Enter real part: "))
b = int(input("Enter imaginary part: "))
x = complex(a, b)
print(x)
print(x.real)
print(x.imag)
```

## Output

```text
PS C:\Python-Lab-Record\Module1> python Question-4.py
Enter real part: 4
Enter imaginary part: 5
(4+5j)
4.0
5.0
```

![Output Screenshot](screenshots/Question-4.png)

## Result

Thus, the Python program has been written and executed successfully.
