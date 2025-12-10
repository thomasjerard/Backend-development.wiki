# **Core Java – Complete Wiki Page**

1. ## **Table of Contents**

1. [[Introduction to Java]]
2. [[JDK Setup]]
3. [[IntelliJ IDEA Setup]]
4. [[First Code in Java]]
5. [[First Code Setup]]
6. [[How Java Works]]
7. [[Variables]]
8. [[Data Types]]
9. [[Literals]]
10. [[Type Conversion]]
11. [[Arithmetic Operators]]
12. [[Relational Operators]]
13. [[Logical Operators]]
14. [[If Else]]
15. [[If Else If]]
16. [[Ternary]]
17. [[Switch Statement]]
18. [[Need for Loop]]
19. [[While Loop]]
20. [[Do While Loop]]
21. [[For Loop]]
22. [[Which Loop to Use]]
23. [[Classes and Object Theory]]
24. [[JDK JRE JVM]]
25. [[Methods]]
26. [[Method Overloading]]
27. [[Stack and Heap]]
28. [[Need of Array]]
29. [[Creation of Array]]
30. [[Multidimensional Array]]
31. [[Jagged and 3D Array]]
32. [[Drawbacks of Arrays]]
33. [[Array of Objects]]
34. [[Enhanced For Loop]]
35. [[What is String]]
36. [[Mutable vs Immutable String]]
37. [[StringBuffer vs StringBuilder]]
38. [[Static Variable]]
39. [[Static Method]]
40. [[Encapsulation]]
41. [[Getters and Setters]]
42. [[This Keyword]]
43. [[Constructor]]
44. [[Default vs Parameterized Constructor]]
45. [[Naming Convention]]
46. [[Anonymous Object]]
47. [[Need of Inheritance]]
48. [[What is Inheritance]]
49. [[Single & Multilevel Inheritance]]
50. [[Multiple Inheritance]]
51. [[This & Super Method]]
52. [[Method Overriding]]
53. [[Packages]]
54. [[Access Modifiers]]
55. [[Polymorphism]]
56. [[Dynamic Method Dispatch]]
57. [[Final Keyword]]
58. [[Object Class Methods]]
59. [[Upcasting & Downcasting]]
60. [[Wrapper Class]]
61. [[Interview Questions Index]]

---

# **Core Java – Complete Wiki Page**

---

## **1. Introduction to Java**

Java is a high-level, object-oriented programming language known for its portability, security, and robustness. It follows the principle **“Write Once, Run Anywhere”** using the Java Virtual Machine (JVM).

---

## **2. JDK Setup**

* Download JDK from Oracle or OpenJDK.
* Install and set the **JAVA_HOME** environment variable.
* Add JDK `bin` folder to the system PATH.

---

## **3. IntelliJ IDEA Setup**

* Download IntelliJ IDEA Community Edition.
* Configure JDK inside **File → Project Structure → SDK**.
* Create a new Java project.

---

## **4. First Code in Java**

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

---

## **5. First Code Setup**

* Create a class file.
* Add `main` method.
* Run via IntelliJ run button.

---

## **6. How Java Works**

1. Java code → `.java` file
2. Compilation → `.class` bytecode using **javac**
3. JVM interprets bytecode → machine code

---

## **7. Variables**

Variables are containers used to store data. Types:

* Instance
* Static
* Local

---

## **8. Data Types**

* **Primitive:** byte, short, int, long, float, double, char, boolean
* **Non-primitive:** String, arrays, classes

---

## **9. Literals**

Values assigned directly to variables (e.g., `10`, `'A'`, `true`).

---

## **10. Type Conversion**

* **Implicit (Widening)**
* **Explicit (Narrowing)**

---

## **11. Arithmetic Operators**

`+`, `-`, `*`, `/`, `%`

---

## **12. Relational Operators**

`>`, `<`, `>=`, `<=`, `==`, `!=`

---

## **13. Logical Operators**

`&&`, `||`, `!`

---

## **14. If Else**

Used to make decisions.

---

## **15. If Else If**

Used for multiple conditions.

---

## **16. Ternary Operator**

`condition ? value1 : value2`

---

## **17. Switch Statement**

Used for multiple constant comparisons.

---

## **18. Need for Loops**

Loops repeat code to avoid redundancy.

---

## **19. While Loop**

Checks condition → runs block.

---

## **20. Do While Loop**

Runs block first → then checks condition.

---

## **21. For Loop**

Used when number of iterations is known.

---

## **22. Which Loop to Use**

* Known count → **for**
* Unknown count → **while**
* Execute at least once → **do-while**

---

## **23. Classes and Object Theory**

Class → blueprint; Object → instance of class.

---

## **24. JDK, JRE, JVM**

* **JDK**: Development kit
* **JRE**: Runtime environment
* **JVM**: Executes bytecode

---

## **25. Methods**

Block of reusable code.

---

## **26. Method Overloading**

Same method name, different parameters.

---

## **27. Stack and Heap**

* **Stack**: method calls, local variables
* **Heap**: objects, instance variables

---

## **28. Need of Array**

Store multiple values of same type.

---

## **29. Creation of Array**

```java
int[] arr = new int[5];
```

---

## **30. Multidimensional Array**

Arrays within arrays.

---

## **31. Jagged and 3D Array**

Jagged → variable column size.
3D → `int[][][] arr = new int[2][3][4];`

---

## **32. Drawbacks of Arrays**

* Fixed size
* Same data type only

---

## **33. Array of Objects**

```java
Student[] s = new Student[5];
```

---

## **34. Enhanced for Loop**

Simplified iteration:

```java
for(int x : arr){}
```

---

## **35. What is String**

A sequence of characters stored as char array (immutable).

---

## **36. Mutable vs Immutable Strings**

* String → immutable
* StringBuffer/StringBuilder → mutable

---

## **37. StringBuffer vs StringBuilder**

* **Buffer** → synchronized, slow
* **Builder** → not synchronized, fast

---

## **38. Static Variable**

Shared across all objects.

---

## **39. Static Method**

Belongs to class, no object needed.

---

## **40. Encapsulation**

Wrapping data + methods together, using private fields.

---

## **41. Getters and Setters**

Used to access private variables.

---

## **42. This Keyword**

Refers to current object.

---

## **43. Constructor**

Special method to initialize objects.

---

## **44. Default vs Parameterized Constructor**

* Default → no parameters
* Parameterized → accepts parameters

---

## **45. Naming Convention**

* Class → PascalCase
* variable/method → camelCase
* constants → UPPER_CASE

---

## **46. Anonymous Object**

Object without reference:

```java
new Student().study();
```

---

## **47. Need for Inheritance**

Reuse code and build hierarchy.

---

## **48. What is Inheritance**

One class acquires properties of another:
`class A extends B`

---

## **49. Single and Multilevel Inheritance**

* Single: A → B
* Multilevel: A → B → C

---

## **50. Multiple Inheritance**

Not supported through classes (ambiguity). Supported via interfaces.

---

## **51. This and Super Method**

* `this()` → call current class constructor
* `super()` → call parent constructor

---

## **52. Method Overriding**

Child class redefines parent method.

---

## **53. Packages**

Group related classes.

---

## **54. Access Modifiers**

* public
* private
* protected
* default

---

## **55. Polymorphism**

Same action in different forms (overloading + overriding).

---

## **56. Dynamic Method Dispatch**

Method call resolved at runtime using object type.

---

## **57. Final Keyword**

* final variable → constant
* final method → cannot override
* final class → cannot extend

---

## **58. Object Class Equals, toString, hashCode**

Base class for all Java classes.

---

## **59. Upcasting and Downcasting**

* Upcasting: child → parent
* Downcasting: parent → child

---

## **60. Wrapper Class**

Object representation of primitive types (e.g., Integer, Double).

---

# **Diagrams Section**

## **JVM Architecture Diagram (Text-Based)**

```
                +---------------------------+
                |      Java Application     |
                +-------------+-------------+
                              |
                    +---------v---------+
                    |    JVM            |
                    +---------+---------+
                              |
        +---------+-----------+------------+----------+
        |         |           |            |          |
   Class Loader  Memory    Execution     JNI      Native
     System      Area       Engine     Interface   Libraries
```

## **Java Memory Model Diagram**

```
+---------------------+     +--------------------+
|       Stack         |     |       Heap         |
| - Local variables   |     | - Objects          |
| - Method calls      |     | - Instance vars    |
+---------------------+     +--------------------+

+---------------------+
|    Method Area      |
| - Class metadata    |
| - Static variables  |
+---------------------+
```

## **Loop Flow Diagrams**

### **While Loop**

```
[Check Condition] ---> true ---> [Execute Body]
        ^                                |
        |---------------------------------
        |
       false
        |
     [Exit]
```

### **For Loop**

```
[Initialization] -> [Condition] -> true -> [Body] -> [Increment]
                                     ^                      |
                                     |----------------------|
                                     |
                                   false
                                     |
                                   Exit
```

### **Do While Loop**

```
[Execute Body] -> [Check Condition] -> true -> repeat
                              |
                             false
                              |
                             Exit
```

## **Inheritance Diagram**

```
        Parent Class
             |
       --------------
       |            |
   Child A       Child B
             |
          GrandChild
```

---

# **Interview Questions Section**

### **1. Introduction to Java**

* What is platform independence?
* Why is Java called secure?

### **2. JDK vs JRE vs JVM**

* Difference between JDK, JRE, and JVM.
* What is bytecode?

### **3. Variables**

* Difference between instance, static, and local variables.

### **4. Data Types**

* Size and range of primitive types.

### **5. Loops**

* When to use which loop?

### **6. OOP Concepts**

* What is encapsulation?
* What is inheritance?
* What is method overriding?

### **7. Polymorphism**

* Difference between overloading and overriding.

### **8. Memory**

* Stack vs Heap.

### **9. String**

* Why is String immutable?
* Difference between StringBuilder and StringBuffer.

### **10. Wrapper Classes**

* What is autoboxing? Unboxing?