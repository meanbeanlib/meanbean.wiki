# Mean Bean User Guide

Copies of this document may be made for your own use and for distribution to others, provided that you do not charge any fee for such copies and further provided that each copy contains this Copyright Notice, whether distributed in print or electronically.

## Introduction 

### Welcome

Welcome to the Mean Bean User Guide. Mean Bean is an Open Source Java test library whose purpose is to make testing JavaBeans and “plain old java objects” (POJOs) as easy as possible.

### Features

At present Mean Bean provides these main features:
- It tests that the getter and setter method pairs of a class function correctly.
- It verifies that the equals and hashCode methods of a class comply with the Equals Contract and HashCode Contract respectively.
- It verifies that the properties you believe are considered in an equals method are actually considered, and vice versa. We call this "property significance verification"
- It can test that a custom toString() is defined.
 
## Using a Test Framework

### Framework Agnostic

Mean Bean is not tied into any specific testing or unit testing framework. When Mean Bean detects a test failure, it ultimately just throws a standard java.lang.AssertionError with an appropriate message.

### Using Mean Bean With JUnit
To use Mean Bean in a JUnit test, simply call it. For example, this JUnit example test uses a BeanVerifications to test:
* the public getter and setter methods of the class
* equals, hashCode and toString methods

```
@Test
public void testBeean() {     
    BeanVerifications.verifyBean(MyJavaBeanDomainObject.class); 
}
```

## Testing Setter/Getter Methods
### Introduction

You can easily test the getter and setter methods of a class using Mean Bean's BeanTester. Pass the class in question to the `verifyBean()` method and Mean Bean will throw an AssertionError if any getter or setter methods behave unexpectedly. Currently Mean Bean only tests properties that have both a public getter and setter method. We will extend test coverage to include reduced levels of visibility in the future.

### Algorithm
The BeanVerifications.verifyBean method implements the following algorithm:
```
for i in 1 .. n:
    for each property in public getter/setter method pairs:
        generate suitable test data for property
        invoke setter with test data
        invoke getter
        test that getter returned same value as passed to setter
```

Where n is the number of test iterations to perform per class. The default is 100, but this can be altered. Test configuration is covered later in this guide.If the getter does not return the same value as the test data passed to the setter, the test has failed and an AssertionError is thrown with an appropriate message.
