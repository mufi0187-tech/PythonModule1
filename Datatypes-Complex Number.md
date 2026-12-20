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
a = int(input("Enter the real part: "))
b = int(input("Enter the imaginary part: "))

x = complex(a, b)

print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```

> **Source:** [`programs/complex_number.py`](programs/complex_number.py)

## Output

```text
Enter the real part: 4
Enter the imaginary part: 5
Complex number: (4+5j)
Real part: 4.0
Imaginary part: 5.0
```

<img width="920" height="511" alt="image" src="https://github.com/user-attachments/assets/9612d16b-02b5-43ea-a235-71aea50561e8" />


## Result

Thus, the Python program to create a complex number from two integer inputs and print its real and imaginary parts was executed successfully and the output was verified.
