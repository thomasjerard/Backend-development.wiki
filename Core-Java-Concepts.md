---

## **Table of Contents**

---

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

## **1. Introduction to Java**

___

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
* Reference

Type of Variable | Declared In | Memory | Lifetime | Who Owns It?
-- | -- | -- | -- | --
Instance | Inside class, outside methods | Heap | As long as object exists | Each object has its own copy
Static | Inside class with static | Method Area | Entire program | Shared by all objects
Local | Inside method/block | Stack | Only during method execution | No one; temporary
Parameter | Method parameters | Stack | During method call | Provided by caller

---

## **8. Data Types**

## Data Types in Java

Java data types are divided into **Primitive** and **Non-Primitive** types.

---

### 1. Primitive Data Types

These store **single values** and are predefined by Java.

| Type    | Size       | Range                                      | Default Value |
|---------|-----------|--------------------------------------------|---------------|
| byte    | 1 byte    | -128 to 127                                | 0             |
| short   | 2 bytes   | -32,768 to 32,767                          | 0             |
| int     | 4 bytes   | -2^31 to 2^31-1                            | 0             |
| long    | 8 bytes   | -2^63 to 2^63-1                            | 0L            |
| float   | 4 bytes   | ±3.40282347E+38                             | 0.0f          |
| double  | 8 bytes   | ±1.79769313486231570E+308                  | 0.0d          |
| char    | 2 bytes   | '\u0000' to '\uffff' (0 to 65,535)        | '\u0000'      |
| boolean | 1 bit*    | true or false                               | false         |

> *Memory used by boolean depends on JVM implementation.*

---

### 2. Non-Primitive Data Types
These are **objects or references** and are created by the programmer.

| Type      | Description                                           |
|-----------|-------------------------------------------------------|
| String    | Sequence of characters, immutable object             |
| Arrays    | Collection of similar data types                     |
| Classes   | Custom user-defined types                             |
| Interfaces| Defines a contract for classes                        |
| Enum      | Defines a fixed set of constants                      |

**Notes:**
- Primitive types have fixed memory and default values.  
- Non-primitive types store references in memory (heap) and default is `null`.  
- Memory for non-primitives depends on the JVM and the object size.

---

### Example:

```java
// Primitive
int age = 25;
double salary = 45000.50;
boolean isActive = true;

// Non-Primitive
String name = "John";
int[] numbers = {1, 2, 3};
```

---

## **9. Literals**

Values assigned directly to variables (e.g., `10`, `'A'`, `true`).

Java allows numbers to be written in different ways for readability and precision.

---

### 1. Integer Literals
```
// Decimal (base 10)
int decimal = 100;
int negative = -25;

// Binary (base 2) - Java 7+
int binary = 0b1010;  // 10 in decimal

// Octal (base 8)
int octal = 012;  // 10 in decimal

// Hexadecimal (base 16)
int hex = 0x1A;   // 26 in decimal

// Special Representation using Underscores

int salary = 10_000;           // same as 10000
long population = 7_900_000_000L;
```

---

### 2. Floating-Point Literals
```
`// Decimal notation`
`double pi = 3.14159;`

// Scientific notation
double avogadro = 6.022e23;    // 6.022 × 10^23
double largeNum = 10e10;       // 10 × 10^10 = 100000000000.0

// Suffixes
float fValue = 3.14f;          // float literal
double dValue = 3.14;          // double literal (default)
```

---

### 3. Notes
```
// Underscores cannot appear at the start or end of a number, or next to a decimal point
// int invalid = _1000;      // ❌
// double invalid2 = 10_.5;  // ❌

// Scientific notation is case-insensitive
double d1 = 1.23e3; // 1230.0
double d2 = 1.23E3; // 1230.0
```

---

### 4. Example Combining Both
```
int worldPopulation = 7_900_000_000;
double distanceToSun = 1.496e8;  // in km
double hugeNumber = 10e10;
```

---

## **10. Type Conversion**

### 1. Implicit Conversion (Widening)
Also called Automatic Type Conversion.
Happens when a smaller data type is assigned to a larger data type.

✔ No data loss
✔ Done automatically by Java

Order: byte → short → int → long → float → double

Example:

```
// Implicit (Widening) Conversion
int num = 10;
double result = num;  // int automatically converted to double

System.out.println(result);  // Output: 10.0
```

---

### 2. Explicit Conversion (Narrowing)
Also called Manual Type Conversion.
Happens when a larger data type is assigned to a smaller data type.

❗ Possible data loss
❗ Must be done manually using cast operator ()

Order: double → float → long → int → short → byte

Example:

```
// Explicit (Narrowing) Conversion
double value = 10.99;
int result = (int) value;   // manual conversion required

System.out.println(result);  // Output: 10
```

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

# 23. Classes and Object Theory

In Java, **everything revolves around objects**, which are instances of classes.

## 1. Class
- A **class is a blueprint or template** for creating objects.
- It defines **properties (fields/variables)** and **behaviors (methods)**.
- Classes themselves **do not occupy memory** until objects are created.

**Example:**
```java
class Car {
    String color;        // property
    int speed;           // property

    void drive() {       // behavior
        System.out.println("Car is driving at " + speed + " km/h");
    }
}
```

## 2. Object

An object is an instance of a class.

Objects are created using the new keyword.

Each object has its own copy of instance variables.

Example:

```
Car myCar = new Car();  // creating an object
myCar.color = "Red";
myCar.speed = 120;
myCar.drive();      
```
---

## **24. JDK, JRE, JVM**

* **JDK**: Development kit
* **JRE**: Runtime environment
* **JVM**: Executes bytecode

Java programs rely on three main components to develop, run, and execute code.

### 1. JVM (Java Virtual Machine)

* JVM is the engine that executes Java bytecode.
* Provides platform independence: "Write once, run anywhere."
* Converts .class bytecode into machine code.
* Handles memory management, garbage collection, and runtime execution.

Example:

```
javac Hello.java   # compiles to Hello.class
java Hello         # JVM executes Hello.class
```

### 2. JRE (Java Runtime Environment)

* JRE is the environment needed to run Java programs.
* Contains JVM + core libraries + supporting files.
* You cannot compile code with just JRE; only run it.

### 3. JDK (Java Development Kit)

* JDK is the full development kit.
* Includes JRE + compilers + debugging tools + other utilities.
* Used for writing, compiling, and running Java programs.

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
(by def value is null)

# String Pool (Intern Pool)

The **String Pool** is a special memory area inside the **Heap**, specifically in the **Method Area / Metaspace region**.

When you create a String using **string literal**, Java stores it in the **String Pool**.

### Example:
```java
String s1 = "Hello";
String s2 = "Hello";  // does NOT create a new object
```

---

## **36. Mutable vs Immutable Strings**

* String → immutable
* StringBuffer/StringBuilder → mutable

---

## **37. StringBuffer vs StringBuilder**

* **Buffer** → synchronized, slow
* **Builder** → not synchronized, fast

---

# 38. Static Variable

A **static variable** (also called a *class variable*) is shared across **all objects** of the class.

## Key Points
- Stored in the **Method Area / Metaspace** of JVM (not in heap).
- Only **one copy** exists for the entire class.
- Loaded and initialized **when the class is loaded** by the ClassLoader.
- Accessed using the **class name** (recommended).

### Memory Behavior
- When JVM loads a class, it allocates memory for all **static variables**.
- Remains in memory until the program ends or class is unloaded.
- Shared by all instances → changing it in one object changes it for all.

### Example

```
class Counter {
    static int count = 0; // static variable

    Counter() {
        count++; // shared across all objects
    }
}

public class Demo {
    public static void main(String[] args) {
        new Counter();
        new Counter();
        new Counter();

        System.out.println(Counter.count); // Output: 3
    }
}
```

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

# 43. Constructor

A **constructor** is a special method used to **initialize objects**.  
It is called **automatically** when an object is created using the `new` keyword.

---

## Key Points
- Constructor name must be **same as the class name**.
- It **does not have a return type** (not even void).
- Used to **assign initial values** to object variables.
- Automatically invoked during **object creation**.

---

# Memory Allocation During Object Creation

When you create an object:

```java
Student s = new Student();
```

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

```java
class A {
    void methodA() {
        System.out.println("Class A");
    }
}

class B extends A {    // B inherits A
    void methodB() {
        System.out.println("Class B");
    }
}

class C extends B {    // C inherits B (and indirectly A)
    void methodC() {
        System.out.println("Class C");
    }
}

public class Demo {
    public static void main(String[] args) {
        C obj = new C();
        obj.methodA(); // from A
        obj.methodB(); // from B
        obj.methodC(); // from C
    }
}

```

---

## **50. Multiple Inheritance**

Not supported through classes (ambiguity). Supported via interfaces.
Ex: If A and B are the parent class of C, C will face ambiguity in choosing a method Y() which is defined in both A and B class.

---

## **51. This and Super Method**

* `this()` → call current class constructor
* `super()` → call parent constructor

---

---

# 52. Method Overriding

**Method Overriding** occurs when a **child class redefines a method** already present in the parent class with the **same name, parameters, and return type**.

It is used to achieve **runtime polymorphism**.

---

## ✅ Rules for Method Overriding
1. Method name must be **same**.
2. Parameter list must be **same** (signature matches).
3. Return type must be **same** (or covariant).
4. Child method **cannot reduce visibility**.
5. Only **inherited methods** can be overridden.
6. `static`, `final`, and `private` methods **cannot** be overridden.

---

## ✅ Example: Method Overriding

```java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {                     // overriding parent method
        System.out.println("Dog barks");
    }
}

public class Demo {
    public static void main(String[] args) {
        Animal a = new Dog();          // Upcasting
        a.sound();                     // Output: Dog barks
    }
}
```

---

## **53. Packages**

Packages are used to group related classes to maintain project structure, avoid naming conflicts, and organize code.

### Why Use Packages?

* Logical grouping of classes
* Avoids class-name conflicts
* Supports modular development
* Provides access control
* Helps maintain large projects

### Folder Structure Example

```
src/
└── com/
    └── myapp/
        ├── model/
        │     └── Student.java
        └── service/
              └── StudentService.java
```
Each folder directly maps to the package name.
Example Code
Student.java
package com.myapp.model;

public class Student {
    public void display() {
        System.out.println("Inside Student Class");
    }
}

StudentService.java
```java
package com.myapp.service;

import com.myapp.model.Student;   // import from another package

public class StudentService {
    public static void main(String[] args) {
        Student s = new Student();
        s.display();
    }
}
```

```java
import com.myapp.model.*;
```

### Meaning of `com.myapp.*`

* This imports all classes inside the model package
* But does NOT import sub-packages

---

## **54. Access Modifiers**

* public
* private
* protected
* default

Modifier | Same Class | Same Package | Subclass (other pkg) | Other Packages
-- | -- | -- | -- | --
public | ✔ | ✔ | ✔ | ✔
protected | ✔ | ✔ | ✔ | ❌
default (no keyword) | ✔ | ✔ | ❌ | ❌
private | ✔ | ❌ | ❌ | ❌

Example:

```java
public class A {
    public int p = 1;
    protected int q = 2;
    int r = 3;           // default
    private int s = 4;

    public void show() {
        System.out.println(p + " " + q + " " + r + " " + s);
    }
}
```

---

## **55. Polymorphism**

Same action in different forms (overloading + overriding).

Polymorphism = One action, many forms

Two types:

1. Compile-Time Polymorphism (Method Overloading)
2. Runtime Polymorphism (Method Overriding)

Feature | Overloading | Overriding
-- | -- | --
Type | Compile-time | Runtime
Method Signature | Different | Same
Class Relation | Same class | Parent–child
Binding | Early binding | Late binding
Purpose | Flexibility | Runtime behavior

---

## **56. Dynamic Method Dispatch**

Method call is resolved at runtime, depending on the object, not the reference type.

Example
```java
class A {
    void show() {
        System.out.println("A show");
    }
}

class B extends A {
    @Override
    void show() {
        System.out.println("B show");
    }
}

public class Demo {
    public static void main(String[] args) {
        A obj = new B();  // upcasting
        obj.show();       // Output: B show
    }
}
```

---

## **57. Final Keyword**

1. Final Variable
```
class Test {
    final int VALUE = 100;   // cannot change
}
```
2. Final Method
```
class A {
    final void show() {
        System.out.println("A show");
    }
}

class B extends A {
    // void show() {}  // ERROR: cannot override final method
}
```
3. Final Class
```
final class A { }

class B extends A { }   // ERROR
```
---

## **58. Object Class Equals, toString, hashCode**

Every class in Java implicitly extends Object.

Commonly overridden methods:

* equals()
* hashCode()
* toString()

Example

```java
class Student {
    int id;
    String name;

    Student(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {
        Student s = (Student) obj;
        return this.id == s.id;
    }

    @Override
    public int hashCode() {
        return id * 31;
    }

    @Override
    public String toString() {
        return "Student[id=" + id + ", name=" + name + "]";
    }
}

public class Demo {
    public static void main(String[] args) {
        Student s1 = new Student(1, "John");
        System.out.println(s1); // toString()
    }
}
```

---

## **59. Upcasting and Downcasting**

* Upcasting: child → parent

Safe, automatic.

```java
class A { }
class B extends A { }

A obj = new B();   // Upcasting
```

* Downcasting: parent → child

Requires explicit cast.

```java
A obj = new B();     
B b = (B) obj;        // safe downcast

A x = new A();
// B y = (B) x;  // ERROR → ClassCastException
```

---

## **60. Wrapper Class**

Object representation of primitive types (e.g., Integer, Double).

Primitive | Wrapper
-- | --
int | Integer
double | Double
boolean | Boolean
char | Character

```
public class Demo {
    public static void main(String[] args) {
        int a = 10;
        Integer obj = Integer.valueOf(a);   // Boxing
        int b = obj.intValue();             // Unboxing

        Integer c = 20;  // Auto-boxing
        int d = c;       // Auto-unboxing
    }
}
```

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