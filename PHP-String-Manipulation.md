<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the <strong>expanded version</strong> of your PHP string functions, including explanations, examples, and expected outputs! 🚀</p>
<hr>
<h1><strong>PHP String Manipulation (Extended)</strong></h1>
<p>PHP provides various functions to <strong>work with strings efficiently</strong>. Let's go through each function with detailed explanations, examples, and outputs.</p>
<hr>
<h3><strong>1. <code inline="">strlen($string)</code> - Get String Length</strong></h3>
<p>Returns the number of characters (including spaces) in a string.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
$string = "Hello World";
echo strlen($string);
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>11
</code></pre>
<p>✅ <strong>Why?</strong> The string <code inline="">"Hello World"</code> contains 11 characters, including the space.</p>
<hr>
<h3><strong>2. <code inline="">strpos($string, 'o')</code> - Find First Occurrence of a Character</strong></h3>
<p>Finds the position of the <strong>first</strong> occurrence of a substring in a string. The index starts at <strong>0</strong>.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo strpos("Hello World", 'o');
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>4
</code></pre>
<p>✅ <strong>Why?</strong> The first <code inline="">'o'</code> appears at index <strong>4</strong> in <code inline="">"Hello World"</code>.</p>
<hr>
<h3><strong>3. <code inline="">strrpos($string, 'o')</code> - Find Last Occurrence of a Character</strong></h3>
<p>Finds the position of the <strong>last</strong> occurrence of a substring.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo strrpos("Hello World", 'o');
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>7
</code></pre>
<p>✅ <strong>Why?</strong> The last <code inline="">'o'</code> appears at index <strong>7</strong>.</p>
<hr>
<h3><strong>4. <code inline="">strrev($string)</code> - Reverse a String</strong></h3>
<p>Reverses the string completely.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo strrev("Hello World");
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>dlroW olleH
</code></pre>
<p>✅ <strong>Why?</strong> <code inline="">"Hello World"</code> is reversed to <code inline="">"dlroW olleH"</code>.</p>
<hr>
<h3><strong>5. <code inline="">strtolower($string)</code> - Convert to Lowercase</strong></h3>
<p>Converts all characters in the string to lowercase.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo strtolower("Hello WORLD");
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>hello world
</code></pre>
<p>✅ <strong>Why?</strong> <code inline="">"Hello WORLD"</code> is converted to <code inline="">"hello world"</code>.</p>
<hr>
<h3><strong>6. <code inline="">strtoupper($string)</code> - Convert to Uppercase</strong></h3>
<p>Converts all characters in the string to uppercase.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo strtoupper("Hello World");
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>HELLO WORLD
</code></pre>
<p>✅ <strong>Why?</strong> All letters are converted to uppercase.</p>
<hr>
<h3><strong>7. <code inline="">ucwords($string)</code> - Capitalize Each Word</strong></h3>
<p>Capitalizes the first letter of <strong>each</strong> word.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo ucwords("hello world");
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>Hello World
</code></pre>
<p>✅ <strong>Why?</strong> The first letter of both <code inline="">"hello"</code> and <code inline="">"world"</code> is capitalized.</p>
<hr>
<h3><strong>8. <code inline="">str_replace($search, $replace, $string)</code> - Replace Text</strong></h3>
<p>Replaces occurrences of a substring with another.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo str_replace("World", "Everyone", "Hello World");
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>Hello Everyone
</code></pre>
<p>✅ <strong>Why?</strong> <code inline="">"World"</code> is replaced with <code inline="">"Everyone"</code>.</p>
<hr>
<h3><strong>9. <code inline="">substr($string, $start, $length)</code> - Extract a Substring</strong></h3>
<p>Extracts a portion of a string.</p>
<h4><strong>Example 1 (Extract First 5 Characters):</strong></h4>
<pre><code class="language-php">&lt;?php
echo substr("Hello World", 0, 5);
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>Hello
</code></pre>
<h4><strong>Example 2 (Extract From Index 5 Onward):</strong></h4>
<pre><code class="language-php">&lt;?php
echo substr("Hello World", 5);
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code> World
</code></pre>
<p>✅ <strong>Why?</strong></p>
<ul>
<li>
<p><code inline="">substr($string, 0, 5)</code> extracts <code inline="">"Hello"</code>.</p>
</li>
<li>
<p><code inline="">substr($string, 5)</code> extracts everything <strong>from index 5 onward</strong>.</p>
</li>
</ul>
<hr>
<h3><strong>10. <code inline="">str_starts_with($string, 'Hello')</code> - Check if String Starts with a Specific Word</strong></h3>
<p>Checks if a string <strong>starts</strong> with a specific word.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
if (str_starts_with("Hello World", "Hello")) {
  echo "YES";
}
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>YES
</code></pre>
<p>✅ <strong>Why?</strong> <code inline="">"Hello World"</code> <strong>starts</strong> with <code inline="">"Hello"</code>.</p>
<hr>
<h3><strong>11. <code inline="">str_ends_with($string, 'ld')</code> - Check if String Ends with a Specific Word</strong></h3>
<p>Checks if a string <strong>ends</strong> with a specific word.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
if (str_ends_with("Hello World", "ld")) {
  echo "YES";
}
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>YES
</code></pre>
<p>✅ <strong>Why?</strong> <code inline="">"Hello World"</code> <strong>ends</strong> with <code inline="">"ld"</code>.</p>
<hr>
<h3><strong>12. <code inline="">str_repeat($string, $times)</code> - Repeat a String</strong></h3>
<p>Repeats the string multiple times.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo str_repeat("PHP ", 3);
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>PHP PHP PHP 
</code></pre>
<p>✅ <strong>Why?</strong> <code inline="">"PHP "</code> is repeated <strong>3 times</strong>.</p>
<hr>
<h3><strong>13. <code inline="">str_shuffle($string)</code> - Shuffle Characters</strong></h3>
<p>Randomly shuffles the characters in a string.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo str_shuffle("Hello");
?&gt;
</code></pre>
<h4><strong>Output (Example Output, May Vary):</strong></h4>
<pre><code>loHel
</code></pre>
<p>✅ <strong>Why?</strong> The characters are <strong>randomly shuffled</strong>.</p>
<hr>
<h3><strong>14. <code inline="">strcmp($string1, $string2)</code> - Compare Two Strings</strong></h3>
<p>Compares two strings lexicographically (case-sensitive).</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo strcmp("Hello", "hello");
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>-1
</code></pre>
<p>✅ <strong>Why?</strong></p>
<ul>
<li>
<p>Returns <strong>0</strong> if both strings are equal.</p>
</li>
<li>
<p>Returns <strong>positive</strong> if <code inline="">$string1 &gt; $string2</code>.</p>
</li>
<li>
<p>Returns <strong>negative</strong> if <code inline="">$string1 &lt; $string2</code>.</p>
</li>
<li>
<p><code inline="">"H"</code> (uppercase) is <strong>less than</strong> <code inline="">"h"</code> (lowercase), hence <strong>negative value</strong>.</p>
</li>
</ul>
<hr>
<h3><strong>15. <code inline="">addslashes($string)</code> - Add Escape Characters</strong></h3>
<p>Adds slashes before single (<code inline="">'</code>) and double (<code inline="">"</code>) quotes.</p>
<h4><strong>Example:</strong></h4>
<pre><code class="language-php">&lt;?php
echo addslashes("I'm a PHP developer!");
?&gt;
</code></pre>
<h4><strong>Output:</strong></h4>
<pre><code>I\'m a PHP developer!
</code></pre>
<p>✅ <strong>Why?</strong> The <code inline="">'</code> is escaped as <code inline="">\'</code>.</p>
<hr>
<h3><strong>Summary Table</strong></h3>

Function | Description | Example | Output
-- | -- | -- | --
strlen($string) | Get string length | strlen("Hello") | 5
strpos($string, 'o') | First occurrence of 'o' | strpos("Hello", 'o') | 4
strrpos($string, 'o') | Last occurrence of 'o' | strrpos("Hello", 'o') | 4
strrev($string) | Reverse string | strrev("Hello") | "olleH"
strtolower($string) | Convert to lowercase | strtolower("HELLO") | "hello"
strtoupper($string) | Convert to uppercase | strtoupper("hello") | "HELLO"
ucwords($string) | Capitalize each word | ucwords("hello world") | "Hello World"
str_replace() | Replace text | str_replace("World", "PHP", "Hello World") | "Hello PHP"
str_repeat() | Repeat string | str_repeat("Hi ", 3) | "Hi Hi Hi "


<hr>
<p>😂 That was a <strong>lot</strong> of string functions! Hope this satisfies your <strong>PHP hunger</strong>!<br>
Let me know if you need <strong>more examples</strong> or explanations. 🚀</p></body></html><!--EndFragment-->
</body>
</html>