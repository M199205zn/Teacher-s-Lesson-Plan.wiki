**(how to read the formula)**

You can read \( T(n) \leq c \cdot f(n), \text{ for all } n \geq n_0 \) as:

**"The function \( T(n) \), which represents the runtime of an algorithm, is less than or equal to \( c \) times \( f(n) \), where \( c \) is a constant, for all values of \( n \) greater than or equal to \( n_0 \)."**

This means that \( f(n) \), scaled by \( c \), acts as an upper bound for \( T(n) \) when \( n \) is sufficiently large (\( n \geq n_0 \)).

### **Mathematical Representation:**
\[
T(n) \leq c \cdot f(n), \quad \text{for all } n \geq n_0
\]

---

### **Reading This Statement:**
1. **\( T(n) \):**
   - This represents the actual runtime or resource usage (time or space) of an algorithm as a function of the input size \( n \).

2. **\( f(n) \):**
   - This is the upper bound function that approximates how \( T(n) \) grows as \( n \) increases.

3. **\( c \):**
   - A constant multiplier that adjusts \( f(n) \) to ensure it is greater than or equal to \( T(n) \) for all sufficiently large \( n \).

4. **\( n_0 \):**
   - A threshold value for the input size \( n \). After this point (\( n \geq n_0 \)), \( f(n) \) multiplied by the constant \( c \) always bounds \( T(n) \).

5. **Inequality \( T(n) \leq c \cdot f(n) \):**
   - This states that for all input sizes \( n \) greater than or equal to \( n_0 \), the actual runtime \( T(n) \) of the algorithm will not exceed the scaled upper bound \( c \cdot f(n) \).

---

### **What This Means in Practice:**
This is the formal definition of **Big \( O \) Notation**. It ensures that the growth rate of the algorithm's runtime (\( T(n) \)) is at most \( f(n) \), scaled by a constant factor \( c \), for sufficiently large input sizes.

---

### **Example: Linear Search**
Suppose the runtime of a linear search algorithm is:
\[
T(n) = 5n + 3
\]

#### Step-by-Step:
1. **Identify \( f(n) \):**
   - Let \( f(n) = n \). This is a simple approximation of the algorithm’s growth rate.

2. **Find \( c \):**
   - Choose \( c = 6 \). This ensures \( c \cdot f(n) = 6n \) is always greater than or equal to \( T(n) = 5n + 3 \) for large \( n \).

3. **Find \( n_0 \):**
   - Solve \( T(n) \leq c \cdot f(n) \):
     \[
     5n + 3 \leq 6n
     \]
     Simplify:
     \[
     3 \leq n
     \]
     So \( n_0 = 3 \).

#### Conclusion:
For \( n \geq 3 \), the inequality \( T(n) \leq 6n \) holds, meaning the runtime of the linear search is \( O(n) \).

---

**(CODE Explanation)**

1. Constant Time 0(1)
### **Explanation of the Code:**
```python
def constant_algo(arr):
    return arr[0]  # Always takes one step, irrespective of array size.
```

#### **1. Function Purpose**
- This function, `constant_algo`, takes a list (`arr`) as input and returns the **first element** of the list.

#### **2. Step-by-Step Execution**
- The function does **one** operation: it accesses the first element (`arr[0]`).
- This operation is performed **in constant time**, regardless of how long the list (`arr`) is.

#### **3. Time Complexity Analysis**
- Accessing an element in a list by index (e.g., `arr[0]`) is a **constant-time operation** because it does not depend on the length of the list.
- In **Big \( O \) Notation**, this is represented as:
  \[
  O(1)
  \]
  meaning the execution time remains the same **regardless** of the input size.

#### **4. Example Usage**
```python
numbers = [10, 20, 30, 40, 50]
print(constant_algo(numbers))  # Output: 10
```
- Even if `numbers` contains **millions** of elements, the function still performs **only one** operation.

#### **5. Key Takeaways**
✅ **Fast and Efficient**: Runs in constant time.  
✅ **Independent of Input Size**: Works the same whether the list has 1 element or 1,000,000 elements.  
✅ **Use Case**: Useful when you need quick access to the first element of a collection.

---
2. Linear Time 0(n)

### **Explanation of the Code:**
```python
def linear_algo(arr):
    for x in arr:
        print(x)  # Iterates through all elements.
```

#### **1. Function Purpose**
- The function `linear_algo` takes a list (`arr`) as input.
- It **iterates through every element** in the list and prints it.

#### **2. Step-by-Step Execution**
- The `for` loop starts from the first element of `arr` and continues until the last element.
- Each element is printed one by one.

#### **3. Time Complexity Analysis**
- The loop runs **once for each element** in `arr`.
- If `arr` has \( n \) elements, the loop executes \( n \) times.
- Since each iteration involves a constant-time operation (`print(x)`), the total time complexity is:

  \[
  O(n)
  \]

  This means the runtime grows **linearly** with the size of the input.

#### **4. Example Usage**
```python
numbers = [10, 20, 30, 40, 50]
linear_algo(numbers)
```
**Output:**
```
10
20
30
40
50
```
- If the list has 5 elements, it prints 5 times.
- If the list has 1,000 elements, it prints 1,000 times.

#### **5. Key Takeaways**
✅ **Linear Growth**: The execution time increases **proportionally** to the input size.  
✅ **Big \( O(n) \) Complexity**: The function runs in **linear time**.  
✅ **Use Case**: Useful for processing **each element** in a list, such as searching, filtering, or modifying data.

---

3. Quadric Time 

### **Explanation of the Code:**
```python
def quadratic_algo(arr):
    for i in arr:
        for j in arr:
            print(i, j)  # Nested loops over the same array.
```

#### **1. Function Purpose**
- The function `quadratic_algo` takes a list (`arr`) as input.
- It uses **nested loops** to iterate over the elements in the array twice:
  - The outer loop (with `i`) iterates through each element in `arr`.
  - The inner loop (with `j`) also iterates through each element in `arr` for every iteration of the outer loop.

#### **2. Step-by-Step Execution**
- For each element `i` in `arr`, the inner loop runs through all elements `j` in `arr`.
- This means for each element in `arr`, the function prints a combination of each `i` and `j`.

#### **3. Time Complexity Analysis**
- The outer loop runs \( n \) times, where \( n \) is the number of elements in `arr`.
- The inner loop also runs \( n \) times for each iteration of the outer loop.
- As a result, the total number of iterations is:
  \[
  n \times n = n^2
  \]
- Since the print operation is \( O(1) \), the overall time complexity is:
  \[
  O(n^2)
  \]

  This means the execution time grows **quadratically** with the size of the input.

#### **4. Example Usage**
```python
numbers = [10, 20, 30]
quadratic_algo(numbers)
```
**Output:**
```
10 10
10 20
10 30
20 10
20 20
20 30
30 10
30 20
30 30
```
- For each element in `numbers`, the function prints all combinations of elements in the list.

#### **5. Key Takeaways**
✅ **Quadratic Growth**: The execution time increases as the **square** of the input size.  
✅ **Big \( O(n^2) \) Complexity**: The function runs in **quadratic time**.  
✅ **Use Case**: This is common in algorithms that involve comparing all pairs of elements, such as **bubble sort** or **matrix multiplication**.

Would you like to explore an example with a different complexity, such as **logarithmic time**? 😊

