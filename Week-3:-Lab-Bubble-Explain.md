<html><head></head><body><h3><strong>Step-by-Step Explanation of Bubble Sort and Merge Sort in Python</strong></h3>
<hr>
<h2><strong>1. Bubble Sort - Step by Step</strong></h2>
<p>Bubble Sort repeatedly swaps adjacent elements if they are in the wrong order.</p>
<h3>Example Input:</h3>
<pre><code class="language-plaintext">arr = [64, 34, 25, 12, 22, 11, 90]
</code></pre>
<h4><strong>First Pass:</strong></h4>
<ul>
<li>Compare <code inline="">64</code> and <code inline="">34</code> → Swap → <code inline="">[34, 64, 25, 12, 22, 11, 90]</code></li>
<li>Compare <code inline="">64</code> and <code inline="">25</code> → Swap → <code inline="">[34, 25, 64, 12, 22, 11, 90]</code></li>
<li>Compare <code inline="">64</code> and <code inline="">12</code> → Swap → <code inline="">[34, 25, 12, 64, 22, 11, 90]</code></li>
<li>Compare <code inline="">64</code> and <code inline="">22</code> → Swap → <code inline="">[34, 25, 12, 22, 64, 11, 90]</code></li>
<li>Compare <code inline="">64</code> and <code inline="">11</code> → Swap → <code inline="">[34, 25, 12, 22, 11, 64, 90]</code></li>
<li>Compare <code inline="">64</code> and <code inline="">90</code> → No Swap → <code inline="">[34, 25, 12, 22, 11, 64, 90]</code></li>
</ul>
<p>After the first pass, <code inline="">90</code> is in its correct position.</p>
<h4><strong>Second Pass:</strong></h4>
<ul>
<li>Similar process repeats, ignoring the last sorted element (<code inline="">90</code>).</li>
</ul>
<h4><strong>Final Sorted Array:</strong></h4>
<pre><code class="language-plaintext">[11, 12, 22, 25, 34, 64, 90]
</code></pre>
<p><strong>Code Breakdown:</strong></p>
<pre><code class="language-python">def bubble_sort(arr):
    n = len(arr)
    for i in range(n - 1):  # Outer loop: passes
        swapped = False
        for j in range(n - i - 1):  # Inner loop: comparing adjacent elements
            if arr[j] &gt; arr[j + 1]:  # Swap if needed
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:  # If no swaps happened, break early (optimization)
            break
</code></pre>
<ul>
<li><strong>Best case (already sorted list)</strong>: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span> (early stopping)</li>
<li><strong>Worst case (reverse sorted list)</strong>: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><msup><mi>n</mi><mn>2</mn></msup><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n^2)</annotation></semantics></math></span> (full passes needed)</li>
</ul>
<hr>
<h2><strong>2. Merge Sort - Step by Step</strong></h2>
<p>Merge Sort follows a <strong>divide and conquer</strong> approach.</p>
<h3>Example Input:</h3>
<pre><code class="language-plaintext">arr = [64, 34, 25, 12, 22, 11, 90]
</code></pre>
<h3><strong>Step 1: Divide</strong></h3>
<p>The array is recursively split into halves:</p>
<pre><code class="language-plaintext">[64, 34, 25, 12, 22, 11, 90]
↓
[64, 34, 25]      [12, 22, 11, 90]
↓
[64] [34, 25]     [12, 22] [11, 90]
↓
[64] [34] [25]    [12] [22] [11] [90]  (Base case: Single-element arrays)
</code></pre>
<h3><strong>Step 2: Merge</strong></h3>
<p>Now, sorted halves are merged back:</p>
<pre><code class="language-plaintext">[34, 25] → [25, 34]
[11, 90] → [11, 90]
[12, 22] → [12, 22]
</code></pre>
<p>Then:</p>
<pre><code class="language-plaintext">[25, 34, 64]    [11, 12, 22, 90]
↓
[11, 12, 22, 25, 34, 64, 90]  (Final sorted array)
</code></pre>
<p><strong>Code Breakdown:</strong></p>
<pre><code class="language-python">def merge_sort(arr):
    if len(arr) &gt; 1:  # Base case: Stop when a single element remains
        mid = len(arr) // 2  # Find middle index
        left_half = arr[:mid]  # Split into left
        right_half = arr[mid:]  # Split into right

        merge_sort(left_half)  # Recursively sort left half
        merge_sort(right_half)  # Recursively sort right half

        i = j = k = 0  # Pointers for left, right, and merged array

        # Merge process
        while i &lt; len(left_half) and j &lt; len(right_half):
            if left_half[i] &lt; right_half[j]:  
                arr[k] = left_half[i]  # Pick smaller element
                i += 1
            else:
                arr[k] = right_half[j]
                j += 1
            k += 1

        # Copy remaining elements (if any)
        while i &lt; len(left_half):
            arr[k] = left_half[i]
            i += 1
            k += 1

        while j &lt; len(right_half):
            arr[k] = right_half[j]
            j += 1
            k += 1
</code></pre>
<ul>
<li><strong>Time complexity:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mi>log</mi><mo>⁡</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n \log n)</annotation></semantics></math></span> (dividing the array and merging takes logarithmic steps)</li>
<li><strong>Space complexity:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span> (needs extra space for merging)</li>
</ul>
<hr>
<h2><strong>Key Takeaways</strong></h2>

Feature | Bubble Sort | Merge Sort
-- | -- | --
Algorithm Type | Iterative | Recursive (Divide & Conquer)
Best Case Complexity | O(n)O(n) | O(nlog⁡n)O(n \log n)
Worst Case Complexity | O(n2)O(n^2) | O(nlog⁡n)O(n \log n)
Space Complexity | O(1)O(1) | O(n)O(n)
Stability | ✅ Yes | ✅ Yes
Use Case | Small datasets | Large datasets
