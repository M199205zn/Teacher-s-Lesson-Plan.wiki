<html><head></head><body><h3><strong>PHP Hands-on Activities: Input and Output Handling</strong></h3>
<p>These activities will help you practice <strong>handling user input</strong> and <strong>displaying output</strong> in PHP.</p>
<hr>
<h2><strong>Activity 1: Basic User Input and Output</strong></h2>
<p>🔹 <strong>Goal:</strong> Get user input via a form and display it on the same page.</p>
<h3><strong>Steps:</strong></h3>
<ol>
<li>Create an HTML form with <code inline="">name</code> and <code inline="">email</code> fields.</li>
<li>Submit the form using the <code inline="">POST</code> method.</li>
<li>Display the user input using PHP.</li>
</ol>
<h3><strong>Code:</strong></h3>
<pre><code class="language-php">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;PHP Input and Output&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;

&lt;h2&gt;User Input Form&lt;/h2&gt;
&lt;form method="POST"&gt;
    &lt;label for="name"&gt;Name:&lt;/label&gt;
    &lt;input type="text" id="name" name="name" required&gt;&lt;br&gt;&lt;br&gt;

    &lt;label for="email"&gt;Email:&lt;/label&gt;
    &lt;input type="email" id="email" name="email" required&gt;&lt;br&gt;&lt;br&gt;

    &lt;input type="submit" name="submit" value="Submit"&gt;
&lt;/form&gt;

&lt;?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = htmlspecialchars($_POST['name']);
    $email = htmlspecialchars($_POST['email']);

    echo "&lt;h3&gt;Output:&lt;/h3&gt;";
    echo "Hello, &lt;strong&gt;$name&lt;/strong&gt;!&lt;br&gt;";
    echo "Your email is &lt;strong&gt;$email&lt;/strong&gt;.";
}
?&gt;

&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<h3><strong>Expected Output:</strong></h3>
<p>When you enter <code inline="">John Doe</code> and <code inline="">john@example.com</code>, you should see:</p>
<pre><code>Hello, John Doe!
Your email is john@example.com.
</code></pre>
<hr>
<h2><strong>Activity 2: Handling Number Input and Performing Arithmetic</strong></h2>
<p>🔹 <strong>Goal:</strong> Accept two numbers from the user and perform addition.</p>
<h3><strong>Code:</strong></h3>
<pre><code class="language-php">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Simple Calculator&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;

&lt;h2&gt;Simple Addition Calculator&lt;/h2&gt;
&lt;form method="POST"&gt;
    &lt;label for="num1"&gt;Enter First Number:&lt;/label&gt;
    &lt;input type="number" id="num1" name="num1" required&gt;&lt;br&gt;&lt;br&gt;

    &lt;label for="num2"&gt;Enter Second Number:&lt;/label&gt;
    &lt;input type="number" id="num2" name="num2" required&gt;&lt;br&gt;&lt;br&gt;

    &lt;input type="submit" name="calculate" value="Calculate"&gt;
&lt;/form&gt;

&lt;?php
if (isset($_POST['calculate'])) {
    $num1 = $_POST['num1'];
    $num2 = $_POST['num2'];
    $sum = $num1 + $num2;

    echo "&lt;h3&gt;Result:&lt;/h3&gt;";
    echo "$num1 + $num2 = &lt;strong&gt;$sum&lt;/strong&gt;";
}
?&gt;

&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<h3><strong>Expected Output:</strong></h3>
<p>If you enter <code inline="">5</code> and <code inline="">10</code>, the result will be:</p>
<pre><code>5 + 10 = 15
</code></pre>
<hr>
<h2><strong>Activity 3: Handling Dropdown Input and Displaying a Message</strong></h2>
<p>🔹 <strong>Goal:</strong> Let the user choose a favorite color from a dropdown and display a message.</p>
<h3><strong>Code:</strong></h3>
<pre><code class="language-php">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Choose Your Favorite Color&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;

&lt;h2&gt;Choose Your Favorite Color&lt;/h2&gt;
&lt;form method="POST"&gt;
    &lt;label for="color"&gt;Select a Color:&lt;/label&gt;
    &lt;select id="color" name="color"&gt;
        &lt;option value="Red"&gt;Red&lt;/option&gt;
        &lt;option value="Blue"&gt;Blue&lt;/option&gt;
        &lt;option value="Green"&gt;Green&lt;/option&gt;
        &lt;option value="Yellow"&gt;Yellow&lt;/option&gt;
    &lt;/select&gt;
    &lt;br&gt;&lt;br&gt;
    &lt;input type="submit" name="submit" value="Show Color"&gt;
&lt;/form&gt;

&lt;?php
if (isset($_POST['submit'])) {
    $color = $_POST['color'];
    echo "&lt;h3&gt;Output:&lt;/h3&gt;";
    echo "Your favorite color is &lt;strong style='color:$color;'&gt;$color&lt;/strong&gt;!";
}
?&gt;

&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<h3><strong>Expected Output:</strong></h3>
<p>If you select <strong>Blue</strong>, the output will be:</p>
<pre><code>Your favorite color is Blue!  (Displayed in blue text)
</code></pre>
<hr>
<h2><strong>Activity 4: Handling Radio Buttons for Gender Selection</strong></h2>
<p>🔹 <strong>Goal:</strong> Let the user select their gender and display it.</p>
<h3><strong>Code:</strong></h3>
<pre><code class="language-php">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Select Your Gender&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;

&lt;h2&gt;Choose Your Gender&lt;/h2&gt;
&lt;form method="POST"&gt;
    &lt;input type="radio" id="male" name="gender" value="Male" required&gt;
    &lt;label for="male"&gt;Male&lt;/label&gt;

    &lt;input type="radio" id="female" name="gender" value="Female" required&gt;
    &lt;label for="female"&gt;Female&lt;/label&gt;
    
    &lt;br&gt;&lt;br&gt;
    &lt;input type="submit" name="submit" value="Submit"&gt;
&lt;/form&gt;

&lt;?php
if (isset($_POST['submit'])) {
    $gender = $_POST['gender'];
    echo "&lt;h3&gt;Output:&lt;/h3&gt;";
    echo "You selected &lt;strong&gt;$gender&lt;/strong&gt;.";
}
?&gt;

&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<h3><strong>Expected Output:</strong></h3>
<p>If you select <strong>Male</strong>, the result will be:</p>
<pre><code>You selected Male.
</code></pre>
<hr>
<h2><strong>Activity 5: Validating and Displaying User Input</strong></h2>
<p>🔹 <strong>Goal:</strong> Validate input and display an error if the user enters an empty value.</p>
<h3><strong>Code:</strong></h3>
<pre><code class="language-php">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Input Validation&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;

&lt;h2&gt;Enter Your Age&lt;/h2&gt;
&lt;form method="POST"&gt;
    &lt;label for="age"&gt;Age:&lt;/label&gt;
    &lt;input type="number" id="age" name="age"&gt;&lt;br&gt;&lt;br&gt;

    &lt;input type="submit" name="submit" value="Submit"&gt;
&lt;/form&gt;

&lt;?php
if (isset($_POST['submit'])) {
    if (empty($_POST['age'])) {
        echo "&lt;p style='color:red;'&gt;Error: Age field cannot be empty!&lt;/p&gt;";
    } else {
        $age = $_POST['age'];
        echo "&lt;h3&gt;Output:&lt;/h3&gt;";
        echo "You are &lt;strong&gt;$age&lt;/strong&gt; years old.";
    }
}
?&gt;

&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<h3><strong>Expected Output:</strong></h3>
<ul>
<li>If the user submits without entering anything:
<pre><code>Error: Age field cannot be empty!
</code></pre>
</li>
<li>If they enter <code inline="">21</code>:
<pre><code>You are 21 years old.
</code></pre>
</li>
</ul>
<hr>
<h2><strong>Conclusion</strong></h2>

Activity | Concept Practiced
-- | --
Activity 1 | Basic form handling with text inputs
Activity 2 | Number input and arithmetic operations
Activity 3 | Dropdown selection and displaying results
Activity 4 | Handling radio button input
Activity 5 | Validating input and displaying errors

