# Introduction

# Brief report
Core principles of object oriented programming and design
Object oriented programming (OOP) is an important concept in modern software development. It helps developers create software that is well organised, easier to maintain, and capable of growing over time. This research will explain the principles of object oriented programming and design, and how these principles are used in practical software development.

# What is object oriented programming?

Object oriented programming is a programming model based on the idea of “objects”. An object is a unit of code that has both data (called properties or attributes) and actions (called methods or functions) that can be performed on or by that data. OOP allows a software to be built in a way that imitates real world systems. For example, in a banking application a person has an object called “Account” that contains information like the account number and balance and also actions such as deposit and withdrawal. OOP became popular with programming languages like c++, java, and python. It is different from older programming approaches like procedural programming where programs are built around functions or procedures instead of around data.

# Core principles of object oriented programming

There are four main principles of OOP which are encapsulation, abstraction, inheritance and polymorphism. Each principle has an important role in how software is designed and structured.

## Encapsulation
Encapsulation means hiding the internal details of how an object works and only exposing what is needed for other parts of the program to use it. In simple words it is about keeping data safe from outside interference and misuse. For example, if you have a “Car” object, you can drive the car using a method like drive(), but you don’t need to know how the engine works inside. The car hides its complex parts and provides a simple interface for interaction. Encapsulation is achieved using “access modifiers” like private, public, and protected. These define which parts of an object can be accessed from outside and which are hidden. This helps in preventing bugs and makes sure that the object is used only in the intended way.

## Abstraction
Abstraction means focusing on what an object does instead of how it does it. It allows developers to work with complex systems by breaking them down into simpler parts. In programming abstraction is implemented using abstract classes or interfaces. These define a set of methods that must be implemented by the object without specifying exactly how the methods should work. A good example is a payment system, an abstract class called PaymentMethod could define a method called pay(amount). Then different payment types like CreditCard or PayPal can implement that method in their own way. The rest of the program doesn’t need to know the details of each payment method it just calls pay(). Overall abstraction makes code more flexible and easier to extend in the future.

## Inheritance
Inheritance allows one class (called a child or subclass) to use the properties and methods of another class (called a parent or superclass). This encourages code to be reused and to avoid duplication. For example, you have a general class called Animal with properties like name and methods like makeSound(), you could then create subclasses like Dog or Cat that inherit from Animal but add their own specific behaviours. This is useful because it lets developers build on existing code without having to rewrite everything. It also makes it easier to manage large codebases since changes to a parent class can automatically affect all child classes.

## Polymorphism
Polymorphism allows the same method or function to behave differently depending on the object that is using it. 
There are two main types of polymorphism:

A. Compile time (or static) polymorphism: it is usually achieved through method overloading (having multiple methods with the same name but different parameters).

B. Run time (or dynamic) polymorphism: usually achieved through method overriding (a subclass provides its own version of a method from its parent class).

For example, a method called makeSound() might produce different sounds for a Dog object “bark” and a Cat object “meow”, even though the method name is the same. Overall polymorphism improves flexibility and allows for more generic code. It is especially useful when working with collections of different objects that share the same base class or interface.

# Practical applications in software development

Understanding the core principles of OOP is important but it’s also important to see how they are used in real software development. Here are some common ways these principles are applied:

## Building scalable applications
OOP helps developers build applications that can grow without becoming too complex. For example, an Ecommerce website might have objects like User, Product, Order, and ShoppingCart. Each of these objects is responsible for its own data and behaviour, this approach makes the code easier to manage.

## Supporting code reuse
By using inheritance developers can reuse code that has already been written and tested, this reduces development time and improves reliability. For example, in a drawing application, you have a base class called Shape and then create subclasses like Circle, Rectangle, and Triangle all reusing shared methods such as calculateArea().

## Enhancing security and stability
Encapsulation protects sensitive data and prevents unexpected behaviour. By controlling access to internal parts of an object you can make sure that they are not changed inappropriately. This is important in applications like banking or healthcare systems where data integrity is very important. 

## Making code easier to test and maintain
Objects that follow the principles of OOP are usually easier to test individually. For example, you can test a LoginManager object separately from the rest of the system. Also if a bug is found, it’s often easier to locate and fix it in a well structured OOP system.

## Enabling team collaboration
In large software projects, multiple developers often work together. OOP makes collaboration easier by dividing the system into objects and classes so each team member can work on a specific part without interfering with others.

# Conclusion

Overall object oriented programming is a powerful approach that allows developers to build software that is organised, secure and easy to manage. The four core principles: encapsulation, abstraction, inheritance, and polymorphism work together to provide a framework for designing systems that mirror the real world.

# Reflection