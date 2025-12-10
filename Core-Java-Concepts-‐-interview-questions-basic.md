# Java Interview Questions – Full Index (Based on Topics 1–60)

Below is the consolidated list of frequently asked Java interview questions with answers, organized according to your wiki structure.

## 1. Introduction to Java
### Q1. What is Java?

Java is a high-level, platform-independent, object-oriented programming language.

### Q2. Why is Java platform independent?

Because Java code is compiled into bytecode, which runs on the JVM—making it independent of OS.

## 2–5. JDK, JRE, JVM & Setup
### Q1. What is the difference between JDK, JRE, and JVM?

JDK → Tools + JRE (for development)

JRE → JVM + libraries (to run programs)

JVM → Executes bytecode

### Q2. Does JVM depend on OS?

Yes, JVM is OS-dependent. Bytecode is platform-independent.

## 6. How Java Works
### Q1. Explain Java program execution flow.

Source Code → Compiler → Bytecode → JVM → Execution

## 7. Variables
### Q1. What are the types of variables in Java?

Local

Instance

Static

## 8. Data Types
### Q1. What are primitive and non-primitive data types?

Primitive → byte, short, int...

Non-primitive → String, arrays, classes

## 9. Literals
### Q1. What is a literal?

A constant value directly used in code (e.g., 10, 'A', true).

## 10. Type Conversion
### Q1. What is widening and narrowing?

Widening → smaller → larger (automatic)

Narrowing → larger → smaller (explicit cast)

## 11–13. Operators
### Q1. Difference between == and equals()?

== → compares references

equals() → compares values

## 14–17. Conditionals
### Q1. When to use switch instead of if-else?

When checking multiple fixed values like int, enum, String.

## 18–22. Loops
### Q1. Which loop should be used when?

Known iterations → for

Unknown → while

Run at least once → do-while

## 23. Classes and Objects
### Q1. What is a class?

Blueprint of an object.

### Q2. What is an object?

Instance of a class created in heap memory.

## 24. JDK JRE JVM (Conceptual)

(Already covered)

## 25. Methods
### Q1. What is a method?

Block of reusable code.

## 26. Method Overloading
### Q1. What is method overloading?

Same method name, different parameters (compile-time polymorphism).

## 27. Stack & Heap
### Q1. What is stored in the stack?

Method calls, local variables.

### Q2. What is stored in heap?

Objects and instance variables.

## 28–34. Arrays
### Q1. Why do we need arrays?

To store multiple values of the same type in continuous memory.

### Q2. What is a jagged array?

Array of arrays with different lengths.

## 35. What is String?
### Q1. What is String in Java?

A sequence of characters stored in a String pool (heap area).

### Q2. Why are Strings immutable?

Because they are stored in the String pool, and immutability allows caching & security.

## 36. Mutable vs Immutable String
### Q1. Which are mutable classes?

StringBuilder

StringBuffer

## 37. StringBuffer vs StringBuilder
### Q1. Difference?

StringBuffer → synchronized → thread-safe

StringBuilder → faster → not thread-safe

## 38–39. Static Variable & Method
### Q1. When is a static variable created?

At class load time (stored in method area).

### Q2. Can static methods access instance variables?

No.

## 40. Encapsulation
### Q1. What is encapsulation?

Wrapping data and methods using private fields + getters/setters.

## 41. Getters and Setters
### Q1. Why use them instead of public fields?

To control access and validation.

## 42. This Keyword
### Q1. Use of this keyword?

Refers to current object; resolves variable shadowing.

## 43–44. Constructors
### Q1. What is a constructor?

Special method called when an object is created.

### Q2. When is memory allocated?

When new keyword is used—object created in heap.

## 45. Naming Convention
### Q1. What is Java naming convention?

Class → PascalCase

Variable/method → camelCase

Constants → UPPER_SNAKE_CASE

## 46. Anonymous Object
### Q1. What is an anonymous object?

Object without reference
Example:

new Demo().show();

## 47–48. Inheritance
### Q1. What is inheritance?

Acquiring properties of parent class.

## 49. Single & Multilevel Inheritance
### Q1. Difference?

Single: A → B

Multilevel: A → B → C

## 50. Multiple Inheritance
### Q1. Why is multiple inheritance not supported?

Due to ambiguity (diamond problem).
Supported using interfaces.

## 51. This & Super
### Q1. Difference between this() and super()?

this() → calls same class constructor

super() → calls parent constructor

## 52. Method Overriding
### Q1. What is overriding?

Redefining parent method in child (runtime polymorphism).

## 53. Packages
### Q1. Why use packages?

For grouping classes and avoiding naming conflicts.

## 54. Access Modifiers
### Q1. Which modifier gives least access?

private

### Q2. Which modifier allows access everywhere?

public

## 55. Polymorphism
### Q1. Types of polymorphism?

Compile-time (overloading)

Runtime (overriding)

## 56. Dynamic Method Dispatch
### Q1. What is DMD?

Runtime decision of which overridden method to call.

## 57. Final Keyword
### Q1. Uses of final?

final variable → constant

final method → no overriding

final class → no inheritance

## 58. Object Class Methods
### Q1. Why override equals & hashCode?

To compare object values, especially in collections.

## 59. Upcasting & Downcasting
### Q1. What is upcasting?

Child → Parent (automatic)

### Q2. What is downcasting?

Parent → Child (explicit, risky)

## 60. Wrapper Class
### Q1. Why do we need wrapper classes?

Required for:

Collections

Autoboxing/unboxing

Type conversion