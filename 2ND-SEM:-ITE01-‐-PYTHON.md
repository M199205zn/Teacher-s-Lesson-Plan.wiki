

### Python Basic Syntax: Printing to the Screen
In Python, the `print()` function is used to display text, numbers, or other data on the screen. It’s one of the most commonly used functions, especially for beginners.

#### Syntax of `print()`
```python
print(value1, value2, ..., sep=' ', end='\n', file=sys.stdout, flush=False)
```

- **`value1, value2, ...`**: The values you want to print. These can be strings, numbers, variables, or expressions.
- **`sep=' '`**: (Optional) Specifies the separator between values. By default, it’s a space.
- **`end='\n'`**: (Optional) Specifies what to print at the end. By default, it’s a newline (`\n`), which moves the cursor to the next line.
- **`file`**: (Optional) Specifies where to print the output. By default, it’s the screen (`sys.stdout`).
- **`flush`**: (Optional) If `True`, forces the output to be written immediately. By default, it’s `False`.

---

### Examples of `print()`

#### 1. Printing a Simple String
```python
print("Hello, World!")
```

**Output:**
```
Hello, World!
```

- The text `"Hello, World!"` is a **string** (enclosed in quotes).
- The `print()` function displays it on the screen.

---

#### 2. Printing Multiple Values
You can print multiple values separated by commas. By default, they are separated by a space.

```python
print("Hello", "World", 123)
```

**Output:**
```
Hello World 123
```

- `"Hello"`, `"World"`, and `123` are printed with spaces in between.

---

#### 3. Changing the Separator (`sep`)
You can change the separator between values using the `sep` parameter.

```python
print("Hello", "World", 123, sep="-")
```

**Output:**
```
Hello-World-123
```

- The `sep='-'` replaces the default space with a hyphen.

---

#### 4. Changing the End Character (`end`)
By default, `print()` adds a newline (`\n`) at the end. You can change this behavior using the `end` parameter.

```python
print("Hello", end=" ")
print("World")
```

**Output:**
```
Hello World
```

- The `end=" "` replaces the default newline with a space, so the next `print()` continues on the same line.

---

#### 5. Printing Variables
You can print the value of variables.

```python
name = "Alice"
age = 25
print("Name:", name, "Age:", age)
```

**Output:**
```
Name: Alice Age: 25
```

- The variables `name` and `age` are printed along with the text.

---

#### 6. Printing Expressions
You can print the result of an expression directly.

```python
print(10 + 5)  # Output: 15
print("The sum is:", 10 + 5)  # Output: The sum is: 15
```

---

### Example Program: Printing to the Screen
Here’s a simple program that demonstrates the use of `print()`:

```python
# Define some variables
name = "Alice"
age = 25
height = 5.6

# Print a welcome message
print("Welcome to Python Programming!")

# Print the variables
print("Name:", name)
print("Age:", age)
print("Height:", height)

# Print multiple values with a custom separator
print("Details:", name, age, height, sep=" | ")

# Print without a newline at the end
print("Thank you for learning Python!", end=" ")
print("Keep practicing!")
```

**Output:**
```
Welcome to Python Programming!
Name: Alice
Age: 25
Height: 5.6
Details: Alice | 25 | 5.6
Thank you for learning Python! Keep practicing!
```

---

### Key Takeaways
- Use `print()` to display output on the screen.
- You can print strings, numbers, variables, and expressions.
- Customize the output using `sep` and `end`.
- Practice by writing simple programs to print different types of data.
