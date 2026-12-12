---
sidebar_position: 1
title: 'Object Oriented Programming'
hide_title: true
description: Prepare object-oriented programming interview questions on OOP fundamentals, encapsulation, inheritance, polymorphism, SOLID, design patterns, Java, and C++.
keywords: [OOP interview questions, object oriented programming interview, SOLID principles, design patterns interview]
---

# Object-Oriented Programming Interview Questions


## 1. OOP Fundamentals

### 1. What is Object-Oriented Programming, and what problems does it solve?

#### How is OOP different from procedural programming?

#### What are the advantages and disadvantages of OOP?

#### When is OOP a good choice, and when might another paradigm be better?

---

### 2. What are the four main pillars of OOP?

#### What are Encapsulation, Abstraction, Inheritance, and Polymorphism?

#### How do these four concepts work together in real applications?

---

### 3. What is a class?

#### Why is a class often called a blueprint?

#### What can a class contain?

---

### 4. What is an object?

#### What is the difference between a class and an object?

#### What is an instance of a class?

#### Can multiple objects be created from the same class?

---

### 5. What is the difference between object state and object behavior?

#### How are fields/properties used to represent state?

#### How are methods used to represent behavior?

---

### 6. What is the difference between an instance variable and a class/static variable?

#### Which data belongs to each object?

#### Which data is shared among all objects?

---

### 7. What is the difference between an instance method and a class/static method?

#### Why can a static method usually not directly access instance data?

#### When should a method be static?

---

### 8. What is the difference between an object and a reference to an object?

#### Can multiple references point to the same object?

#### What happens when one reference modifies a shared mutable object?

---

### 9. How do static typing, dynamic typing, and duck typing affect OOP?

#### What is duck typing?

#### What is structural typing?

#### How does typing discipline change OOP design?

---

### 10. What is the difference between class-based and prototype-based OOP?

#### How does prototypal inheritance work in JavaScript?

#### Is the JavaScript `class` keyword real class-based OOP?

#### What are the trade-offs?

---

## 2. Encapsulation and Abstraction

### 11. What is encapsulation?

#### Why is encapsulation important?

#### How does encapsulation reduce coupling?

#### Is encapsulation only about making variables private?

---

### 12. What is data hiding?

#### What is the difference between data hiding and encapsulation?

#### Can encapsulation exist without strict private fields?

---

### 13. What are access modifiers?

#### What is the difference between public, private, protected, and internal/package-private access?

#### Why do access rules differ across programming languages?

---

### 14. What are getters and setters?

#### Why are they used instead of direct field access?

#### Should every private field always have a getter and setter?

#### How can excessive getters/setters weaken encapsulation?

---

### 15. What is an immutable object?

#### How is immutability achieved?

#### What are the benefits of immutable objects?

#### Why are immutable objects useful in multithreaded systems?

---

### 16. What is abstraction?

#### What does "hide implementation details and expose essential behavior" mean?

#### How does abstraction reduce complexity?

---

### 17. What is the difference between abstraction and encapsulation?

#### Can abstraction and encapsulation work together?

#### Can you give an example where both concepts are used?

---

### 18. What is an abstract class?

#### Can an abstract class have a constructor?

#### Can it contain fields and concrete methods?

#### Can an abstract class exist without abstract methods?

#### Why can an abstract class usually not be instantiated?

---

### 19. What is an interface?

#### What problem does an interface solve?

#### How does an interface help achieve abstraction and loose coupling?

#### Can unrelated classes implement the same interface?

---

### 20. What is the difference between an interface and an abstract class?

#### When should you choose an interface?

#### When should you choose an abstract class?

#### Which is better for representing capabilities?

#### Which is better for sharing common state or implementation?

---

## 3. Inheritance and Object Relationships

### 21. What is inheritance?

#### What problem does inheritance solve?

#### What is a base/superclass?

#### What is a derived/subclass?

---

### 22. What are the different types of inheritance?

#### What are single, multilevel, hierarchical, multiple, and hybrid inheritance?

#### Which inheritance types are supported differently across languages?

---

### 23. What is the diamond problem?

#### Why can multiple inheritance create ambiguity?

#### How do different languages handle or avoid this problem?

---

### 24. What is an "is-a" relationship?

#### When does inheritance correctly represent an "is-a" relationship?

#### Why is every conceptual "is-a" relationship not necessarily good inheritance?

---

### 25. What is a "has-a" relationship?

#### How does a "has-a" relationship differ from "is-a"?

#### Why is composition usually associated with "has-a"?

---

### 26. What is association?

#### What does association mean between two objects?

#### Can association be one-way or two-way?

---

### 27. What is aggregation?

#### Why is aggregation considered a weak "has-a" relationship?

#### Can the child object exist independently of the parent object?

---

### 28. What is composition?

#### Why is composition considered a strong "has-a" relationship?

#### How does lifecycle ownership differ from aggregation?

---

### 29. What is the difference between association, aggregation, and composition?

#### How do ownership and lifecycle differ among them?

---

### 30. What does "favor composition over inheritance" mean?

#### Why is composition often more flexible than inheritance?

#### Does this mean inheritance should never be used?

---

### 31. When should you choose inheritance instead of composition?

#### What signs indicate inheritance is appropriate?

#### What problems can deep inheritance hierarchies create?

---

### 32. What does it mean to make a class or method final/sealed/non-inheritable?

#### Why would you prevent inheritance or overriding?

---

### 33. How do you read and draw a UML class diagram?

#### How is a single class represented?

#### What do the different relationship arrows mean?

#### What is multiplicity?

#### How should you draw a class diagram in an interview?

---

### 34. What is delegation, and how do mixins and traits compare with inheritance?

#### What is delegation?

#### What is a mixin?

#### What is a trait, and how does Java approximate it?

#### How do these approaches compare?

---

## 4. Polymorphism

### 35. What is polymorphism?

#### Why is polymorphism useful?

#### How does polymorphism improve extensibility?

---

### 36. What are the main types of polymorphism?

#### What are subtype polymorphism, parametric polymorphism, ad-hoc polymorphism, and coercion polymorphism?

---

### 37. What is compile-time polymorphism?

#### How does method/function overloading relate to compile-time polymorphism?

#### How do generics/templates relate to parametric polymorphism?

---

### 38. What is runtime polymorphism?

#### How does method overriding enable runtime polymorphism?

#### Why is dynamic dispatch required?

---

### 39. What is method overloading?

#### What rules govern method overloading?

#### Can methods be overloaded based only on return type?

#### How does the compiler choose the correct overloaded method?

---

### 40. What is method overriding?

#### What rules normally apply to overriding?

#### How does overriding enable runtime polymorphism?

#### Can return types differ when overriding?

---

### 41. What is the difference between method overloading and method overriding?

#### Which occurs at compile time?

#### Which occurs at runtime?

#### Does inheritance have to exist for both?

---

### 42. What is method hiding?

#### How is method hiding different from overriding?

#### Why are static/class methods often hidden instead of overridden?

---

### 43. What is a covariant return type?

#### How does it relate to overriding?

---

### 44. What is static binding or early binding?

#### Which method calls are commonly resolved statically?

---

### 45. What is dynamic binding or late binding?

#### How does runtime dispatch choose an overridden method?

---

### 46. What happens when a parent/base-type reference points to a child/derived object?

#### Which members are accessible at compile time?

#### Which overridden method executes at runtime?

---

### 47. What are covariance, contravariance, and invariance?

#### Where does each kind of variance appear?

#### Why is variance tied to reading and writing?

#### How does variance relate to LSP?

---

## 5. Object Lifecycle and Memory

### 48. What is a constructor?

#### How is a constructor different from a regular method?

#### What is its main purpose?

---

### 49. What is a default constructor?

#### When is it automatically created?

#### When might it not be provided?

---

### 50. What is a parameterized constructor?

#### What is constructor overloading?

---

### 51. What is constructor chaining?

#### How does one constructor call another?

#### In what order are parent and child constructors executed?

---

### 52. Are constructors inherited or overridden?

#### Why are constructors treated differently from normal methods?

---

### 53. What is object copying?

#### What is the difference between copying an object and copying a reference?

---

### 54. What is the difference between shallow copy and deep copy?

#### What problems can shallow copying create with mutable referenced objects?

---

### 55. What is object destruction or resource cleanup?

#### Why do some languages have destructors while others rely on garbage collection?

#### What resources still require explicit cleanup?

---

### 56. What is garbage collection?

#### How does garbage collection manage object lifecycle?

#### Does garbage collection eliminate memory leaks completely?

---

### 57. What is reference counting?

#### How is it different from tracing/mark-and-sweep garbage collection?

#### What problem can cyclic references create?

---

### 58. How can memory leaks occur in garbage-collected languages?

#### What does it mean for an unnecessary object to remain reachable?

---

## 6. Good OOP Design and SOLID

### 59. What is coupling?

#### What is the difference between tight coupling and loose coupling?

#### Why is loose coupling usually preferred?

---

### 60. What is cohesion?

#### What is the difference between high cohesion and low cohesion?

#### Why should a class have a focused responsibility?

---

### 61. Why do good OOP designs usually aim for high cohesion and low coupling?

---

### 62. What does SOLID stand for?

#### Why are SOLID principles important?

#### Are SOLID principles strict rules or guidelines?

---

### 63. What is the Single Responsibility Principle?

#### What does "one reason to change" mean?

#### How do you identify a class that violates SRP?

---

### 64. What is the Open/Closed Principle?

#### What does "open for extension but closed for modification" mean?

#### How does polymorphism help achieve OCP?

---

### 65. What is the Liskov Substitution Principle?

#### What does substitutability mean?

#### Why is the Square/Rectangle example commonly used to explain LSP?

---

### 66. What is the Interface Segregation Principle?

#### Why are small, focused interfaces usually better than one large interface?

---

### 67. What is the Dependency Inversion Principle?

#### What does it mean for high-level modules to depend on abstractions?

---

### 68. What is Dependency Injection?

#### How does DI reduce coupling?

#### What are constructor, setter/property, and method injection?

---

### 69. What is Inversion of Control?

#### How is IoC related to Dependency Injection?

#### Is Dependency Injection the only form of IoC?

---

### 70. What is the difference between Dependency Injection and Service Locator?

#### Why can Service Locator hide dependencies?

---

### 71. What is the Law of Demeter?

#### What does "talk only to your immediate friends" mean?

---

### 72. What is the "Tell, Don't Ask" principle?

#### How does it improve encapsulation?

---

### 73. What is the difference between an Entity and a Value Object?

#### Why are Value Objects often immutable?

#### Why are Entities usually identified by identity rather than field equality?

---

### 74. What is the difference between an anemic domain model and a rich domain model?

#### Why can putting behavior close to data improve encapsulation?

---

### 75. What are the DRY, KISS, and YAGNI principles?

#### What does DRY really mean?

#### What does KISS mean in OOP design?

#### What does YAGNI mean, and how does it relate to OCP?

---

### 76. What are the GRASP principles?

#### How does Information Expert work in practice?

#### How do Creator and Controller guide design?

---

### 77. What is Design by Contract?

#### What is a class invariant, and why is it central to OOP?

#### How does Design by Contract relate to LSP?

#### How is Design by Contract applied in Java?

---

### 78. How should you design exception hierarchies in object-oriented code?

#### How do you design a custom exception hierarchy?

#### What are the best practices?

---

### 79. How do you design thread-safe classes in OOP?

#### Why is a seemingly correct class not thread-safe?

#### What are the main strategies for thread safety?

#### What design mistakes break thread safety?

---

## 7. Important Design Patterns

### 80. What are design patterns?

#### What is the difference between creational, structural, and behavioral patterns?

#### Why should patterns not be used just for the sake of using them?

---

### 81. What is the Singleton pattern?

#### How does Singleton ensure one instance?

#### Why is Singleton sometimes considered an anti-pattern?

#### What problems can global shared state create?

---

### 82. What is the Factory Method pattern?

#### Why use a factory instead of directly creating objects?

#### How is Factory Method different from Abstract Factory?

---

### 83. What is the Builder pattern?

#### When is Builder better than a constructor with many parameters?

#### What is the telescoping constructor problem?

---

### 84. What is the Strategy pattern?

#### How does Strategy replace large conditional blocks?

#### How does Strategy demonstrate composition over inheritance?

---

### 85. What is the Observer pattern?

#### Where is Observer commonly used?

#### How does Observer relate to event-driven programming?

---

### 86. What is the Decorator pattern?

#### How does Decorator extend behavior without modifying the original class?

#### How is Decorator different from inheritance?

---

### 87. What is the Adapter pattern?

#### What problem does Adapter solve?

#### How is Adapter different from Facade?

---

### 88. What is the difference between Strategy and State patterns?

#### Why do they look structurally similar but solve different problems?

---

### 89. What is the Template Method pattern?

#### What are abstract steps and hook methods?

#### How is Template Method different from Strategy?

---

### 90. What is the Prototype pattern?

#### What should you watch out for when implementing Prototype?

#### How is Prototype related to JavaScript?

---

### 91. What is the Proxy pattern?

#### What are the common types of proxy?

#### How is Proxy different from Decorator and Adapter?

---

### 92. What is the Composite pattern?

#### Why does Composite simplify client code?

#### What design trade-off does Composite involve?

---

### 93. What is the Command pattern?

#### Where is the Command pattern used?

#### How does Command relate to lambdas?

---

### 94. What is the Iterator pattern?

#### Why is Iterator important in OOP?

#### What is a fail-fast iterator?

---

### 95. What is the Chain of Responsibility pattern?

#### Where is Chain of Responsibility used?

#### What are the benefits and risks?

---

### 96. What is the Visitor pattern, and what is double dispatch?

#### What problem does Visitor solve?

#### What is double dispatch?

#### What are the trade-offs of Visitor?

---

### 97. What is the Facade pattern?

#### What are the benefits of Facade?

#### What are the risks of Facade?

---

## 8. Java-Specific OOP Interview Questions

### 98. Why does Java not support multiple inheritance of classes?

#### How do interfaces provide an alternative?

#### How does Java avoid the traditional diamond problem with classes?

---

### 99. What is the difference between `==` and `equals()` in Java?

#### What is reference equality?

#### What is logical/value equality?

---

### 100. What is the `equals()` and `hashCode()` contract in Java?

#### Why should equal objects return the same hash code?

#### What problems occur when the contract is violated?

---

### 101. What are the important methods inherited from Java's `Object` class?

#### What are `equals()`, `hashCode()`, `toString()`, and `getClass()` used for?

---

### 102. Can static, private, or final methods be overridden in Java?

#### What happens when a subclass declares a static method with the same signature?

#### Why are private methods not normally overridden?

---

### 103. What kinds of methods can a Java interface contain?

#### What are abstract, default, static, and private interface methods?

#### Why were default methods introduced?

---

### 104. What is the difference between `final`, `finally`, and `finalize()` in Java?

#### Why is `finalize()` deprecated/obsolete for resource management?

---

### 105. How do you create an immutable class in Java?

#### Why are `String` and many value-like types immutable?

---

### 106. What are upcasting and downcasting in Java?

#### What is `instanceof` used for?

#### What happens when an invalid downcast is attempted?

---

### 107. Is Java pass-by-value or pass-by-reference?

#### What happens when an object reference is passed to a method?

#### Why does a swap method not work in Java?

---

### 108. How does the String pool work in Java?

#### What is the difference between a String literal and `new String()`?

#### What does `intern()` do?

#### Why does `==` sometimes work with Strings?

---

### 109. What is the difference between `String`, `StringBuilder`, and `StringBuffer`?

#### Why is string concatenation in a loop slow?

---

### 110. What is autoboxing, and how does Integer caching work?

#### Why is `Integer a = 127, b = 127; a == b` true but 128 false?

#### When can unboxing throw `NullPointerException`?

---

### 111. What is the order of initialization in Java?

#### What are static blocks and instance initializer blocks?

#### How does the order work when parent and child classes are involved?

---

### 112. What happens if an overridable method is called from a constructor?

#### Why is this dangerous?

#### How can you prevent it?

---

### 113. What are the `this` and `super` keywords in Java?

#### What are the rules for `this()` and `super()` calls?

#### Can `this` or `super` be used in a static context?

---

### 114. What are the uses of the `static` keyword in Java?

#### What are the rules and restrictions of static methods?

#### Can you overload or override `main()`?

#### What happens when a static method is called through a `null` reference?

---

### 115. What are the different types of nested classes in Java?

#### When should you use a static nested class instead of an inner class?

#### Why must captured local variables be effectively final?

#### What is the difference between an anonymous class and a lambda?

---

### 116. What is the difference between `Comparable` and `Comparator`?

#### What does the return value of `compareTo()`/`compare()` mean?

#### Why should you avoid subtraction in `compareTo()`?

#### Why should `compareTo()` be consistent with `equals()`?

---

### 117. How do generics work with inheritance in Java?

#### Why is `List<String>` not a subtype of `List<Object>`?

#### What are wildcards, and what does PECS mean?

#### What is a bounded type parameter?

#### What limitations does type erasure create?

---

### 118. How do exceptions interact with inheritance and overriding?

#### What is the difference between checked and unchecked exceptions?

#### What exception rules apply when overriding a method?

#### Why does the order of `catch` blocks matter?

#### What happens when `finally` contains a `return`?

---

### 119. How are enums object-oriented in Java?

#### What are the rules and restrictions of enums?

#### Why is enum often better than integer or String constants?

---

### 120. How do you implement a thread-safe Singleton in Java?

#### What are the common thread-safe implementations?

#### Why is `volatile` required in double-checked locking?

#### How can a Singleton be broken, and how do you prevent it?

---

### 121. What are records and sealed classes in modern Java?

#### What is a record, and what does the compiler generate?

#### What is a sealed class, and why is it useful?

#### How does pattern matching work with records and sealed types?

---

### 122. What are marker interfaces and functional interfaces?

#### What is a marker interface?

#### Why are marker interfaces still used when annotations exist?

#### What is a functional interface?

#### What are the common built-in functional interfaces?

---

### 123. Where are objects, references, and static variables stored in Java memory?

#### What errors relate to stack and heap?

#### Why does this matter for thread safety?

---

### 124. What does `final` mean for variables, references, and parameters?

#### What is the difference between `final` and immutable?

#### What is a blank final variable?

#### What is "effectively final"?

---

### 125. What are common tricky overloading and overriding output questions in Java?

#### Which overloaded method is chosen in tricky cases?

#### What happens when overloading and overriding are mixed?

#### What do private methods and fields do in tricky inheritance code?

#### Which combinations cause compile errors?

#### What is the `protected` access trap across packages?

---

### 126. What are the illegal modifier combinations in Java OOP?

#### Which method modifier combinations are illegal?

#### Which class-level modifiers are allowed?

#### What are the rules for constructors and interface members?

#### What surprising combinations are actually legal?

---

### 127. How does `clone()` work, and why is a copy constructor often preferred?

#### How does `Cloneable` change the behavior of `Object.clone()`?

#### What are the problems with `clone()`?

#### How does cloning work for arrays?

#### Why are copy constructors usually preferred?

---

## 9. C++-Specific OOP Interview Questions

### 128. What is a virtual function in C++?

#### Why is the `virtual` keyword used?

#### How does it enable runtime polymorphism?

---

### 129. What is a pure virtual function?

#### How does it make a class abstract?

#### Can an abstract C++ class contain concrete methods and fields?

---

### 130. What is a virtual destructor?

#### Why should a polymorphic base class usually have a virtual destructor?

#### What can go wrong when deleting a derived object through a base pointer without one?

---

### 131. How does C++ handle the diamond problem?

#### What is virtual inheritance?

#### How does it prevent duplicate base-class subobjects?

---

### 132. What is object slicing in C++?

#### When does object slicing occur?

#### Why are references or pointers commonly used for polymorphic objects?

---

### 133. What is the difference between static binding and dynamic binding in C++?

#### What happens when a function is not virtual?

#### What changes when it is virtual?

---

### 134. What is a copy constructor in C++?

#### When is it called?

#### How is it related to shallow and deep copying?

---

### 135. What is the copy assignment operator?

#### How is copy assignment different from copy construction?

---

### 136. What are the Rule of Three, Rule of Five, and Rule of Zero?

#### Why are these rules important for resource-owning classes?

---

### 137. What are move constructor and move assignment in C++?

#### Why were move semantics introduced?

#### How do move operations differ from copying?

---

### 138. What is the `this` pointer in C++?

#### When is it useful?

---

### 139. What are `override` and `final` in C++?

#### Why is `override` safer than relying only on matching method signatures?

---

### 140. What is operator overloading in C++?

#### How does it relate to ad-hoc polymorphism?

#### What are the risks of abusing operator overloading?

---

### 141. What is the difference between public, protected, and private inheritance in C++?

#### What is the default inheritance mode?

#### When does each inheritance type make sense?

---

### 142. What are friend functions and friend classes in C++?

#### What are the rules of friendship?

#### Does friend break encapsulation?

---

### 143. What are const member functions and const correctness in C++?

#### Why does const correctness matter?

#### Can a method be overloaded on const?

#### What is the `mutable` keyword?

---

### 144. What is a constructor member initializer list in C++?

#### When is an initializer list mandatory?

#### In what order are members initialized?

#### What does the `explicit` keyword do?

---

### 145. What is RAII, and how do smart pointers manage object ownership in C++?

#### What are `unique_ptr`, `shared_ptr`, and `weak_ptr`?

#### How can `shared_ptr` leak memory, and how does `weak_ptr` fix it?

---

### 146. What is the difference between `new`/`delete` and `malloc`/`free` in C++?

#### What happens if you mix them or mismatch `delete` and `delete[]`?

---

### 147. What are the different cast operators in C++, and how does `dynamic_cast` work?

#### How does `dynamic_cast` behave on failure?

#### What is RTTI?

---

### 148. What is name hiding in C++ inheritance?

#### How do you bring hidden base overloads back?

#### How does this differ from Java?

---

### 149. What happens when virtual functions are called from constructors or destructors in C++?

#### Why does C++ behave this way?

#### Why should default arguments not be used with virtual functions?

---

### 150. What is the difference between `struct` and `class` in C++, and how do static members work?

#### What is the difference between `struct` and `class`?

#### What is the size of an empty class?

#### How do static members work in C++?

---

### 151. How do you define an interface in C++, and what is a pure virtual destructor?

#### How do you create an interface in C++?

#### What is a pure virtual destructor, and why must it have a body?

---

### 152. How do templates provide compile-time polymorphism in C++, and what is CRTP?

#### How do templates compare with virtual functions?

#### What is CRTP?

---

### 153. Which special member functions does the compiler generate, and what do `= default` and `= delete` do?

#### What does `= default` do?

#### What does `= delete` do?

---

## 10. Tricky and Scenario-Based Interview Questions

### 154. Can inheritance be used purely for code reuse?

#### Why can implementation inheritance create unnecessary coupling?

#### When would composition be better?

---

### 155. If all fields of a class are private, is the class automatically well encapsulated?

#### What if the class exposes internal mutable objects through getters?

---

### 156. Can a subclass violate the contract of its parent even if the code compiles?

#### How does this relate to LSP?

---

### 157. Why is a `Bird` class with a mandatory `fly()` method problematic if `Penguin` inherits from it?

#### How would you redesign the hierarchy?

---

### 158. A class has many `if/else` checks based on object type. What OOP design problem might this indicate?

#### Could polymorphism or Strategy improve the design?

---

### 159. A class handles validation, database access, email sending, logging, and business logic. What is wrong with the design?

#### Which SOLID principle is being violated?

#### How would you refactor it?

---

### 160. An interface contains many methods, but most implementing classes use only a few. What is wrong?

#### Which SOLID principle applies?

---

### 161. Every time a new payment method is added, the existing payment class must be modified. Which principle is being violated?

#### How could interfaces, polymorphism, Strategy, or Factory help?

---

### 162. How would you design a Notification system supporting Email, SMS, and Push Notifications?

#### Which abstractions would you introduce?

#### How would you add a new channel without modifying existing business logic?

---

### 163. How would you design a Payment system supporting multiple payment methods?

#### Where would Strategy or Factory patterns be useful?

#### How would you keep the design open for future providers?

---

### 164. How would you design a Parking Lot system using OOP?

#### What main classes and relationships would you identify?

#### Where would you use inheritance?

#### Where would you use composition?

---

### 165. How do you decide whether something should be a class, an interface, or just a simple function/data structure?

#### Why should every noun in a requirement not automatically become a class?

---

### 166. How do you decide between an interface and an abstract class?

#### Is shared implementation required?

#### Is shared state required?

#### Are unrelated classes expected to support the same capability?

---

### 167. How do you decide between inheritance and composition?

#### Is true behavioral substitutability present?

#### Is behavior likely to change independently?

---

### 168. How does good OOP design improve testability?

#### Why are loosely coupled objects easier to test?

#### How do abstractions help with mocks, fakes, or alternate implementations?

---

### 169. What are common OOP code smells?

#### What are God Object, deep inheritance, duplicated behavior, feature envy, primitive obsession, and circular dependencies?

#### How can these smells indicate design problems?

---

### 170. What does "program to an interface, not an implementation" mean?

#### Why does this improve flexibility and testability?

---

### 171. What does "encapsulate what varies" mean?

#### How does this idea appear in Strategy, Factory, and other patterns?

---

### 172. Can a program use classes everywhere and still have poor OOP design?

#### What characteristics actually make a design object-oriented?

---

### 173. How would you evaluate whether an OOP design is good?

#### Are responsibilities clear?

#### Are object invariants protected?

#### Is coupling reasonable?

#### Is cohesion high?

#### Can the design be extended without modifying unrelated code?

#### Is the design easy to test and understand?

---
