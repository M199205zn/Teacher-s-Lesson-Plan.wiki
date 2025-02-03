

## **Activity: Arithmetic Operators – Calculator Program**
### **Objective:**  
- Understand and use arithmetic operators: `+`, `-`, `*`, `/`, `%`, `**`  
- Take user inputs and perform calculations  
- Display the computed results  

### **Instructions:**  
Analyze the code snippets below and answer the **questions** at each step. Afterward, combine all steps to form a complete program.

---

### **Taking Input from the User**  
```python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
```
🔹 **Question:** What data type is being used for `num1` and `num2`? Why is `float()` necessary?

---

### **Performing Arithmetic Operations**  
```python
sum_result = num1 + num2
difference = num1 - num2
product = num1 * num2
quotient = num1 / num2
modulus = num1 % num2
exponentiation = num1 ** num2
```
🔹 **Question:** What will be the result of `num1 % num2` if `num1 = 10` and `num2 = 3`?  
🔹 **Question:** What does `num1 ** num2` mean? How is it different from `num1 * num2`?

---

### **Displaying Results**  
```python
print(f"Addition: {sum_result}")
print(f"Subtraction: {difference}")
print(f"Multiplication: {product}")
print(f"Division: {quotient}")
print(f"Modulus: {modulus}")
print(f"Exponentiation: {exponentiation}")
```
🔹 **Question:** Why are we using `f""` (formatted strings) instead of `"Addition: " + sum_result`?  
🔹 **Question:** What will happen if `num2 = 0` and we try `num1 / num2`? How can we prevent an error?

---
