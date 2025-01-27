### PHP Arithmetic Operations Activity

**Activity Title**: Practicing Arithmetic Operations in PHP

**Objective**:  
Students will demonstrate their understanding of PHP arithmetic operators by creating a PHP program that performs and displays the results of various arithmetic operations.

---

#### **Instructions**:  

1. Create a new PHP file called `arithmetic_operations.php`.  
2. In this activity, you will:
   - Declare and initialize two variables with numeric values.
   - Perform the following arithmetic operations using the variables:
     - Addition
     - Subtraction
     - Multiplication
     - Division
     - Modulus
     - Exponentiation (if using PHP 5.6+)
   - Display the results of each operation with descriptive labels.  
3. Write your code in a clean and organized manner with proper comments.  
4. Save and run your script on a local server (e.g., XAMPP or WAMP) to test its functionality.  

---

#### **Example Output**:  
Assuming the two variables are `$a = 15` and `$b = 4`, your program output might look like this:  

```
PHP Arithmetic Operations:

Addition of 15 and 4: 19  
Subtraction of 15 and 4: 11  
Multiplication of 15 and 4: 60  
Division of 15 by 4: 3.75  
Modulus of 15 and 4: 3  
Exponentiation of 15 to the power of 4: 50625  
```

---

#### **Starter Code**:
```php
<?php
// Declare and initialize variables
$a = 15;
$b = 4;

// Perform arithmetic operations
$addition = $a + $b;
$subtraction = $a - $b;
$multiplication = $a * $b;
$division = $a / $b;
$modulus = $a % $b;
$exponentiation = $a ** $b; // Only if using PHP 5.6+

// Display results
echo "PHP Arithmetic Operations:\n\n";
echo "Addition of $a and $b: $addition\n";
echo "Subtraction of $a and $b: $subtraction\n";
echo "Multiplication of $a and $b: $multiplication\n";
echo "Division of $a by $b: $division\n";
echo "Modulus of $a and $b: $modulus\n";
echo "Exponentiation of $a to the power of $b: $exponentiation\n";
?>
```

---

#### **Additional Challenge**:  
1. Allow the user to input two numbers via a simple HTML form and process the arithmetic operations using PHP.  
2. Display the results dynamically based on the user inputs.