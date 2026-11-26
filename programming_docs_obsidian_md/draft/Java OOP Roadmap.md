# Part 1 — Core Java OOP Fundamentals

**Goal:** Understand how Java classes and objects work, how they interact, and how to organize an application using OOP principles.

This part covers the essential foundations before we move into more advanced Java features.

|No.|Topic|What we'll learn|
|---|---|---|
|01|Creating Classes and Objects|Class structure, object creation using `new`, fields, methods, object references, and the relationship between classes and objects.|
|02|Instance Variables and Instance Methods|Object state, object behavior, accessing fields and methods through objects, and how multiple objects maintain separate states.|
|03|Constructors in Java|Default constructors, no-argument constructors, parameterized constructors, and how constructors initialize objects.|
|04|Constructor Overloading and Static Factory Methods|Multiple constructors with different parameters and Java's alternative to Dart named constructors: static factory methods.|
|05|`this` Keyword and Constructor Chaining|Referring to the current object, resolving field-name conflicts, calling another constructor using `this()`, and introducing copy constructors.|
|06|Static Properties and Methods|Static fields, static methods, class-level state, accessing static members, and static initialization blocks.|
|07|Object Initialization and Initialization Order|Field initialization, instance initializer blocks, constructor execution, static initialization, and the initialization issues you studied in Dart.|
|08|Encapsulation and Access Modifiers|`private`, `public`, `protected`, package-private access, getters, setters, validation, and protecting object state.|
|09|Packages and Class Accessibility|Java packages, imports, package organization, and how access modifiers behave across packages.|
|10|Class Inheritance|The `extends` keyword, parent and child classes, inherited fields and methods, the `Object` superclass, and Java's single class inheritance.|
|11|`super` Keyword|Accessing superclass members, calling superclass constructors, constructor chaining, and the relationship between `this()` and `super()`.|
|12|Method Overriding|Overriding inherited methods, the `@Override` annotation, overriding rules, and overloading vs overriding.|
|13|Polymorphism|Runtime polymorphism, upcasting, downcasting, dynamic method dispatch, and checking types using `instanceof`.|
|14|Abstract Classes and Abstract Methods|Creating abstract classes, abstract methods, concrete implementations, and when abstract classes are useful.|
|15|Java Interfaces|Declaring interfaces, implementing interfaces, interface contracts, and the difference between Java's explicit interfaces and Dart's implicit interface behavior.|
|16|`extends` vs `implements`|Extending classes, implementing interfaces, extending multiple interfaces, and why Java doesn't support multiple class inheritance.|
|17|Advanced Interface Features|Default methods, static methods, private interface methods, multiple interface inheritance, and resolving conflicting default methods.|
|18|Composition vs Inheritance|Object composition, delegation, loose coupling, when inheritance makes sense, and Java alternatives to Dart mixins.|
|19|`final` Keyword and Immutability|Final variables, final fields, final methods, final classes, immutable objects, and preventing unwanted modification or inheritance.|

### Important differences from Dart in Part 1

There are several concepts we'll need to approach differently.

|Dart concept|Java equivalent or alternative|
|---|---|
|Named constructors|Constructor overloading and static factory methods|
|Colon constructor shorthand|Field initializers, constructor chaining, and constructor bodies|
|`this`|Java `this` keyword|
|`.copyWith()`|Copy constructors, copy methods, or builder patterns|
|Static properties and methods|`static` fields and methods|
|Implicit interface of every class|Java requires explicit interface declarations|
|`extends`|`extends`|
|`implements`|`implements`|
|Abstract classes|Abstract classes|
|Mixins|No direct equivalent; composition, delegation, and interface default methods are alternatives|

One important distinction: Java classes can extend only one class, but they can implement multiple interfaces. An interface itself can extend multiple interfaces. [Oracle Docs](https://docs.oracle.com/javase/tutorial/java/IandI/interfaceDef.html?utm_source=chatgpt.com)

---

# Part 2 — Advanced Java OOP and Java-Specific Features

**Goal:** Understand Java's object model more deeply, learn advanced OOP patterns, and become comfortable with features you'll encounter in real Java and Spring Boot projects.

This part covers many of the concepts from your second Dart document, with several important Java additions.

|No.|Topic|What we'll learn|
|---|---|---|
|01|Overriding `toString()`|The `Object` class, default `toString()`, overriding it, and creating meaningful String representations of objects.|
|02|Overriding `equals()` and `hashCode()`|Object identity vs logical equality, equality contracts, hash codes, and why these methods matter for HashMap and HashSet.|
|03|Comparable and Comparator|The `Comparable<T>` interface, `compareTo()`, `Comparator<T>`, natural ordering, custom sorting, and sorting objects.|
|04|Generic Classes and Methods|Creating generic classes, generic interfaces, generic methods, type parameters, bounded generics, and working with reusable types.|
|05|Enum Classes|Creating enums, enum constructors, fields, methods, enum constants, and using enums in application logic.|
|06|Record Classes|Java records, canonical constructors, compact constructors, generated accessors, automatic `equals()`, `hashCode()`, and `toString()`.|
|07|Sealed Classes and Interfaces|`sealed`, `permits`, `non-sealed`, and controlling which classes can inherit from a class or implement an interface.|
|08|Java Class Types — Complete Overview|Concrete classes, abstract classes, final classes, sealed classes, non-sealed classes, records, enums, interfaces, annotation interfaces, and nested classes.|
|09|Nested Classes|Static nested classes, inner classes, local classes, anonymous classes, and when to use each.|
|10|Functional Interfaces, Lambdas, and Method References|Functional interfaces, `@FunctionalInterface`, lambda expressions, method references, and Java's alternative to Dart's callable `call()` objects.|
|11|Iterable and Iterator|Java's `Iterable<T>` and `Iterator<T>`, implementing custom iteration, encapsulating an internal List, and supporting enhanced for loops.|
|12|Dependency Injection and Interchangeable Implementations|Manual dependency injection, constructor injection, interface-based design, interchangeable implementations, and the Strategy pattern.|
|13|Singleton and Lazy Singleton|Private constructors, singleton objects, eager singleton, lazy initialization, thread safety, and Java's enum singleton pattern.|
|14|Object Creation Patterns|Static factory methods, builder pattern, copy constructors, custom copy methods, and Java alternatives to Dart named parameters and `copyWith()`.|
|15|Asynchronous Operations in Classes|Why Java constructors cannot be asynchronous, asynchronous methods, `CompletableFuture`, and static asynchronous factory methods.|
|16|Reflection, `Class<T>`, and Dynamic Proxies|Runtime type information, `.class`, `getClass()`, Java reflection, dynamic proxies, and the closest Java concepts to Dart's `noSuchMethod()` and runtime class inspection.|
|17|Fluent APIs and Method Chaining|Returning `this`, chaining methods, builder-style APIs, and Java alternatives to Dart's cascade operator.|
|18|Java Annotations|Built-in annotations, creating custom annotations, annotation targets, retention policies, and annotations you'll encounter in Spring Boot.|

---

# Important Java-Specific Adjustments

Some of your Dart topics don't have direct Java equivalents. I don't want you memorizing the wrong comparison, so here's how we'll approach them.

### 1. Named constructors

Dart:

```
class User {
  User.guest();
  User.admin();
}
```

Java doesn't support named constructors.

Instead, we'll learn two common techniques:

**Constructor overloading:**

```
User() { }

User(String name) { }
```

**Static factory methods:**

```
public static User createGuest() {
    return new User();
}
```

Static factory methods are particularly useful because their names can describe exactly what kind of object they create.

### 2. `copyWith()` and primary constructors

Java doesn't provide a built-in `copyWith()` method.

We'll explore copy constructors, custom copy methods, and builder patterns.

We'll also learn Java **record classes**, which are particularly useful for creating concise data-oriented types.

Records automatically provide components, constructors, accessors, `equals()`, `hashCode()`, and `toString()`. They also support compact constructors for validation. [Oracle Docs](https://docs.oracle.com/en/java/javase/25/language/records.html?utm_source=chatgpt.com)

Important distinction: Java records aren't primary constructors for ordinary classes. They're a separate kind of class with specific characteristics.

### 3. Mixins

Java doesn't have a native mixin mechanism equivalent to Dart's.

We'll compare three approaches:

- Composition.
- Delegation.
- Interface default methods.

These approaches can solve some of the same design problems, but they aren't identical to Dart mixins.

### 4. Callable objects and `noSuchMethod()`

Dart:

```
object();
```

Java doesn't support directly invoking an object using its type's special `call()` method.

Instead, we'll study functional interfaces such as:

```
Function<T, R>
Consumer<T>
Supplier<T>
Predicate<T>
```

For `noSuchMethod()`, Java has no direct equivalent. We'll look at dynamic proxies and reflection, while understanding that they don't reproduce Dart's behavior exactly.

### 5. Async constructors

Java constructors are synchronous.

You cannot make a constructor return a `CompletableFuture` or use `await` inside it.

Instead, we'll learn asynchronous initialization using methods and static factories that return `CompletableFuture<T>`.

### 6. Cascade operator

Java has no cascade operator equivalent to Dart's `..`.

We'll explore fluent method chaining and builder patterns as alternatives.

### 7. Private named parameters

Java doesn't support Dart-style named arguments in ordinary method and constructor calls.

We'll learn how builder patterns and static factory methods help make object creation clearer when there are many optional parameters.

---

# A Few Modern Java Features Worth Highlighting

There are three features I particularly want you to understand because they make Java considerably more expressive.

**Records**

Useful for data-carrying types, DTOs, and objects whose state is primarily defined by their components. [Oracle Docs](https://docs.oracle.com/en/java/javase/25/language/records.html?utm_source=chatgpt.com)

**Sealed classes and interfaces**

Useful when you want to control which classes are allowed to extend or implement a particular type. [Oracle Docs](https://docs.oracle.com/en/java/javase/25/language/sealed-classes-interfaces.html?utm_source=chatgpt.com)

**Flexible constructor bodies**

A Java 25 feature that permits certain statements before an explicit `super(...)` constructor invocation, subject to restrictions. We'll study why this exists and when it matters.