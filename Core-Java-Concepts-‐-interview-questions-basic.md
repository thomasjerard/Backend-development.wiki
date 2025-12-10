<html><head></head><body><h1>Java Interview Wiki (1–60 Topics)</h1>
<h2>1. Introduction to Java</h2>
<p><strong>Q1. What is Java?</strong><br>
Java is a high-level, platform-independent, object-oriented programming language.</p>
<p><strong>Q2. Why is Java platform independent?</strong><br>
Because Java code is compiled into bytecode, which runs on the JVM.</p>
<hr>
<h2>2–5. JDK, JRE, JVM &amp; Setup</h2>
<p><strong>Q1. What is the difference between JDK, JRE, and JVM?</strong></p>
<ul>
<li>
<p><strong>JDK</strong> → Tools + JRE (for development)</p>
</li>
<li>
<p><strong>JRE</strong> → JVM + libraries (to run programs)</p>
</li>
<li>
<p><strong>JVM</strong> → Executes bytecode</p>
</li>
</ul>
<p><strong>Q2. Does JVM depend on OS?</strong><br>
Yes, JVM is OS-dependent.</p>
<hr>
<h2>6. How Java Works</h2>
<p><strong>Q1. Explain program execution flow.</strong></p>
<pre><code>Source Code → Compiler → Bytecode → JVM → Execution
</code></pre>
<hr>
<h2>7. Variables</h2>
<p><strong>Q1. Types of variables?</strong></p>
<ul>
<li>
<p>Local</p>
</li>
<li>
<p>Instance</p>
</li>
<li>
<p>Static</p>
</li>
</ul>
<hr>
<h2>8. Data Types</h2>
<p><strong>Q1. Primitive vs non-primitive?</strong></p>
<ul>
<li>
<p>Primitive → byte, short, int...</p>
</li>
<li>
<p>Non-primitive → String, arrays, classes</p>
</li>
</ul>
<hr>
<h2>9. Literals</h2>
<p><strong>Q1. What is a literal?</strong><br>
A constant value directly used in code.</p>
<hr>
<h2>10. Type Conversion</h2>
<p><strong>Q1. What is widening and narrowing?</strong></p>
<ul>
<li>
<p>Widening → smaller → larger (automatic)</p>
</li>
<li>
<p>Narrowing → larger → smaller (explicit cast)</p>
</li>
</ul>
<hr>
<h2>11–13. Operators</h2>
<p><strong>Q1. == vs equals()?</strong></p>
<ul>
<li>
<p><strong>==</strong> → compares references</p>
</li>
<li>
<p><strong>equals()</strong> → compares values</p>
</li>
</ul>
<hr>
<h2>14–17. Conditionals</h2>
<p><strong>Q1. When to use switch?</strong><br>
When checking multiple fixed values.</p>
<hr>
<h2>18–22. Loops</h2>
<p><strong>Q1. Which loop to use?</strong></p>
<ul>
<li>
<p>Known iterations → for</p>
</li>
<li>
<p>Unknown → while</p>
</li>
<li>
<p>Run at least once → do-while</p>
</li>
</ul>
<hr>
<h2>23. Classes and Objects</h2>
<p><strong>Q1. What is a class?</strong> Blueprint of an object.</p>
<p><strong>Q2. What is an object?</strong> Instance of a class created in heap.</p>
<hr>
<h2>25. Methods</h2>
<p><strong>Q1. What is a method?</strong> Block of reusable code.</p>
<hr>
<h2>26. Method Overloading</h2>
<p>Same method name, different parameters.</p>
<hr>
<h2>27. Stack &amp; Heap</h2>
<ul>
<li>
<p><strong>Stack</strong> → method calls, local variables</p>
</li>
<li>
<p><strong>Heap</strong> → objects</p>
</li>
</ul>
<hr>
<h2>28–34. Arrays</h2>
<p><strong>Q1. Why arrays?</strong> Store multiple values of same type.</p>
<p><strong>Q2. Jagged array?</strong> Arrays of arrays with different lengths.</p>
<hr>
<h2>35. String</h2>
<p><strong>Q1. What is String?</strong> Immutable sequence of characters.</p>
<hr>
<h2>36. Mutable vs Immutable</h2>
<p>Mutable classes → StringBuilder, StringBuffer</p>
<hr>
<h2>37. StringBuffer vs StringBuilder</h2>
<ul>
<li>
<p>Buffer → synchronized</p>
</li>
<li>
<p>Builder → fast</p>
</li>
</ul>
<hr>
<h2>38–39. Static</h2>
<p>Static variables created at class load time; static methods can't access instance variables.</p>
<hr>
<h2>40. Encapsulation</h2>
<p>Private fields + getters/setters.</p>
<hr>
<h2>41. Getters &amp; Setters</h2>
<p>Used for validation and control.</p>
<hr>
<h2>42. this Keyword</h2>
<p>Refers to current object.</p>
<hr>
<h2>43–44. Constructors</h2>
<p>Special method invoked on object creation.</p>
<hr>
<h2>45. Naming Convention</h2>
<ul>
<li>
<p>Class → PascalCase</p>
</li>
<li>
<p>Variable/method → camelCase</p>
</li>
<li>
<p>Constant → UPPER_SNAKE_CASE</p>
</li>
</ul>
<hr>
<h2>46. Anonymous Object</h2>
<pre><code>new Demo().show();
</code></pre>
<hr>
<h2>47–48. Inheritance</h2>
<p>Acquiring properties of parent class.</p>
<hr>
<h2>49. Single &amp; Multilevel Inheritance</h2>
<ul>
<li>
<p>Single → A → B</p>
</li>
<li>
<p>Multilevel → A → B → C</p>
</li>
</ul>
<hr>
<h2>50. Multiple Inheritance</h2>
<p>Not supported due to ambiguity. Available via interfaces.</p>
<hr>
<h2>51. this vs super</h2>
<ul>
<li>
<p>this() → calls current class constructor</p>
</li>
<li>
<p>super() → calls parent class constructor</p>
</li>
</ul>
<hr>
<h2>52. Method Overriding</h2>
<p>Runtime polymorphism.</p>
<hr>
<h2>53. Packages</h2>
<p>Grouping related classes.</p>
<pre><code>com.company.project.module
</code></pre>
<hr>
<h2>54. Access Modifiers</h2>

Modifier | Same Class | Same Package | Subclass | Everywhere
-- | -- | -- | -- | --
private | ✔ | ✖ | ✖ | ✖
default | ✔ | ✔ | ✖ | ✖
protected | ✔ | ✔ | ✔ | ✖
public | ✔ | ✔ | ✔ | ✔


<hr>
<h2>55. Polymorphism</h2>
<ul>
<li>
<p>Compile-time → Overloading</p>
</li>
<li>
<p>Runtime → Overriding</p>
</li>
</ul>
<hr>
<h2>56. Dynamic Method Dispatch</h2>
<pre><code class="language-java">class A { void show() { System.out.println("A"); }}
class B extends A { void show() { System.out.println("B"); }}
A obj = new B();
obj.show(); // Outputs B
</code></pre>
<hr>
<h2>57. Final Keyword</h2>
<pre><code class="language-java">final int X = 10;        // final variable
final void test() {}     // cannot override
final class A {}         // cannot extend
</code></pre>
<hr>
<h2>58. Object Class Methods</h2>
<pre><code class="language-java">class Person {
  int id;
  String name;
  public boolean equals(Object o) { /* override */ }
  public int hashCode() { /* override */ }
  public String toString() { return name; }
}
</code></pre>
<hr>
<h2>59. Upcasting &amp; Downcasting</h2>
<pre><code class="language-java">A obj = new B();    // upcasting
B obj2 = (B) obj;   // downcasting
</code></pre>
<hr>
<h2>60. Wrapper Class</h2>
<pre><code class="language-java">Integer i = 10; // autoboxing
int x = i;      // unboxing
</code></pre></body></html>

