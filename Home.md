###Welcome to the mockito wiki!


2. JUnit Framework
   2.1 Overview
   2.2 Define a test in JUnit     
   2.3 Test Steps
   2.4 API

 

JUnit (junit.org) in version 4.x is a test framework and open source software for the Java programming language. it uses annotations to identify methods to specify a test.

JUnit was designed by Kent Beck and Erich Gamma for writing and running test cases for Java programs and it includes core test framework class hierarchy. JUnit defines a common language for writing tests. For web applications JUnit offers the advantage to test the application without server.  

The main websites for JUnit are the http://www.junit.org/ and the Github project page.

The framework creates the relationship between two processes: development and testing and automates the process of running tests.

 It is one of a family of unit testing frameworks all known as xUnit and represents the Java version of the xUnit architecture for unit- and regression-testing frameworks.

JUnit is known as a standard for unit testing in Java and is included in many testing products which extend or are based on JUnit. The framework is not included in JDK, but many IDEs have built-in support for JUnit.

2.1 Overview

JUnit is simple to use and increases confidence in the correctness of the code. It can improve the design of the tested class because it makes more clear about how the objects are actually used.

Classes or methods are tested in isolation, although they do not function in isolation. They  collaborate with other classes or methods which sometimes are not available during the unit tests. For example the request and response objects are created only by the servlet container and the servlet container isn’t running during the unit tests.

Classical testing (print statements for test output) and debugging are eliminated and first class objects are created. Tests become reusable and extendable.

2.2 Define a test in JUnit     

A JUnit test is represented by a method contained in a class used only with the scope of testing.

Tested written with JUnit 4.x version should be annotated with @org.junit.Test annotation.

The annotated method uses the method from JUnit framework to check the expected result of the code versus the actual result.

Example:

Class to be tested:
```java
package main.java.util;
 
public class MyClass {
 
     public int addition(int x, int y){
        return x+y;
    }
}
```
Test class:

```java
package test.java;
 
import static org.junit.Assert.assertEquals;
import main.java.util.MyClass;
 
import org.junit.Test;
 
public class MyClassTest {
    @Test
    public void testAddition() {
 
    // MyClass is tested
        MyClass tester = new MyClass();
    // Tests
       AssertEquals (7, tester. addition (2, 5));
 
    } 
}
```


In order to launch the test in Eclipse right – click on the test class MyClassTest.java and select Run As > JunitTest.

![](http://www.wideskills.com/sites/default/files/subjects/JUnit%20Tutorial/Images/02/Image_1.png)


