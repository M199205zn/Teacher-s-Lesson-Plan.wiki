### **Non Graded Laboratory Activities (Let Us Solve this) Let's Gooooo!**

#### **Activity 1: Analyze Space Complexity**
- **Objective**: Calculate the space complexity of given algorithms.
- **Task**: Provide students with the following algorithms:
  1. Linear Search
  2. Binary Search
  3. Merge Sort
- **Instructions**: Analyze the space complexity for each algorithm and identify fixed vs variable parts.

#### **Activity 2: Optimize Recursive Function**
- **Objective**: Reduce the auxiliary space used in a recursive function.
- **Task**: Convert the following recursive Fibonacci function into an iterative version.
  ```python
  def fibonacci_recursive(n):
      if n <= 1:
          return n
      return fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2)
  ```
- **Expected Output**: Demonstrate reduced space complexity from \( O(n) \) to \( O(1) \).

#### **Activity 3: Implement Dynamic Programming**
- **Objective**: Practice using additional space to optimize algorithms.
- **Task**: Write a program to compute the minimum number of coins needed for a given amount using dynamic programming.
  - Input: Array of coin denominations and a target amount.
  - Output: Minimum number of coins required.
- **Expected Complexity**:
  - Time Complexity: \( O(n \times k) \), where \( n \) is the number of denominations and \( k \) is the target amount.
  - Space Complexity: \( O(k) \).

---

### **3. Assessment and Reflection**

#### **Quiz Questions**
1. Define space complexity and its importance in algorithm analysis.
2. What is the space complexity of the following code snippet?
   ```python
   def sum_array(arr):
       total = 0
       for num in arr:
           total += num
       return total
   ```
   - \( O(1) \).

3. How does the space complexity of merge sort compare to quicksort?

#### **Reflection Questions**
- Why is space complexity critical in memory-constrained environments?
- How does analyzing space complexity help in selecting the appropriate data structure for a problem?
