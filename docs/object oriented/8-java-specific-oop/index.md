---
sidebar_position: 8
title: 'Java OOP'
---

# 8. Java-Specific OOP Interview Questions

## 98. Why does Java not support multiple inheritance of classes?

Java ইচ্ছাকৃতভাবে একটি class-কে একসাথে **একাধিক class থেকে inherit** করার অনুমতি দেয় না — একটি class শুধু একটি `extends` clause-ই পেতে পারে। এর মূল কারণ হলো multiple class inheritance বিখ্যাত **diamond problem** তৈরি করে: যদি class `B` এবং `C` উভয়েই class `A` থেকে inherit করে এবং তারা `A`-এর একটি method override করে, তারপর class `D` যদি `B` ও `C` উভয় থেকেই inherit করার চেষ্টা করে, তাহলে compiler-এর কাছে অস্পষ্ট থেকে যায় `D` আসলে `B`-এর version নেবে নাকি `C`-এর version নেবে।

```text
      A
     / \
    B   C     <- B এবং C দুজনেই A-এর একটি method override করেছে
     \ /
      D       <- D কোন version পাবে? B-এর নাকি C-এর?
```

Java-এর designer-রা ভাষার simplicity এবং predictability বজায় রাখার জন্য সচেতনভাবে এই ambiguity সম্পূর্ণভাবে এড়িয়ে যাওয়ার সিদ্ধান্ত নিয়েছিলেন, যেখানে C++-এর মতো ভাষা multiple class inheritance অনুমতি দেয় কিন্তু তার সাথে জটিল resolution rule (যেমন explicit scope resolution, virtual inheritance) যোগ করতে বাধ্য হয়েছে।

### How do interfaces provide an alternative?

Java একটি class-কে **একাধিক interface** implement করার অনুমতি দেয়, যদিও একাধিক class extend করতে পারে না:

```java
interface Flyable {
    void fly();
}

interface Swimmable {
    void swim();
}

class Duck implements Flyable, Swimmable { // একাধিক interface — সমস্যাহীন
    public void fly() { /* ... */ }
    public void swim() { /* ... */ }
}
```

এটি নিরাপদ কারণ (Java 8-এর আগে) interface-এ শুধু method signature থাকতো, কোনো implementation বা instance state থাকতো না — তাই দুটি interface-এ একই method signature থাকলেও কোনো conflicting implementation-এর প্রশ্ন আসতো না, `Duck` class-কেই সেই method-এর একটি মাত্র implementation দিতে হতো। ফলে interface দিয়ে "multiple capability inherit করা" (is-capable-of সম্পর্ক) সম্ভব হয়, কিন্তু "multiple implementation inherit করা" (diamond সমস্যার মূল কারণ) সম্ভব হয় না।

### How does Java avoid the traditional diamond problem with classes?

Java 8-এর পর interface-এ `default` method যোগ হওয়ায় তত্ত্বগতভাবে একটি নতুন diamond-এর মতো পরিস্থিতি তৈরি হতে পারে — যদি দুটি interface একই signature-এর `default` method দেয় এবং একটি class দুটিই implement করে:

```java
interface A {
    default void greet() { System.out.println("Hello from A"); }
}

interface B {
    default void greet() { System.out.println("Hello from B"); }
}

class C implements A, B {
    // Compile error: এখানে C-কে অবশ্যই greet() override করতে হবে,
    // নাহলে "class C inherits unrelated defaults for greet()" error দেখাবে
    public void greet() {
        A.super.greet(); // explicitly কোনটা চাই তা বেছে নেওয়া যায়
    }
}
```

এখানে Java compile-time-এই এই ambiguity **detect করে এবং জোর করে**, developer-কে explicitly resolve করতে বাধ্য করে। (C++-এও diamond-এর ambiguous call compile-time error দেয়; পার্থক্য হলো সেখানে সমাধান হয় scope resolution বা virtual inheritance-এর মতো জটিল rule দিয়ে।) এই approach-টি Java-এর সামগ্রিক দর্শনের সাথে মেলে: ambiguous পরিস্থিতি compiler-লেভেলেই ধরে ফেলা, runtime surprise-এর ওপর নির্ভর না করা।

---

## 99. What is the difference between `==` and `equals()` in Java?

### What is reference equality?

`==` operator, primitive type-এর জন্য value compare করে, কিন্তু **object reference**-এর জন্য এটি **identity/reference equality** check করে — অর্থাৎ দুটি variable কি একই memory location-এ থাকা একই object-কে নির্দেশ করছে কিনা।

```java
String a = new String("hello");
String b = new String("hello");

System.out.println(a == b); // false — দুটি ভিন্ন object, যদিও content একই
```

`a` এবং `b` দুটি আলাদা `String` object, প্রতিটি নিজের memory address-এ তৈরি হয়েছে — `new String(...)` জোর করে একটি নতুন object তৈরি করে, এমনকি content একই হলেও। তাই `==` এখানে `false` return করে, কারণ এটি জিজ্ঞেস করছে "এরা কি একই object?", "এদের content কি একই?" নয়।

### What is logical/value equality?

`.equals()` method, default implementation-এ (যেটা `Object` class থেকে আসে) `==`-এর মতোই আচরণ করে, কিন্তু বেশিরভাগ class (যেমন `String`, wrapper class, বা user-defined class) এই method **override** করে **content/value equality** check করার জন্য।

```java
String a = new String("hello");
String b = new String("hello");

System.out.println(a.equals(b)); // true — content সমান
```

`String` class `.equals()` override করেছে যাতে এটি character-by-character content compare করে, object identity নয়। (`"java" == "java"` কেন `true` হয় — string pool-এর এই trap প্রশ্ন ১০৮-এ, এবং `Integer` 127 বনাম 128-এর `==` trap প্রশ্ন ১১০-এ আছে।) এই পার্থক্য মনে রাখার সহজ নিয়ম: **`==` জিজ্ঞেস করে "এরা কি একই object?", `.equals()` জিজ্ঞেস করে "এদের মান কি একই?"**। User-defined class-এ যদি meaningful value-based equality দরকার হয় (যেমন দুটি `Point(2, 3)` object-কে সমান বলে গণ্য করতে চাই), তাহলে সেই class-এ `.equals()` explicitly override করতে হবে — নাহলে default `Object.equals()` শুধু reference compare করবে, যা প্রায়ই অপ্রত্যাশিত ফলাফল দেয়।

---

## 100. What is the `equals()` and `hashCode()` contract in Java?

Java-তে `equals()` এবং `hashCode()`-এর মধ্যে একটি **আনুষ্ঠানিক চুক্তি (contract)** আছে, যা `Object` class-এর documentation-এ নির্ধারিত: **যদি দুটি object `.equals()` অনুযায়ী সমান হয়, তাহলে তাদের `.hashCode()`-ও অবশ্যই একই মান দিতে হবে।** (উল্টোটা বাধ্যতামূলক নয় — দুটি অসমান object-এর hash code একই হতে পারে, একে **hash collision** বলা হয়, এবং এটি স্বাভাবিক।)

```java
class Point {
    private final int x, y;

    Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object other) {
        if (this == other) return true;
        if (!(other instanceof Point)) return false;
        Point p = (Point) other;
        return x == p.x && y == p.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y); // equals()-এ ব্যবহৃত একই field দিয়ে hash তৈরি
    }
}
```

`equals()` override করার সময় `Object` documentation-এর পাঁচটি শর্তও মানতে হয় (exam-এ প্রায়ই জিজ্ঞেস করা হয়):

| শর্ত | অর্থ |
|---|---|
| Reflexive | `x.equals(x)` সবসময় `true` |
| Symmetric | `x.equals(y)` হলে `y.equals(x)`-ও `true` |
| Transitive | `x.equals(y)` ও `y.equals(z)` হলে `x.equals(z)` |
| Consistent | Object না বদলালে বারবার call করলে একই ফল |
| Null | `x.equals(null)` সবসময় `false`, কখনো exception নয় |

`instanceof` দিয়ে লেখা `equals()` subclass-এর সাথে symmetry ভাঙতে পারে (parent বলে "সমান", child বলে "সমান নয়") — তাই exact type মেলাতে অনেকে `getClass() != other.getClass()` ব্যবহার করেন, অথবা class-কে `final` রাখেন। আরেকটি বিপদ: **mutable object-কে `HashMap` key বানিয়ে পরে তার field বদলালে** hash বদলে যায়, entry ভুল bucket-এ থেকে যায় এবং `get()` আর খুঁজে পায় না — তাই key সবসময় immutable রাখা উচিত।

লক্ষণীয় যে `hashCode()` ঠিক সেই field-গুলোই ব্যবহার করছে যা `equals()`-এও ব্যবহৃত হয়েছে (`x` এবং `y`) — এটি contract বজায় রাখার মূল কৌশল: যদি দুটি `Point` object একই `x`, `y` রাখে (তাই `equals()` অনুযায়ী সমান), তাহলে `Objects.hash(x, y)`-ও নিশ্চিতভাবে একই মান দেবে।

### Why should equal objects return the same hash code?

`HashMap`, `HashSet`-এর মতো hash-based collection প্রথমে একটি object-এর `hashCode()` ব্যবহার করে সেটি কোন "bucket"-এ রাখা হবে তা নির্ধারণ করে, তারপর সেই bucket-এর ভেতরে `equals()` দিয়ে exact match খুঁজে বের করে। যদি দুটি সমান object ভিন্ন hash code দেয়, তাহলে তারা ভিন্ন bucket-এ চলে যেতে পারে — এবং একটি object দিয়ে `HashMap`-এ lookup করলে, যদিও একটি "logically equal" entry আসলে map-এ আছে, সেটি **খুঁজেই পাওয়া যাবে না**, কারণ lookup ভুল bucket-এ খোঁজা হবে।

### What problems occur when the contract is violated?

যদি একটি class শুধু `equals()` override করে কিন্তু `hashCode()` override না করে (বা ভুলভাবে override করে যাতে সমান object ভিন্ন hash দেয়), তাহলে বেশ কয়েকটি সূক্ষ্ম কিন্তু গুরুতর bug তৈরি হয়:

- **HashMap/HashSet-এ "হারিয়ে যাওয়া" entry:** একটি object দিয়ে `map.put(key, value)` করার পর, সেই একই "logically equal" key দিয়ে `map.get(key)` করলে `null` পাওয়া যেতে পারে, কারণ lookup ভুল bucket-এ খোঁজে।
- **Duplicate entries in a Set:** `HashSet`-এ দুটি "logically equal" object যোগ করলে, contract না মানলে দুটোই যোগ হয়ে যেতে পারে (deduplication কাজ করবে না), কারণ `Set` প্রথমে hash bucket দিয়ে filter করে, তারপর `equals()` চেক করে — ভুল bucket-এ থাকলে `equals()` চেক-ই হবে না।
- **অসামঞ্জস্যপূর্ণ আচরণ collection ভেদে:** `List`-এ কাজ করা কোড (যা linear `equals()` scan ব্যবহার করে) ঠিকঠাক চলতে পারে, কিন্তু একই object `HashMap`/`HashSet`-এ ব্যবহার করলে ভেঙে যেতে পারে — এই ধরনের bug debug করা কঠিন কারণ এটি শুধু নির্দিষ্ট collection type-এ প্রকাশ পায়।

এই কারণে IDE-গুলো (এবং Java-এর `record` টাইপ) সাধারণত `equals()` এবং `hashCode()` একসাথে জেনারেট করে, এবং একটি স্বতঃসিদ্ধ নিয়ম হলো: **যদি `equals()` override করেন, `hashCode()`-ও অবশ্যই override করুন, এবং দুটোই একই field-সেট ব্যবহার করে বানান।**

---

## 101. What are the important methods inherited from Java's `Object` class?

Java-তে প্রতিটি class implicitly `java.lang.Object` থেকে inherit করে (এমনকি explicitly `extends` না লিখলেও), তাই কিছু method সব object-এই স্বয়ংক্রিয়ভাবে available থাকে। সবচেয়ে গুরুত্বপূর্ণগুলো হলো: `equals()`, `hashCode()`, `toString()`, `getClass()`, (concurrency-সংক্রান্ত) `wait()`/`notify()`/`notifyAll()`, `protected clone()` (দেখুন প্রশ্ন ১২৭), এবং deprecated `finalize()` (দেখুন প্রশ্ন ১০৪)। এর মধ্যে `getClass()`, `wait()`, `notify()`, `notifyAll()` হলো `final` — override করা যায় না।

### What are `equals()`, `hashCode()`, `toString()`, and `getClass()` used for?

- **`equals(Object other)`:** default-এ reference equality (`==`-এর সমতুল্য) দেয়, কিন্তু value-based comparison দরকার হলে override করা হয় (দেখুন প্রশ্ন ৯৯ ও ১০০)।
- **`hashCode()`:** একটি `int` hash value দেয় যা hash-based collection (`HashMap`, `HashSet`) ব্যবহার করে object-কে দ্রুত bucket-এ organize করতে। `equals()` override করলে এটিও একসাথে override করা বাধ্যতামূলক (contract অনুযায়ী)।
- **`toString()`:** object-এর একটি human-readable string representation দেয়। Default implementation সাধারণত `ClassName@hexHashCode`-এর মতো একটি খুব কম তথ্যবহুল string দেয়:

  ```java
  class Point {
      private final int x, y;
      // ... constructor ...

      @Override
      public String toString() {
          return "Point(" + x + ", " + y + ")"; // override না করলে: Point@1b6d3586
      }
  }
  ```

  Debugging, logging, এবং console output-এ readable তথ্য দেখানোর জন্য প্রায় সব meaningful class-এই `toString()` override করা একটি common ও ভালো practice।

- **`getClass()`:** object-এর actual **runtime class** ফেরত দেয় (একটি `Class<?>` object হিসেবে), এমনকি যদি সেই object একটি parent type-এর reference দিয়ে ধরা থাকে। এটি reflection, logging, বা runtime type-checking-এ ব্যবহৃত হয় — যেমন `equals()`-এর implementation-এ প্রায়ই `other.getClass() == this.getClass()` চেক করা হয় নির্দিষ্ট class match নিশ্চিত করতে (`instanceof`-এর একটি বিকল্প, যেটা subclass-কেও অনুমতি দেয়, `getClass()` comparison exact match চায়)।

---

## 102. Can static, private, or final methods be overridden in Java?

সংক্ষেপে: **না, এই তিন ধরনের কোনো method-ই traditional অর্থে override করা যায় না** — যদিও প্রতিটির কারণ ভিন্ন, এবং `static` method-এর ক্ষেত্রে একটি ভিন্ন (এবং প্রায়ই বিভ্রান্তিকর) আচরণ ঘটে যাকে **method hiding** বলা হয়।

- **`static` method:** Override করা যায় না, কিন্তু subclass একই signature-এর একটি static method declare করতে পারে — এটিকে **hiding** বলা হয়, override নয়।
- **`private` method:** Subclass-এর কাছে দৃশ্যমানই নয়, তাই override করার প্রশ্নই আসে না। Subclass যদি একই signature-এর একটি method লেখে, সেটি সম্পূর্ণ নতুন, unrelated একটি method।
- **`final` method:** ভাষা explicitly override করা **নিষিদ্ধ** করে — subclass চেষ্টা করলে compile-time error হয়।

### What happens when a subclass declares a static method with the same signature?

```java
class Animal {
    static void identify() { System.out.println("I am an Animal"); }
}

class Dog extends Animal {
    static void identify() { System.out.println("I am a Dog"); } // override নয়, hiding
}

Animal a = new Dog();
a.identify(); // "I am an Animal" ছাপায় — reference-এর static (compile-time) type ব্যবহৃত হয়!
```

এখানে গুরুত্বপূর্ণ পার্থক্যটি হলো: instance method-এর ক্ষেত্রে (polymorphism) call-টি **runtime-এ object-এর actual type** অনুযায়ী resolve হয় (dynamic dispatch), কিন্তু static method-এর call **compile-time-এ reference-এর declared type** অনুযায়ী resolve হয় (static binding) — কারণ static method call-এর জন্য কোনো actual object/receiver দরকারই হয় না, এটি নিছক class-এর সাথে সংযুক্ত একটি function call, যা compiler-ই আগে থেকে ঠিক করে ফেলে কোনটা call হবে।

### Why are private methods not normally overridden?

Override করার পূর্বশর্ত হলো method-টি subclass-এর কাছে visible/accessible হতে হবে, যাতে subclass সেটিকে "replace" করতে পারে এবং polymorphic call সেই replacement খুঁজে পায়। `private` method definition অনুযায়ী শুধু declaring class-এর ভেতরেই দৃশ্যমান — subclass-এর কাছে এর অস্তিত্বই "invisible"। (Static ও instance method-এর মধ্যে "override"-এর চেষ্টা compile error দেয় — instance method static method-কে override করতে পারে না, এবং static method instance method-কে hide করতে পারে না; এই ধরনের compile-error ও output trap-গুলো প্রশ্ন ১২৫-এ আছে।) তাই যদি একটি subclass একই নামের ও signature-এর একটি method declare করে, সেটি parent-এর private method-কে override করছে না — এটি সম্পূর্ণ আলাদা, নতুন একটি method, যার সাথে parent-এর private method-এর কোনো polymorphic সম্পর্ক নেই (এবং `@Override` annotation ব্যবহার করলে compile error দেখাবে, কারণ compiler কোনো override-যোগ্য method খুঁজে পাবে না)।

---

## 103. What kinds of methods can a Java interface contain?

আধুনিক Java (8 এবং তার পরবর্তী ভার্সন) interface-এ চার ধরনের method থাকতে পারে: **abstract** (কোনো body নেই), **default** (একটি default implementation আছে), **static** (interface-এর সাথে যুক্ত utility method), এবং **private** (Java 9+ থেকে, শুধু interface-এর নিজের default/static method-গুলোর মধ্যে shared helper logic-এর জন্য)।

```java
interface PaymentProcessor {
    // abstract method — implementer-কে অবশ্যই দিতে হবে
    PaymentResult process(Money amount);

    // default method — override না করলে এই implementation ব্যবহৃত হবে
    default PaymentResult processWithLogging(Money amount) {
        log(amount);
        return process(amount);
    }

    // static method — interface নাম দিয়ে সরাসরি call হয়, instance দরকার নেই
    static PaymentProcessor noOp() {
        return amount -> PaymentResult.skipped();
    }

    // private method (Java 9+) — শুধু interface-এর ভেতরে ব্যবহারযোগ্য helper
    private void log(Money amount) {
        System.out.println("Processing: " + amount);
    }
}
```

### What are abstract, default, static, and private interface methods?

- **Abstract:** ঐতিহ্যবাহী interface method — শুধু একটি signature, কোনো body নেই। Implementing class-কে অবশ্যই এটি সংজ্ঞায়িত করতে হবে।
- **Default:** একটি body-সহ method, যা implementing class override না করলে ব্যবহৃত হয়। এটি interface-এ backward-compatible নতুন method যোগ করার সুযোগ দেয় (দেখুন নিচের প্রশ্ন)।
- **Static:** interface-এর সাথে যুক্ত একটি utility method, যা কোনো implementing instance ছাড়াই সরাসরি `InterfaceName.method()` দিয়ে call হয় — অনেকটা একটি class-এর static method-এর মতো, কিন্তু এখানে সেটি interface-এর namespace-এ থাকে (যেমন factory method তৈরি করতে)।
- **Private (Java 9+):** interface-এর ভেতরের default/static method-গুলোর মধ্যে code duplication কমাতে ব্যবহৃত হয় — এটি বাইরে থেকে (implementing class বা caller থেকে) দেখা বা call করা যায় না, শুধু interface-এর নিজের অন্য method-এর ভেতর থেকেই call করা যায়।

### Why were default methods introduced?

Default method Java 8-এ প্রধানত একটি নির্দিষ্ট backward-compatibility সমস্যা সমাধানের জন্য চালু করা হয়েছিল: **কীভাবে একটি বহুল-ব্যবহৃত interface-এ নতুন method যোগ করা যায়, বিদ্যমান সব implementing class ভেঙে না দিয়ে?**

Default method আসার আগে, `List`-এর মতো interface-এ (বা তার parent `Iterable`-এ, যেখানে Java 8-এ আসলে `forEach()` যোগ হয়েছে) একটি নতুন method যোগ করলে, `List` implement করা প্রতিটি existing class-এ (developer-দের নিজেদের কোড সহ, third-party library সহ) সেই নতুন method বাধ্যতামূলকভাবে implement করতে হতো, নাহলে compile error হতো — যা Java-এর বিশাল ecosystem জুড়ে একটি বিরাট breaking change তৈরি করত। Default method এই সমস্যা সমাধান করে: interface-এ নতুন method যোগ করার সময় একটি sensible default implementation দেওয়া যায়, যাতে existing implementing class-গুলো কোনো পরিবর্তন ছাড়াই compile হতে থাকে (তারা automatically default behavior পায়), এবং শুধু যারা নতুন, customized behavior চায় তারাই সেটি override করে। এটি মূলত Java 8-এর Stream API এবং lambda-friendly method (যেমন `Collection.stream()`, `Iterable.forEach()`) চালু করার জন্যই প্রয়োজনীয় হয়ে পড়েছিল।

---

## 104. What is the difference between `final`, `finally`, and `finalize()` in Java?

এই তিনটি শব্দ দেখতে একই রকম হলেও তাদের উদ্দেশ্য সম্পূর্ণ ভিন্ন এবং একটি সাধারণ বিভ্রান্তির উৎস — এদের একে অপরের সাথে কোনো সরাসরি সম্পর্ক নেই।

| শব্দ | ধরন | উদ্দেশ্য |
|---|---|---|
| `final` | keyword/modifier | Variable-কে reassign-অযোগ্য, method-কে override-অযোগ্য, বা class-কে extend-অযোগ্য করে |
| `finally` | control-flow block | `try`-এর সাথে ব্যবহৃত হয়, exception ঘটুক বা না ঘটুক — নিশ্চিতভাবে execute হয় |
| `finalize()` | `Object`-এর একটি instance method | (ঐতিহাসিকভাবে) garbage collector object destroy করার আগে call করত |

```java
final int MAX = 100; // final variable — পুনরায় assign করা যাবে না

try {
    riskyOperation();
} finally {
    cleanup(); // exception হোক বা না হোক, এই block অবশ্যই চলবে
}
```

### Why is `finalize()` deprecated/obsolete for resource management?

`finalize()` মূলত এই idea নিয়ে ডিজাইন করা হয়েছিল যে garbage collector একটি object-কে reclaim করার ঠিক আগে সেই object-এর `finalize()` method call করবে, যাতে সেখানে file handle বন্ধ করা, network connection ছেড়ে দেওয়া ইত্যাদি "cleanup" কাজ করা যায়। কিন্তু বাস্তবে এই approach-এ গুরুতর সমস্যা ছিল, যার কারণে Java 9-এ এটি **deprecated** করা হয় এবং Java 18-এ (JEP 421) **"deprecated for removal"** হিসেবে চিহ্নিত করা হয় — অর্থাৎ ভবিষ্যতের কোনো ভার্সনে এটি সরিয়ে ফেলা হবে:

- **Timing অনিশ্চিত:** garbage collector কখন (বা আদৌ) চলবে তার কোনো guarantee নেই — একটি object তৈরির পর memory থেকে reclaim হতে কয়েক মিলিসেকেন্ড থেকে অনেকক্ষণ (বা program শেষ হওয়া পর্যন্ত কখনোই না) লাগতে পারে। ফলে `finalize()`-এর ওপর নির্ভর করে resource cleanup করলে, resource "কখন" মুক্ত হবে তা predict করা অসম্ভব — file handle বা connection অনির্দিষ্টকাল খোলা থেকে যেতে পারে।
- **Performance overhead:** `finalize()`-যুক্ত object-গুলো normal garbage collection-এর তুলনায় বেশি ধীরে reclaim হয়, কারণ GC-কে অতিরিক্ত bookkeeping করতে হয়।
- **Exception silently গিলে ফেলা:** `finalize()`-এর ভেতরে exception হলে, সেটি সাধারণত silently ignore হয়ে যায়, যা bug লুকিয়ে রাখতে পারে।
- **Object "পুনরুজ্জীবিত" হওয়ার সম্ভাবনা:** `finalize()`-এর ভেতর থেকে object-টি আবার একটি live reference-এ assign করা সম্ভব ("resurrection"), যা GC-এর behavior-কে জটিল এবং অনির্দেশ্য করে তোলে।

আধুনিক Java resource management-এর জন্য এর বদলে **`try-with-resources`** (`AutoCloseable` interface-এর সাথে) ব্যবহার করার পরামর্শ দেয়, যা deterministic, immediate cleanup guarantee করে:

```java
try (FileInputStream file = new FileInputStream("data.txt")) {
    // file ব্যবহার করা হচ্ছে
} // block শেষ হওয়ার সাথে সাথেই file.close() স্বয়ংক্রিয়ভাবে call হয়, GC-এর অপেক্ষা করতে হয় না
```

---

## 105. How do you create an immutable class in Java?

Java-তে একটি সত্যিকারের immutable class তৈরি করতে সাধারণত নিচের নিয়মগুলো একসাথে মানতে হয়:

```java
final class Point {                          // 1. class-কে final করা (subclass দিয়ে mutation যোগ করা রোধ)
    private final int x;                      // 2. field-গুলো private ও final
    private final int y;

    public Point(int x, int y) {              // 3. constructor-এই সম্পূর্ণ state initialize করা
        this.x = x;
        this.y = y;
    }

    public int getX() { return x; }           // 4. শুধু getter, কোনো setter নেই
    public int getY() { return y; }

    public Point translate(int dx, int dy) {  // 5. "modifier" method নতুন object return করে
        return new Point(x + dx, y + dy);      //    original object অপরিবর্তিত থাকে
    }
}
```

সম্পূর্ণ checklist:

1. **Class-কে `final` করা** — যাতে কোনো subclass তৈরি করে সেই subclass-এ mutable behavior যোগ করা না যায় (একটি malicious বা careless subclass অন্যথায় immutability-র প্রতিশ্রুতি ভেঙে দিতে পারত)।
2. **সব field `private` ও `final` করা** — যাতে বাইরে থেকে সরাসরি access বা reassignment না করা যায়।
3. **শুধুমাত্র constructor-এই সম্পূর্ণ, valid state তৈরি করা** — object তৈরির পর তার কোনো অংশে "আংশিক" state থাকা উচিত নয়।
4. **কোনো setter method না দেওয়া** — শুধু getter (read-only access) দেওয়া।
5. **Mutable field থাকলে defensive copy করা** — যদি কোনো field একটি mutable object (যেমন `Date`, `List`, বা array) reference করে, তাহলে constructor-এ receive করার সময় এবং getter-এ return করার সময় উভয় জায়গাতেই একটি copy তৈরি করা উচিত, নাহলে বাইরের কোড সেই mutable object-এর মাধ্যমে "ভেতরে ঢুকে" internal state বদলে দিতে পারবে (যদিও `Point`-এর ভেতরের কোনো field mutable নয়, এই নিয়মটি এমন class-এর ক্ষেত্রে প্রযোজ্য যাদের mutable field থাকে)।
6. **Constructor থেকে `this` বাইরে leak না করা** — constructor শেষ হওয়ার আগে `this` কোনো listener/registry-তে দিলে অন্য thread অসম্পূর্ণ object দেখতে পারে (দেখুন প্রশ্ন ১১২)। মনে রাখবেন, `final` field মানেই immutable নয় — `final List` reference-এর ভেতরের list বদলানো যায় (দেখুন প্রশ্ন ১২৪)।
7. **"Modifier"-এর মতো দেখতে যেকোনো method নতুন object return করা** — যেমন `translate()`, যা `x`/`y` সরাসরি বদলায় না, বরং একটি নতুন `Point` তৈরি করে ফেরত দেয়।

### Why are `String` and many value-like types immutable?

`String`, wrapper class (`Integer`, `Long`, ইত্যাদি), এবং `LocalDate`-এর মতো Java-এর অনেক core "value-like" type ইচ্ছাকৃতভাবে immutable করে রাখা হয়েছে, বেশ কয়েকটি কারণে:

- **String pooling/interning:** Java একটি "string constant pool" রাখে, যেখানে একই literal value একাধিকবার ব্যবহার হলে একই object পুনরায় ব্যবহার করা হয় (মেমরি বাঁচাতে)। এটি নিরাপদ শুধুমাত্র কারণ `String` immutable — যদি কেউ একটি shared `String` object মিউটেট করতে পারতো, তাহলে সেটি সেই একই object ব্যবহারকারী প্রতিটি অন্য variable-কেও অপ্রত্যাশিতভাবে বদলে দিত।
- **Hash-based collection-এ নিরাপদ ব্যবহার:** যেহেতু `String` প্রায়ই `HashMap` key হিসেবে ব্যবহৃত হয়, immutability নিশ্চিত করে যে key তৈরি হওয়ার পর তার `hashCode()` কখনো বদলাবে না — নাহলে key যোগ করার পর তার hash বদলে গেলে map-এ সেটি "হারিয়ে" যেতে পারত (দেখুন প্রশ্ন ১০০-এর আলোচনা)।
- **Thread safety:** Immutable object multiple thread-এর মধ্যে কোনো synchronization ছাড়াই নিরাপদে share করা যায়, কারণ কোনো thread-ই সেটির state বদলাতে পারে না।
- **Security:** `String`-এর মতো type প্রায়ই sensitive context-এ ব্যবহৃত হয় (যেমন file path, network address, class name reflection-এ) — যদি `String` mutable হতো, তাহলে একটি method-এ argument হিসেবে পাস করার পর caller সেটি পেছনে থেকে বদলে দিতে পারত, যা security-sensitive validation bypass করার একটি সম্ভাব্য পথ খুলে দিত।

এই কারণগুলো একসাথে immutability-কে শুধু একটি "nice-to-have" ডিজাইন পছন্দ নয়, বরং Java-এর মৌলিক infrastructure (string pooling, hash collection, security model)-এর একটি প্রয়োজনীয় ভিত্তি করে তোলে।

---

## 106. What are upcasting and downcasting in Java?

**Upcasting** হলো একটি subtype object-কে তার supertype (parent class বা implemented interface)-এর reference হিসেবে treat করা। **Downcasting** হলো এর উল্টো — একটি supertype reference-কে আবার তার নির্দিষ্ট subtype-এ ফিরিয়ে নেওয়া।

```java
class Animal {}
class Dog extends Animal {
    void bark() { System.out.println("Woof!"); }
}

Animal animal = new Dog();      // upcasting — implicit, সবসময় নিরাপদ

Dog dog = (Dog) animal;         // downcasting — explicit cast লাগে, সবসময় নিরাপদ নয়
dog.bark();
```

Upcasting সবসময় **implicit/automatic এবং নিরাপদ**, কারণ একটি `Dog` object সবসময়ই একটি `Animal` (is-a সম্পর্ক অনুযায়ী) — কোনো তথ্য হারানোর ভয় নেই, শুধু reference-এর "দৃষ্টিভঙ্গি" সংকীর্ণ (`Animal`-এর দৃষ্টিতে) হয়ে যায়, যদিও underlying object একই থাকে (এখনও একটি `Dog`)। Downcasting **explicit cast syntax** দরকার হয় এবং **compile-time-এ guaranteed নিরাপদ নয়** — কারণ একটি `Animal` reference আসলে একটি `Dog`, `Cat`, বা অন্য কোনো `Animal` subtype-এর object ধরে থাকতে পারে, এবং সেটা compile-time-এ জানার কোনো উপায় নেই।

### What is `instanceof` used for?

`instanceof` operator runtime-এ একটি object-এর actual type check করে, downcast করার আগে সেটি নিরাপদ কিনা যাচাই করার জন্য ব্যবহৃত হয়:

```java
if (animal instanceof Dog) {
    Dog dog = (Dog) animal; // এখন এই cast নিরাপদ, কারণ আমরা আগেই check করেছি
    dog.bark();
}

// আধুনিক Java (16+) — pattern matching দিয়ে check এবং cast একসাথে:
if (animal instanceof Dog dog) {
    dog.bark(); // আলাদা cast লেখার দরকার নেই, dog variable ইতিমধ্যেই Dog টাইপ
}
```

`instanceof` ব্যবহার করে "guard" করা downcasting-এর সবচেয়ে সাধারণ ও নিরাপদ প্র্যাকটিস — এটি runtime error এড়াতে সাহায্য করে, যেহেতু compiler নিজে থেকে downcast-এর নিরাপত্তা নিশ্চিত করতে পারে না।

### What happens when an invalid downcast is attempted?

যদি একটি downcast করার চেষ্টা করা হয় যেখানে actual runtime object সেই target type-এর নয়, তাহলে Java একটি **`ClassCastException`** throw করে, runtime-এ:

```java
Animal animal = new Animal(); // এটা আসলে একটি plain Animal, Dog নয়

Dog dog = (Dog) animal; // compile হয়ে যায় (compiler শুধু hierarchy check করে),
                         // কিন্তু runtime-এ ClassCastException throw করে
```

এখানে compiler কোনো error দেয় না, কারণ `Animal`-থেকে-`Dog`-এ cast করাটা **type hierarchy অনুযায়ী সম্ভব** (`Dog` একটি `Animal`-এর subtype) — compiler শুধু এটুকু নিশ্চিত করে যে cast-টি hierarchy-গতভাবে অর্থবহ, কিন্তু runtime-এ **actual object** টি সত্যিই `Dog`-এর instance কিনা তা যাচাই করে না। এই যাচাইটা শুধু runtime-এই সম্ভব, কারণ তখনই object-এর প্রকৃত (actual) type জানা যায়। এই কারণেই downcast করার আগে `instanceof` দিয়ে check করা এত গুরুত্বপূর্ণ একটি practice — এটি একটি সম্ভাব্য runtime crash-কে একটি নিয়ন্ত্রিত, predictable `if` branch-এ রূপান্তরিত করে।

---

## 107. Is Java pass-by-value or pass-by-reference?

Java **সবসময় pass-by-value**। কোনো ব্যতিক্রম নেই। বিভ্রান্তি তৈরি হয় কারণ object-এর ক্ষেত্রে যে "value" pass হয় সেটি হলো **reference-এর একটি copy** — object নিজে নয়। অর্থাৎ method parameter হলো caller-এর variable-এর একটি নতুন copy; primitive হলে value-টির copy, আর object হলে একই object-এর দিকে নির্দেশ করা reference-এর copy।

```java
class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

public class Main {
    static void increment(int n) {
        n++;                       // শুধু local copy বদলায়
    }

    static void modify(Point p) {
        p.x = 100;                 // copy-করা reference দিয়ে একই object mutate হচ্ছে
    }

    static void reassign(Point p) {
        p = new Point(5, 5);       // local copy এখন নতুন object নির্দেশ করে
        p.x = 999;                 // caller-এর object অপরিবর্তিত
    }

    public static void main(String[] args) {
        int count = 10;
        increment(count);
        System.out.println(count);     // 10

        Point p1 = new Point(1, 1);
        modify(p1);
        System.out.println(p1.x);      // 100

        reassign(p1);
        System.out.println(p1.x);      // 100 (999 নয়!)
    }
}
```

```mermaid
graph LR
    subgraph "main()"
        P1["p1 (reference)"]
    end
    subgraph "modify(p)"
        P["p (reference-এর copy)"]
    end
    P1 --> OBJ["Point object<br/>x = 100"]
    P --> OBJ
```

### What happens when an object reference is passed to a method?

Method-এর parameter একটি নতুন local variable, যার মধ্যে caller-এর reference-টির value (object-এর address) copy হয়। তাই দুটি ফলাফল হয়:

| Method-এর ভেতরে কাজ | Caller-এর ওপর প্রভাব |
|---|---|
| `p.x = 100` — reference দিয়ে object-এর state বদলানো | **দেখা যায়**, কারণ দুই reference একই object নির্দেশ করে |
| `p = new Point(...)` — parameter-কে নতুন object-এ reassign করা | **দেখা যায় না**, কারণ শুধু local copy বদলেছে |

`String`, `Integer`-এর মতো immutable object pass করলে method-এর ভেতরে object mutate করার কোনো উপায় নেই, তাই মনে হয় যেন "value" pass হয়েছে — কিন্তু mechanism একই:

```java
static void change(String s) {
    s = s + "!";   // নতুন String object তৈরি হয়, local s সেটি নির্দেশ করে
}

String name = "Java";
change(name);
System.out.println(name); // Java
```

### Why does a swap method not work in Java?

```java
static void swap(Point a, Point b) {
    Point temp = a;
    a = b;
    b = temp;      // শুধু local copy-গুলো swap হলো
}

Point first = new Point(1, 1);
Point second = new Point(2, 2);
swap(first, second);
System.out.println(first.x); // 1 — swap হয়নি
```

`swap()`-এর `a` ও `b` হলো caller-এর `first` ও `second` reference-এর copy। Copy-গুলোর মধ্যে অদলবদল করলে caller-এর variable-এ কোনো প্রভাব পড়ে না। C++-এ `void swap(Point& a, Point& b)` লিখলে caller-এর variable নিজেই পরিবর্তিত হয় (true pass-by-reference), কিন্তু Java-তে এমন কোনো syntax নেই। Java-তে swap করতে হলে object-এর **field** swap করতে হয়, অথবা array/holder object-এর ভেতরের element swap করতে হয়।

> **Interview-এ এক লাইনের উত্তর:** "Java is strictly pass-by-value; for objects, the value being passed is a copy of the reference."

---

## 108. How does the String pool work in Java?

**String pool** (string constant pool / intern pool) হলো heap-এর একটি বিশেষ এলাকা (Java 7 থেকে heap-এ; তার আগে PermGen-এ ছিল), যেখানে JVM **string literal**-গুলোর একটি করে copy রাখে। একই literal একাধিকবার লিখলে নতুন object তৈরি হয় না — pool-এর একই object reuse হয়। এটি নিরাপদ শুধু কারণ `String` immutable (দেখুন প্রশ্ন ১০৫)।

```java
String a = "java";
String b = "java";
String c = new String("java");
String d = c.intern();

System.out.println(a == b);       // true  — দুটিই pool-এর একই object
System.out.println(a == c);       // false — c হলো heap-এ নতুন object
System.out.println(a == d);       // true  — intern() pool-এর object ফেরত দেয়
System.out.println(a.equals(c));  // true  — content একই
```

```mermaid
graph LR
    subgraph Heap
        subgraph "String Pool"
            L["literal: java"]
        end
        N["new String object: java"]
    end
    A[a] --> L
    B[b] --> L
    D[d] --> L
    C[c] --> N
```

### What is the difference between a String literal and `new String()`?

- **Literal (`"java"`)**: class load/first use-এর সময় pool-এ খোঁজা হয়; থাকলে সেই object reuse হয়, না থাকলে pool-এ একটি তৈরি হয়।
- **`new String("java")`**: সবসময় heap-এ একটি **নতুন** object তৈরি করে, pool-এ আগে থেকে থাকলেও।

একটি classic প্রশ্ন: **`String s = new String("java");` কতগুলো object তৈরি করে?** উত্তর: **সর্বোচ্চ দুটি** — `"java"` literal pool-এ না থাকলে সেখানে একটি, এবং `new` দিয়ে heap-এ আরেকটি। Literal আগে থেকেই pool-এ থাকলে শুধু একটি নতুন object তৈরি হয়।

### What does `intern()` do?

`intern()` pool-এ সমান content-এর একটি String খোঁজে। পেলে সেই pooled reference ফেরত দেয়; না পেলে এই String-টিকে pool-এ যোগ করে সেটিরই reference ফেরত দেয়। ফলে `s1.intern() == s2.intern()` সত্য হয় যদি এবং কেবল যদি `s1.equals(s2)`। বাস্তব code-এ সাধারণত `intern()` ব্যবহার করতে হয় না — String comparison-এর জন্য সবসময় `equals()` ব্যবহার করাই সঠিক।

### Why does `==` sometimes work with Strings?

কারণ compiler **compile-time constant expression**-কে আগেই একটি literal-এ পরিণত করে pool-এ রাখে। Runtime-এ variable দিয়ে তৈরি String নতুন object হয়:

```java
String a = "java";

String e = "ja" + "va";        // compile-time constant → "java" literal
System.out.println(a == e);    // true

String part = "ja";
String f = part + "va";        // runtime concatenation → নতুন object
System.out.println(a == f);    // false

final String fixed = "ja";     // final + constant initializer = compile-time constant
String g = fixed + "va";
System.out.println(a == g);    // true
```

এই কারণেই `==` দিয়ে String compare করা একটি বিপজ্জনক bug — কিছু ক্ষেত্রে "কাকতালীয়ভাবে" কাজ করে, কিছু ক্ষেত্রে করে না। **নিয়ম:** String content compare করতে সবসময় `equals()` (বা case ignore করতে `equalsIgnoreCase()`) ব্যবহার করুন।

---

## 109. What is the difference between `String`, `StringBuilder`, and `StringBuffer`?

| বিষয় | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| Mutability | Immutable | Mutable | Mutable |
| Thread safety | Thread-safe (immutable বলে) | Thread-safe নয় | Thread-safe (method `synchronized`) |
| Performance | বারবার পরিবর্তনে ধীর (প্রতিবার নতুন object) | সবচেয়ে দ্রুত | Synchronization-এর কারণে `StringBuilder`-এর চেয়ে ধীর |
| চালু হয়েছে | Java 1.0 | Java 5 | Java 1.0 |
| কখন ব্যবহার | Fixed text, map key, constant | Single thread-এ string তৈরি (সবচেয়ে common) | একাধিক thread একই buffer-এ লিখলে (বাস্তবে বিরল) |

```java
String s = "Hello";
s.concat(" World");              // নতুন String তৈরি হয়, কিন্তু assign করা হয়নি
System.out.println(s);           // Hello

StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");             // একই object-এর ভেতরে পরিবর্তন
System.out.println(sb);          // Hello World

sb.reverse();                    // StringBuilder-এর নিজস্ব utility method
System.out.println(sb);          // dlroW olleH
```

`StringBuilder` এবং `StringBuffer` উভয়েই `equals()` override **করে না** — তাই `new StringBuilder("a").equals(new StringBuilder("a"))` হলো `false`। Content compare করতে `toString()` করে নিতে হয় (অথবা Java 11+ এ `compareTo()`)।

### Why is string concatenation in a loop slow?

```java
String result = "";
for (int i = 0; i < 10_000; i++) {
    result += i;   // প্রতিবার পুরনো content copy করে নতুন String তৈরি
}
```

`String` immutable, তাই প্রতিটি `+=` পুরনো সব character copy করে একটি নতুন object তৈরি করে। n বার loop চললে মোট copy হয় প্রায় 1 + 2 + ... + n = **O(n²)** character, আর অসংখ্য অস্থায়ী object GC-এর ওপর চাপ ফেলে। `StringBuilder` একটি resizable internal buffer রাখে, তাই amortized **O(n)**:

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10_000; i++) {
    sb.append(i);
}
String result = sb.toString();
```

একটি single expression-এ (`"a" + x + "b"`) `+` ব্যবহার করা ঠিক আছে — compiler নিজেই সেটি optimize করে (Java 9+ এ `invokedynamic`-ভিত্তিক `StringConcatFactory`)। সমস্যা শুধু loop-এর ভেতরে বারবার concatenation-এ।

---

## 110. What is autoboxing, and how does Integer caching work?

**Autoboxing** হলো compiler-এর স্বয়ংক্রিয়ভাবে primitive-কে তার wrapper object-এ রূপান্তর (`int` → `Integer`), আর **unboxing** হলো উল্টোটা (`Integer` → `int`)। Compiler ভেতরে `Integer.valueOf(int)` এবং `intValue()` call বসিয়ে দেয়।

```java
List<Integer> list = new ArrayList<>();
list.add(5);              // autoboxing: list.add(Integer.valueOf(5))
int first = list.get(0);  // unboxing:   list.get(0).intValue()
```

### Why is `Integer a = 127, b = 127; a == b` true but 128 false?

`Integer.valueOf()` **-128 থেকে 127** পর্যন্ত value-এর জন্য একটি pre-created cache থেকে object ফেরত দেয়। এই range-এর বাইরে প্রতিবার নতুন object তৈরি হয়। `==` object-এর ক্ষেত্রে reference compare করে (দেখুন প্রশ্ন ৯৯), তাই:

```java
Integer a = 127, b = 127;
System.out.println(a == b);       // true  — cache-এর একই object

Integer c = 128, d = 128;
System.out.println(c == d);       // false — দুটি আলাদা object
System.out.println(c.equals(d));  // true  — value একই

int e = 128;
System.out.println(c == e);       // true  — একপাশে primitive থাকলে unboxing হয়, value compare হয়
```

| Wrapper | Cache |
|---|---|
| `Byte`, `Short`, `Integer`, `Long` | -128 থেকে 127 |
| `Character` | 0 থেকে 127 |
| `Boolean` | `TRUE`, `FALSE` |
| `Float`, `Double` | কোনো cache নেই |

`Integer`-এর upper limit JVM flag `-XX:AutoBoxCacheMax` দিয়ে বাড়ানো যায়, তাই cache-এর ওপর নির্ভর করে logic লেখা ভুল। **নিয়ম:** wrapper object compare করতে `equals()` ব্যবহার করুন। `new Integer(5)` constructor Java 9-এ deprecated এবং পরে removal-এর জন্য চিহ্নিত — `Integer.valueOf()` ব্যবহার করুন।

### When can unboxing throw `NullPointerException`?

Wrapper variable `null` হলে unboxing-এর সময় `null.intValue()` call হয় — ফলে `NullPointerException`। এটি সূক্ষ্ম, কারণ code-এ কোনো method call দেখা যায় না:

```java
Integer count = null;
int total = count;                         // NPE

Map<String, Integer> stock = new HashMap<>();
int qty = stock.get("pen");                // key নেই → null → NPE

Boolean flag = null;
if (flag) { }                              // NPE

Integer x = null;
int y = true ? x : 0;                      // NPE — ternary-তে x unbox হয়
```

আরেকটি type-related trap:

```java
Long id = 10L;
System.out.println(id.equals(10));   // false — 10 autobox হয় Integer-এ, Long নয়
System.out.println(id.equals(10L));  // true
```

---

## 111. What is the order of initialization in Java?

একটি object তৈরি হওয়ার সময় Java নির্দিষ্ট ক্রমে কয়েকটি ধাপ চালায়। এই ক্রম জানা থাকলে "output কী হবে?" ধরনের প্রশ্নের উত্তর দেওয়া সহজ হয়।

**ধাপ ১ — Class initialization (প্রতি class-এ শুধু একবার, প্রথম ব্যবহারের সময়):**
1. Parent class-এর static field initializer ও `static {}` block (source-এ যে ক্রমে লেখা)
2. Child class-এর static field initializer ও `static {}` block

**ধাপ ২ — Object creation (প্রতিটি `new`-এ):**
1. Memory allocate হয়, সব field default value পায় (`0`, `false`, `null`)
2. Child constructor call হয়, যার প্রথম কাজ `super(...)` — তাই parent-এর পালা আগে:
   - Parent-এর instance field initializer ও `{}` instance block (source ক্রমে)
   - Parent constructor-এর বাকি body
3. Child-এর instance field initializer ও `{}` instance block (source ক্রমে)
4. Child constructor-এর বাকি body

```java
class Parent {
    static { System.out.println("1. Parent static block"); }
    { System.out.println("3. Parent instance block"); }

    Parent() { System.out.println("4. Parent constructor"); }
}

class Child extends Parent {
    static { System.out.println("2. Child static block"); }
    { System.out.println("5. Child instance block"); }

    Child() {
        super();   // implicit থাকলেও এখানে লেখা হলো স্পষ্টতার জন্য
        System.out.println("6. Child constructor");
    }
}

public class Main {
    public static void main(String[] args) {
        new Child();
        System.out.println("---");
        new Child();
    }
}
```

**Output:**

```text
1. Parent static block
2. Child static block
3. Parent instance block
4. Parent constructor
5. Child instance block
6. Child constructor
---
3. Parent instance block
4. Parent constructor
5. Child instance block
6. Child constructor
```

দ্বিতীয় `new Child()`-এ static block আর চলে না, কারণ class একবারই initialize হয়।

### What are static blocks and instance initializer blocks?

| বিষয় | `static { }` block | `{ }` instance initializer block |
|---|---|---|
| কখন চলে | Class প্রথমবার initialize হওয়ার সময়, একবারই | প্রতিটি object তৈরির সময়, constructor body-এর আগে |
| কী access করতে পারে | শুধু static member | Static ও instance — দুটোই |
| Typical ব্যবহার | Static constant/lookup table তৈরি, driver load | একাধিক constructor-এ common initialization |

Instance initializer block আসলে compiler প্রতিটি constructor-এর `super(...)` call-এর ঠিক পরে copy করে বসিয়ে দেয় (যে constructor `this(...)` দিয়ে শুরু হয় তাতে নয় — নাহলে block দুবার চলত)। Field initializer (`int x = 5;`) এবং instance block source-এ যে ক্রমে লেখা, সেই ক্রমেই চলে।

### How does the order work when parent and child classes are involved?

মনে রাখার সংক্ষিপ্ত নিয়ম: **"static আগে, parent আগে; block আগে, constructor পরে।"** Class initialization সব static অংশ (parent → child) আগে শেষ করে। তারপর object creation-এ প্রতিটি level-এ "instance block/field initializer → constructor body" — শুরু হয় সবচেয়ে উপরের parent থেকে।

আরেকটি trap: `main()` যে class-এ আছে, সেই class-এর static block `main()` চলার **আগেই** execute হয়, কারণ `main()` call করতে JVM-কে আগে class-টি initialize করতে হয়।

---

## 112. What happens if an overridable method is called from a constructor?

Parent constructor-এর ভেতর থেকে একটি overridable method call করলে, dynamic dispatch-এর কারণে (দেখুন প্রশ্ন ৪৫) **child-এর overridden version** চলে — কিন্তু তখনও child-এর field initialize হয়নি, কারণ initialization order অনুযায়ী (দেখুন প্রশ্ন ১১১) parent constructor শেষ হওয়ার পরেই child-এর field initializer চলে। ফলে child-এর method তার field-গুলো **default value** (`null`, `0`, `false`) অবস্থায় দেখে।

```java
class Parent {
    Parent() {
        System.out.println("Parent constructor");
        describe();                       // ⚠️ overridable method call
    }

    void describe() {
        System.out.println("Parent describe");
    }
}

class Child extends Parent {
    private String name = "Rahim";
    private int age = 25;

    Child() {
        System.out.println("Child constructor");
    }

    @Override
    void describe() {
        System.out.println("name=" + name + ", age=" + age);
    }
}

public class Main {
    public static void main(String[] args) {
        new Child();
    }
}
```

**Output:**

```text
Parent constructor
name=null, age=0
Child constructor
```

`describe()` যদি `name.length()` call করত, তাহলে `NullPointerException` হতো — এবং stack trace দেখে বোঝা কঠিন হতো কেন একটি "initialized" field `null`।

**Advanced trap:** field যদি `private final int age = 25;` হয়, output-এ `25` আসে, `0` নয় — কারণ constant initializer-সহ `final` primitive/String field একটি *compile-time constant*, compiler সেটির value সরাসরি code-এ বসিয়ে দেয়।

### Why is this dangerous?

- Object আংশিকভাবে তৈরি (partially constructed) অবস্থায় child-এর logic চলে — child-এর invariant তখনও প্রতিষ্ঠিত হয়নি।
- Parent-এর author জানেন না ভবিষ্যতে কোন subclass কী override করবে, তাই bug-টি parent-এর code পড়ে ধরা যায় না।
- Child যদি `this` কোনো listener/registry-তে register করে, অন্য thread অসম্পূর্ণ object দেখতে পারে (**`this` escape**)।

### How can you prevent it?

- Constructor থেকে শুধু `private`, `final` বা `static` method call করুন — এগুলো override করা যায় না।
- Class নিজেই `final` হলে সমস্যা থাকে না।
- জটিল initialization দরকার হলে **static factory method** ব্যবহার করুন: আগে object সম্পূর্ণ তৈরি করুন, তারপর `init()` call করুন।

```java
class Child extends Parent {
    private Child() { }

    static Child create() {
        Child child = new Child();   // constructor সম্পূর্ণ শেষ
        child.initialize();          // এখন নিরাপদ
        return child;
    }

    private void initialize() { /* ... */ }
}
```

Joshua Bloch-এর *Effective Java*-এর নিয়ম: **"Constructors must not invoke overridable methods, directly or indirectly."**

---

## 113. What are the `this` and `super` keywords in Java?

**`this`** হলো current object-এর reference — যে object-এর ওপর method/constructor চলছে। **`super`** দিয়ে current object-এর **parent class অংশের** member বা constructor access করা হয়।

| ব্যবহার | `this` | `super` |
|---|---|---|
| Field access | `this.name` — parameter-এর সাথে নাম মিললে field বোঝাতে | `super.name` — child-এ hidden parent field access |
| Method call | `this.save()` (সাধারণত `this.` বাদ দেওয়া যায়) | `super.save()` — parent-এর version call, override এড়িয়ে |
| Constructor call | `this(...)` — একই class-এর অন্য constructor | `super(...)` — parent constructor |
| Value হিসেবে | `return this;` (method chaining), `register(this)` | ব্যবহার করা যায় না — `super` একা কোনো value নয় |

```java
class Vehicle {
    protected String type = "Vehicle";

    void start() {
        System.out.println("Vehicle starting");
    }
}

class Car extends Vehicle {
    protected String type = "Car";       // parent-এর field hide করছে

    Car() {
        this("Toyota");                  // একই class-এর অন্য constructor
    }

    Car(String brand) {
        super();                         // parent constructor
        System.out.println("Brand: " + brand);
    }

    @Override
    void start() {
        super.start();                   // parent-এর logic reuse
        System.out.println("Car starting");
    }

    void printTypes() {
        System.out.println(this.type);   // Car
        System.out.println(super.type);  // Vehicle
    }
}
```

### What are the rules for `this()` and `super()` calls?

- Constructor-এর **প্রথম statement** হতে হবে (Java 24 পর্যন্ত — exam-এ সাধারণত এই উত্তরই প্রত্যাশিত)। **Java 25** থেকে (JEP 513, *Flexible Constructor Bodies*) `this(...)`/`super(...)`-এর **আগে** এমন statement লেখা যায় যা `this` ব্যবহার করে না — যেমন argument validation। তবে call-টি এখনো constructor-এর top level-এ থাকতে হয় (`try` block-এর ভেতরে নয়) এবং একটির বেশি থাকতে পারে না।
- একই constructor-এ `this()` এবং `super()` দুটোই থাকতে পারে না।
- কোনোটিই না লিখলে compiler implicitly `super()` বসিয়ে দেয় — parent-এ no-arg constructor না থাকলে compile error (দেখুন প্রশ্ন ৪৯)।
- Constructor chain-এ cycle থাকলে (`A()` → `this(1)` → `A(int)` → `this()`) compile error: *recursive constructor invocation*।
- সাধারণ method-এর ভেতর থেকে `this()`/`super()` call করা যায় না।

### Can `this` or `super` be used in a static context?

**না।** Static method/block কোনো নির্দিষ্ট object-এর ওপর চলে না (দেখুন প্রশ্ন ৭), তাই সেখানে "current object" বলে কিছু নেই — `this` বা `super` লিখলে compile error: *non-static variable this cannot be referenced from a static context*। একই কারণে `main()`-এর ভেতরে সরাসরি instance field ব্যবহার করা যায় না; আগে object তৈরি করতে হয়।

আরেকটি common প্রশ্ন: **`super.super.method()` লেখা যায় কি?** না — Java grandparent-এর method সরাসরি call করার অনুমতি দেয় না, কারণ এতে parent class-এর encapsulation ভেঙে যেত (parent হয়তো ইচ্ছাকৃতভাবে grandparent-এর behavior override করেছে)।

---

## 114. What are the uses of the `static` keyword in Java?

`static` member কোনো object-এর নয়, **class-এর** সাথে যুক্ত। Java-তে `static` পাঁচ জায়গায় ব্যবহার হয়:

| ব্যবহার | অর্থ | উদাহরণ |
|---|---|---|
| Static variable | সব object-এর মধ্যে একটি shared copy | `static int count;` |
| Static method | Object ছাড়াই call করা যায় | `Math.max(a, b)` |
| Static block | Class load হওয়ার সময় একবার চলে | `static { ... }` (দেখুন প্রশ্ন ১১১) |
| Static nested class | Outer object ছাড়াই তৈরি করা যায় | `AbstractMap.SimpleEntry`, Builder-এর `Builder` (দেখুন প্রশ্ন ১১৫) |
| Static import | Class-এর নাম ছাড়াই static member ব্যবহার | `import static java.lang.Math.PI;` |

Top-level class `static` হতে পারে না — শুধু nested class-ই `static` হতে পারে।

### What are the rules and restrictions of static methods?

- Static method সরাসরি instance field/method access করতে পারে না, এবং `this`/`super` ব্যবহার করতে পারে না (দেখুন প্রশ্ন ১১৩)।
- Static method **override হয় না, hide হয়** (দেখুন প্রশ্ন ৪২ ও ১০২)।
- Static method `abstract` হতে পারে না — abstract মানে "subclass override করবে", কিন্তু static override-ই হয় না।
- Static method **overload** করা যায়।
- Interface-এর static method implementing class-এ inherit হয় না — শুধু `InterfaceName.method()` দিয়ে call করা যায়।

### Can you overload or override `main()`?

- **Overload: হ্যাঁ।** একাধিক `main` থাকতে পারে, কিন্তু JVM শুধু `public static void main(String[] args)` (বা `String... args`) দিয়ে program শুরু করে। বাকিগুলো সাধারণ static method। (Exam-এ এই উত্তরই প্রত্যাশিত; **Java 25** থেকে JEP 512 অনুযায়ী non-static, parameter-ছাড়া instance `main()`-ও entry point হতে পারে।)
- **Override: না।** `main()` static, তাই subclass-এ একই signature লিখলে সেটি hiding।

```java
public class App {
    public static void main(String[] args) {
        System.out.println("JVM entry point");
        main(5);                       // overloaded version নিজে call করতে হয়
    }

    static void main(int x) {
        System.out.println("Overloaded main: " + x);
    }
}
```

### What happens when a static method is called through a `null` reference?

একটি classic trick question:

```java
class Util {
    static void hello() {
        System.out.println("Hello");
    }
}

Util u = null;
u.hello();        // ✅ "Hello" print হয় — NullPointerException হয় না!
```

Static method call compile time-এ reference-এর **declared type** দিয়ে resolve হয়ে `Util.hello()`-এ পরিণত হয়; object-এর কোনো দরকারই নেই, তাই `null` dereference হয় না। (IDE এটিকে warning দেখায় — static member সবসময় class name দিয়ে access করা উচিত।)

---

## 115. What are the different types of nested classes in Java?

Java-তে একটি class-এর ভেতরে আরেকটি class define করা যায়। মোট চার ধরনের nested class আছে:

| ধরন | কোথায় declare | Outer instance দরকার? | Outer-এর কী access করতে পারে |
|---|---|---|---|
| **Static nested class** | Class body-তে, `static` সহ | না | শুধু static member (private সহ) |
| **Inner (member) class** | Class body-তে, `static` ছাড়া | হ্যাঁ | সব member (private সহ) |
| **Local class** | Method/block-এর ভেতরে | Enclosing context অনুযায়ী | Outer member + effectively final local variable |
| **Anonymous class** | Expression হিসেবে, নাম ছাড়া | Enclosing context অনুযায়ী | Local class-এর মতোই |

```java
class Outer {
    private int value = 10;
    private static int counter = 0;

    class Inner {                          // member inner class
        void show() {
            System.out.println(value);     // outer-এর private instance field
        }
    }

    static class Nested {                  // static nested class
        void show() {
            System.out.println(counter);   // শুধু static member
            // System.out.println(value);  // ❌ compile error
        }
    }

    void localExample() {
        int base = 5;                      // effectively final
        class Local {                      // local class
            int add(int x) { return base + x; }
        }
        System.out.println(new Local().add(3));   // 8
    }
}

// তৈরি করার syntax:
Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();     // outer object লাগে
Outer.Nested nested = new Outer.Nested();  // outer object লাগে না

// Anonymous class
Comparator<String> byLength = new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return Integer.compare(a.length(), b.length());
    }
};
```

### When should you use a static nested class instead of an inner class?

যখন nested class-এর outer object-এর instance data-র দরকার নেই, তখন **সবসময় static nested class** ব্যবহার করুন। কারণ inner class প্রতিটি instance-এ outer object-এর একটি hidden reference (`Outer.this`) রাখে:

- অতিরিক্ত memory লাগে।
- Inner object বেঁচে থাকলে পুরো outer object GC হতে পারে না — একটি common memory leak (দেখুন প্রশ্ন ৫৮)।

Builder pattern-এর `Builder` class (দেখুন প্রশ্ন ৮৩) এবং `AbstractMap.SimpleEntry` হলো static nested class-এর classic উদাহরণ। (`Map.Entry` nested type হলেও সেটি একটি **interface** — nested interface সবসময় implicitly static।) Inner class-এর ভেতর থেকে outer-এর shadowed field access করতে `Outer.this.value` লেখা হয়।

### Why must captured local variables be effectively final?

Local ও anonymous class (এবং lambda) enclosing method-এর local variable-এর **value copy** করে রাখে, কারণ method শেষ হলে stack-এর variable মুছে যায় কিন্তু object বেঁচে থাকতে পারে। Variable পরে বদলালে copy ও original-এর মধ্যে অমিল তৈরি হতো — তাই Java শর্ত দেয় যে captured variable **effectively final** (একবার assign হওয়ার পর আর বদলায় না) হতে হবে (দেখুন প্রশ্ন ১২৪)।

### What is the difference between an anonymous class and a lambda?

| বিষয় | Anonymous class | Lambda |
|---|---|---|
| কোথায় ব্যবহার | যেকোনো interface বা class (abstract/concrete) | শুধু **functional interface** (দেখুন প্রশ্ন ১২২) |
| Method সংখ্যা | একাধিক method override করা যায় | একটি মাত্র abstract method |
| State | নিজস্ব field রাখতে পারে | Field রাখতে পারে না |
| `this`-এর অর্থ | Anonymous class-এর নিজের object | Enclosing class-এর object |
| Compile output | আলাদা `.class` file (`Outer$1.class`) | `invokedynamic`, আলাদা class file তৈরি হয় না |

```java
class Demo {
    String name = "Demo";

    void test() {
        Runnable anonymous = new Runnable() {
            String name = "Anonymous";
            public void run() { System.out.println(this.name); }
        };
        Runnable lambda = () -> System.out.println(this.name);

        anonymous.run();   // Anonymous
        lambda.run();      // Demo
    }
}
```

---

## 116. What is the difference between `Comparable` and `Comparator`?

দুটি interface-ই object sort/compare করার জন্য, কিন্তু order-টি কোথায় define হয় সেখানে পার্থক্য:

| বিষয় | `Comparable<T>` | `Comparator<T>` |
|---|---|---|
| Package | `java.lang` | `java.util` |
| Method | `int compareTo(T other)` | `int compare(T a, T b)` |
| কোথায় implement | যে class sort হবে, তার নিজের ভেতরে | আলাদা class/lambda-তে, বাইরে |
| কয়টি order | একটি — **natural ordering** | যতগুলো ইচ্ছা |
| Class-এর source পরিবর্তন | লাগে | লাগে না (third-party class-ও sort করা যায়) |
| ব্যবহার | `Collections.sort(list)`, `TreeSet<T>` | `list.sort(cmp)`, `new TreeSet<>(cmp)` |

```java
class Employee implements Comparable<Employee> {
    private final String name;
    private final String department;
    private final int salary;

    Employee(String name, String department, int salary) {
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    String getName() { return name; }
    String getDepartment() { return department; }
    int getSalary() { return salary; }

    @Override
    public int compareTo(Employee other) {          // natural order: name অনুযায়ী
        return this.name.compareTo(other.name);
    }
}

List<Employee> employees = new ArrayList<>(List.of(
        new Employee("Karim", "IT", 50000),
        new Employee("Anika", "HR", 60000),
        new Employee("Rafi", "IT", 70000)));

Collections.sort(employees);                        // Comparable — name অনুযায়ী

employees.sort(Comparator.comparing(Employee::getSalary));   // Comparator — salary অনুযায়ী

employees.sort(Comparator.comparing(Employee::getDepartment)
        .thenComparing(Employee::getSalary, Comparator.reverseOrder()));
// department অনুযায়ী, একই department-এ বেশি salary আগে
```

### What does the return value of `compareTo()`/`compare()` mean?

- **Negative** → প্রথম object আগে আসবে
- **Zero** → দুটি সমান (ordering-এর দিক থেকে)
- **Positive** → প্রথম object পরে আসবে

Contract অনুযায়ী এটি antisymmetric ও transitive হতে হবে (`a < b` এবং `b < c` হলে `a < c`), নাহলে sort-এর সময় `IllegalArgumentException: Comparison method violates its general contract!` হতে পারে।

### Why should you avoid subtraction in `compareTo()`?

```java
// ❌ overflow হতে পারে
return this.value - other.value;
// value = Integer.MIN_VALUE, other.value = 1 হলে ফল overflow হয়ে positive হয় — ভুল order

// ✅ নিরাপদ
return Integer.compare(this.value, other.value);
```

### Why should `compareTo()` be consistent with `equals()`?

`TreeSet`/`TreeMap` duplicate চেনে `compareTo() == 0` দিয়ে, কিন্তু `HashSet` চেনে `equals()` দিয়ে। দুটি অসামঞ্জস্যপূর্ণ হলে collection ভেদে ভিন্ন ফলাফল আসে:

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("1.00");

System.out.println(a.equals(b));      // false — scale আলাদা
System.out.println(a.compareTo(b));   // 0     — মান সমান

new HashSet<>(List.of(a, b)).size();  // 2
new TreeSet<>(List.of(a, b)).size();  // 1
```

---

## 117. How do generics work with inheritance in Java?

Generics compile time-এ type safety দেয় (দেখুন প্রশ্ন ৩৭), কিন্তু inheritance-এর সাথে মিশলে কিছু নিয়ম প্রথমে অস্বাভাবিক মনে হয়। মূল নিয়ম: **Java generics invariant** — `String` যদিও `Object`-এর subtype, `List<String>` কিন্তু `List<Object>`-এর subtype নয়।

```java
List<String> strings = new ArrayList<>();
// List<Object> objects = strings;   // ❌ compile error

Object[] array = new String[2];      // ✅ array covariant, compile হয়
array[0] = 42;                       // ❌ runtime-এ ArrayStoreException
```

### Why is `List<String>` not a subtype of `List<Object>`?

যদি অনুমতি দেওয়া হতো, তাহলে type safety ভেঙে যেত:

```java
List<String> strings = new ArrayList<>();
List<Object> objects = strings;      // ধরুন এটি allowed
objects.add(42);                     // List<Object>-এ Integer যোগ করা বৈধ
String s = strings.get(0);           // কিন্তু strings-এ এখন Integer! ClassCastException
```

Array-তে Java এই ভুলটি করেছিল (array covariant), তাই array প্রতিটি store-এর সময় runtime check করে `ArrayStoreException` দেয়। Generics-এ type information runtime-এ থাকে না (erasure), তাই runtime check সম্ভব নয় — এজন্য compiler আগেই invariance দিয়ে সমস্যাটি আটকে দেয়।

### What are wildcards, and what does PECS mean?

Flexibility দরকার হলে **wildcard** ব্যবহার করা হয়:

| Wildcard | অর্থ | কী করা যায় | ভূমিকা |
|---|---|---|---|
| `List<? extends Number>` | Number বা তার যেকোনো subtype-এর list | Element **read** করা যায় (`Number` হিসেবে); `null` ছাড়া কিছু add করা যায় না | **Producer** |
| `List<? super Integer>` | Integer বা তার যেকোনো supertype-এর list | `Integer` **add** করা যায়; read করলে শুধু `Object` পাওয়া যায় | **Consumer** |
| `List<?>` | যেকোনো type-এর list | শুধু `Object` হিসেবে read | Unknown type |

**PECS = Producer Extends, Consumer Super.** Collection থেকে data নিলে (produce) `extends`, collection-এ data দিলে (consume) `super`:

```java
static double sum(List<? extends Number> numbers) {     // producer
    double total = 0;
    for (Number n : numbers) total += n.doubleValue();
    return total;
}

static void fill(List<? super Integer> target) {        // consumer
    target.add(1);
    target.add(2);
}

sum(List.of(1, 2, 3));         // List<Integer> চলবে
sum(List.of(1.5, 2.5));        // List<Double> চলবে
fill(new ArrayList<Number>()); // List<Number> চলবে
fill(new ArrayList<Object>()); // List<Object> চলবে
```

JDK-এর `Collections.copy(List<? super T> dest, List<? extends T> src)` এই নিয়মের classic উদাহরণ।

### What is a bounded type parameter?

Type parameter-কে নির্দিষ্ট type-এ সীমাবদ্ধ করা যায়, যাতে generic code সেই type-এর method ব্যবহার করতে পারে:

```java
static <T extends Comparable<T>> T max(List<T> list) {
    T best = list.get(0);
    for (T item : list) {
        if (item.compareTo(best) > 0) best = item;   // compareTo() ব্যবহার সম্ভব
    }
    return best;
}
```

একাধিক bound দিতে `&` ব্যবহার হয়: `<T extends Number & Comparable<T>>` (class bound থাকলে সেটি প্রথমে লিখতে হয়)।

### What limitations does type erasure create?

Compile-এর পর generic type information মুছে যায় — `T` তার bound-এ (bound না থাকলে `Object`-এ) রূপান্তরিত হয়। ফলে নিচের কাজগুলো **করা যায় না**:

```java
class Box<T> {
    // T value = new T();                 // ❌ runtime-এ T কী, জানা নেই
    // T[] items = new T[10];             // ❌ generic array তৈরি করা যায় না
    // static T shared;                   // ❌ static member সব Box<X>-এ shared, T নির্দিষ্ট নয়
}

Object obj = new ArrayList<String>();
// if (obj instanceof List<String>) { } // ❌ runtime-এ শুধু List আছে, String যাচাই করা অসম্ভব
if (obj instanceof List<?>) { }         // ✅ unbounded wildcard সবসময় চলে
// (Java 16+: List<String> declared variable-এর ওপর instanceof List<String> চলে, কারণ সেখানে check নিরাপদ)
// List<int> numbers;                    // ❌ primitive type argument নয়, List<Integer> লাগবে

class Processor {
    void process(List<String> list) { }
    // void process(List<Integer> list) { } // ❌ name clash: erasure-এর পর দুটোই process(List)
}
```

---

## 118. How do exceptions interact with inheritance and overriding?

Java-তে exception নিজেই একটি class hierarchy, এবং overriding-এর সময় compiler checked exception-এর জন্য বিশেষ নিয়ম enforce করে।

```mermaid
graph TD
    T[Throwable] --> E[Error]
    T --> EX[Exception]
    E --> OOM[OutOfMemoryError]
    E --> SOE[StackOverflowError]
    EX --> IO[IOException]
    EX --> SQL[SQLException]
    EX --> RT[RuntimeException]
    IO --> FNF[FileNotFoundException]
    RT --> NPE[NullPointerException]
    RT --> IAE[IllegalArgumentException]
    RT --> CCE[ClassCastException]
```

### What is the difference between checked and unchecked exceptions?

| বিষয় | Checked exception | Unchecked exception |
|---|---|---|
| Hierarchy | `Exception`-এর subclass, কিন্তু `RuntimeException` বাদে | `RuntimeException` ও `Error` এবং তাদের subclass |
| Compiler check | `catch` করতে হবে বা `throws`-এ declare করতে হবে | কোনো বাধ্যবাধকতা নেই |
| সাধারণ অর্থ | Recoverable, বাইরের অবস্থার কারণে (file নেই, network down) | Programming bug (`null`, ভুল argument, ভুল cast) |
| উদাহরণ | `IOException`, `SQLException` | `NullPointerException`, `IllegalArgumentException` |

### What exception rules apply when overriding a method?

Overriding method parent-এর contract ভাঙতে পারে না (Liskov Substitution, দেখুন প্রশ্ন ৬৫) — caller parent type-এর ভিত্তিতে যে checked exception handle করার জন্য প্রস্তুত, child তার বাইরে নতুন কিছু throw করতে পারে না:

```java
class DataReader {
    void read() throws IOException { }
}

class FileDataReader extends DataReader {
    @Override
    void read() throws FileNotFoundException { }   // ✅ narrower (subclass) checked exception
}

class SafeReader extends DataReader {
    @Override
    void read() { }                                // ✅ কোনো exception না দেওয়াও চলে
}

class RiskyReader extends DataReader {
    @Override
    void read() throws IllegalStateException { }   // ✅ unchecked — যেকোনোটি দেওয়া যায়
}

class BadReader extends DataReader {
    // @Override
    // void read() throws Exception { }           // ❌ broader checked exception
    // void read() throws SQLException { }        // ❌ নতুন, unrelated checked exception
}
```

**Constructor-এর নিয়ম উল্টো:** subclass constructor parent constructor-এর checked exception catch করতে পারে না (কারণ `super(...)` call কখনো `try` block-এর ভেতরে রাখা যায় না), তাই তাকে সেই exception (বা তার supertype) `throws`-এ declare করতে **হবে**।

### Why does the order of `catch` blocks matter?

`catch` block ওপর থেকে নিচে match হয়। Parent exception আগে ধরলে child exception-এর block কখনো পৌঁছানো যাবে না — compiler এটিকে error দেয়:

```java
try {
    readFile();
} catch (IOException e) {
    // ...
} catch (FileNotFoundException e) {   // ❌ compile error: exception already caught
    // ...
}
```

সঠিক ক্রম হলো **specific (child) আগে, general (parent) পরে**।

### What happens when `finally` contains a `return`?

```java
static int test() {
    try {
        return 1;
    } finally {
        return 2;      // ⚠️ try-এর return value override করে
    }
}
System.out.println(test());   // 2
```

`finally`-এর `return` try block-এর return value এবং এমনকি thrown exception-কেও চাপা দেয় (exception হারিয়ে যায়)। তাই `finally`-তে কখনো `return` লেখা উচিত নয় — শুধু cleanup রাখুন।

---

## 119. How are enums object-oriented in Java?

Java-র `enum` শুধু named constant-এর তালিকা নয় — এটি একটি পূর্ণ **class**, যার প্রতিটি constant ওই class-এর একটি `public static final` instance। Compiler প্রতিটি enum-কে implicitly `java.lang.Enum<E>`-এর subclass বানায়।

```java
enum Operation {
    PLUS("+") {
        int apply(int a, int b) { return a + b; }
    },
    MINUS("-") {
        int apply(int a, int b) { return a - b; }
    };

    private final String symbol;               // field

    Operation(String symbol) {                 // constructor (implicitly private)
        this.symbol = symbol;
    }

    String symbol() { return symbol; }         // method

    abstract int apply(int a, int b);          // প্রতিটি constant নিজের behavior দেয়
}

Operation op = Operation.PLUS;
System.out.println(op.apply(2, 3));            // 5
System.out.println(op.symbol());               // +
System.out.println(op.name());                 // PLUS
System.out.println(op.ordinal());              // 0
System.out.println(Operation.valueOf("MINUS").apply(5, 2)); // 3
```

এখানে প্রতিটি constant নিজের `apply()` implementation দিচ্ছে — এটি `switch` ছাড়াই polymorphism (**constant-specific method body**), Strategy pattern-এর একটি সংক্ষিপ্ত রূপ (দেখুন প্রশ্ন ৮৪)।

### What are the rules and restrictions of enums?

- Enum constructor **implicitly private** — `new Operation(...)` দিয়ে বাইরে থেকে instance তৈরি করা যায় না।
- Enum অন্য কোনো class `extend` করতে পারে না (ইতিমধ্যেই `Enum`-কে extend করে), কিন্তু **interface implement** করতে পারে।
- অন্য কোনো class একটি enum-কে extend করতে পারে না।
- Constant-গুলো অবশ্যই enum body-র প্রথমে লিখতে হয়।
- `valueOf("UNKNOWN")` দিলে `IllegalArgumentException` throw হয়।
- প্রতিটি constant একটিমাত্র instance, তাই enum compare করতে `==` নিরাপদ (এবং `null`-safe)।
- Enum-এর জন্য বিশেষ, দ্রুত collection আছে: `EnumMap`, `EnumSet`।

### Why is enum often better than integer or String constants?

```java
// ❌ int constant — type safety নেই
static final int STATUS_ACTIVE = 1;
static final int STATUS_BLOCKED = 2;
void setStatus(int status) { }
setStatus(42);                 // compile হয়, কিন্তু অর্থহীন

// ✅ enum — শুধু বৈধ value-ই দেওয়া যায়
enum Status { ACTIVE, BLOCKED }
void setStatus(Status status) { }
// setStatus(42);              // compile error
```

Enum compile-time type safety দেয়, `switch`-এ ব্যবহার করা যায়, নিজস্ব data ও behavior রাখতে পারে, এবং `toString()`/`name()` দিয়ে readable output দেয়। Enum-এর আরেকটি গুরুত্বপূর্ণ ব্যবহার হলো thread-safe singleton (দেখুন প্রশ্ন ১২০)।

---

## 120. How do you implement a thread-safe Singleton in Java?

প্রশ্ন ৮১-এ দেখানো eager singleton (`static final INSTANCE = new ...`) thread-safe, কারণ JVM class initialization নিজেই synchronized। কিন্তু instance তৈরি ব্যয়বহুল হলে **lazy** initialization চাওয়া হয়, এবং তখন সাবধান না হলে একাধিক thread দুটি instance তৈরি করে ফেলতে পারে:

```java
// ❌ thread-safe নয়
class Config {
    private static Config instance;
    private Config() { }

    static Config getInstance() {
        if (instance == null) {          // দুটি thread একসাথে null দেখতে পারে
            instance = new Config();     // → দুটি instance তৈরি
        }
        return instance;
    }
}
```

### What are the common thread-safe implementations?

**1. Synchronized method** — সহজ, কিন্তু প্রতিটি call-এ lock লাগে (instance তৈরির পরেও):

```java
static synchronized Config getInstance() {
    if (instance == null) instance = new Config();
    return instance;
}
```

**2. Double-checked locking (DCL)** — শুধু প্রথমবার lock নেয়:

```java
final class Config {
    private static volatile Config instance;   // volatile বাধ্যতামূলক

    private Config() { }

    static Config getInstance() {
        if (instance == null) {                 // 1st check — lock ছাড়া
            synchronized (Config.class) {
                if (instance == null) {         // 2nd check — lock-এর ভেতরে
                    instance = new Config();
                }
            }
        }
        return instance;
    }
}
```

**3. Initialization-on-demand holder (Bill Pugh)** — lock ছাড়াই lazy ও thread-safe:

```java
final class Config {
    private Config() { }

    private static class Holder {
        static final Config INSTANCE = new Config();   // Holder প্রথম ব্যবহারের সময়ই load হয়
    }

    static Config getInstance() {
        return Holder.INSTANCE;
    }
}
```

**4. Enum singleton** — *Effective Java*-এর মতে সবচেয়ে ভালো পদ্ধতি:

```java
enum Config {
    INSTANCE;

    void load() { /* ... */ }
}

Config.INSTANCE.load();
```

### Why is `volatile` required in double-checked locking?

`instance = new Config();` একটি atomic কাজ নয় — এটি তিন ধাপে হয়: (১) memory allocate, (২) constructor চালানো, (৩) reference-টি `instance`-এ assign। JIT/CPU ধাপ ২ ও ৩-এর ক্রম **reorder** করতে পারে। তখন একটি thread `instance`-কে non-null দেখে lock ছাড়াই (১ম check) সেটি return করে, কিন্তু object-এর constructor তখনও শেষ হয়নি — **partially constructed object** ব্যবহার হয়। `volatile` এই reordering নিষিদ্ধ করে এবং happens-before guarantee দেয়, ফলে অন্য thread সম্পূর্ণ তৈরি object-টিই দেখে।

### How can a Singleton be broken, and how do you prevent it?

| আক্রমণ | কীভাবে ভাঙে | প্রতিরোধ |
|---|---|---|
| **Reflection** | `getDeclaredConstructor().setAccessible(true)` দিয়ে private constructor call | Constructor-এ instance আগে থেকে থাকলে exception throw; অথবা enum ব্যবহার |
| **Serialization** | Deserialize করলে নতুন object তৈরি হয় | `readResolve()` method দিয়ে existing instance ফেরত দেওয়া |
| **Cloning** | `clone()` call করলে copy তৈরি হয় | `Cloneable` implement না করা, বা `clone()`-এ exception throw |

```java
final class Config implements Serializable {
    private static volatile Config instance;

    private Config() {
        if (instance != null) {
            throw new IllegalStateException("Use getInstance()");   // reflection guard
        }
    }

    // getInstance() — DCL version যেমন উপরে

    private Object readResolve() {
        return getInstance();                                       // serialization guard
    }
}
```

লক্ষ্য করুন, এই reflection guard শুধু instance আগে তৈরি হয়ে থাকলে কাজ করে — lazy singleton-এ `getInstance()`-এর আগেই reflection call হলে guard পার হয়ে যায়; তাই এটি নির্ভরযোগ্য শুধু eager singleton বা enum-এ।

**Enum singleton এই তিনটির বিরুদ্ধেই স্বয়ংক্রিয়ভাবে সুরক্ষিত** — JVM reflection দিয়ে enum instance তৈরি করতে দেয় না (`IllegalArgumentException: Cannot reflectively create enum objects`), enum-এর serialization নিজেই একই constant ফেরত দেয়, এবং enum `clone()` সমর্থন করে না। তবে মনে রাখতে হবে, singleton-এর design-সংক্রান্ত সমস্যাগুলো (hidden dependency, testing কঠিন — দেখুন প্রশ্ন ৮১) এতে দূর হয় না।

---

## 121. What are records and sealed classes in modern Java?

Java 16 থেকে **record** এবং Java 17 থেকে **sealed class** — দুটি feature-ই OOP modeling-কে আরও সংক্ষিপ্ত ও নিরাপদ করে। Java 21-এর **pattern matching for switch** এদের সাথে মিলে শক্তিশালী হয়ে ওঠে।

### What is a record, and what does the compiler generate?

**Record** হলো immutable data carrier-এর জন্য একটি বিশেষ ধরনের class। এক লাইনে declare করলে compiler নিজেই তৈরি করে দেয়:

- প্রতিটি component-এর জন্য `private final` field
- **Canonical constructor** (সব component নিয়ে)
- প্রতিটি component-এর **accessor** — `x()`, `getX()` নয়
- `equals()`, `hashCode()`, `toString()` — সব component-এর ভিত্তিতে

```java
record Point(int x, int y) {
    Point {                                    // compact canonical constructor — validation
        if (x < 0 || y < 0) {
            throw new IllegalArgumentException("Coordinates must be non-negative");
        }
    }

    double distanceFromOrigin() {              // নিজস্ব method যোগ করা যায়
        return Math.sqrt(x * x + y * y);
    }

    static Point origin() {                    // static factory method যোগ করা যায়
        return new Point(0, 0);
    }
}

Point p = new Point(3, 4);
System.out.println(p.x());                     // 3
System.out.println(p);                         // Point[x=3, y=4]
System.out.println(p.equals(new Point(3, 4))); // true
```

**Record-এর নিয়ম:**

- Record implicitly `final` এবং `java.lang.Record`-কে extend করে — অন্য class extend করতে পারে না, কিন্তু interface implement করতে পারে।
- Component ছাড়া অন্য কোনো **instance field** declare করা যায় না (static field যায়)।
- Immutability **shallow** — component একটি mutable `List` হলে তার ভেতরের element বদলানো যায়। সমাধান: compact constructor-এ `items = List.copyOf(items);`।

Record value object (দেখুন প্রশ্ন ৭৩) এবং DTO-র জন্য আদর্শ, কিন্তু identity-ভিত্তিক entity-র জন্য নয়।

### What is a sealed class, and why is it useful?

**Sealed** class/interface নির্দিষ্ট করে দেয় **ঠিক কোন কোন class** তাকে extend/implement করতে পারবে। এটি `final` (কেউ extend করতে পারবে না) এবং সাধারণ class (যে কেউ extend করতে পারবে)-এর মাঝামাঝি একটি অবস্থান।

```java
sealed interface Shape permits Circle, Rectangle, Square { }

record Circle(double radius) implements Shape { }          // record implicitly final
record Rectangle(double width, double height) implements Shape { }

non-sealed class Square implements Shape {                 // এখান থেকে hierarchy আবার open
    private final double side;
    Square(double side) { this.side = side; }
    double side() { return side; }
}
```

প্রতিটি permitted subclass-কে অবশ্যই নিচের একটি হতে হবে:

| Modifier | অর্থ |
|---|---|
| `final` | আর কেউ extend করতে পারবে না |
| `sealed` | আবার নির্দিষ্ট কিছু subclass-কে permit করে |
| `non-sealed` | যে কেউ extend করতে পারবে (hierarchy আবার খুলে দেয়) |

Permitted subclass-গুলোকে একই module-এ (unnamed module হলে একই package-এ) থাকতে হয়। Sealed hierarchy domain model-কে স্পষ্ট করে ("একটি payment শুধু Card, Bank বা Wallet হতে পারে") এবং বাইরের কেউ অপ্রত্যাশিত subtype যোগ করে invariant ভাঙতে পারে না।

### How does pattern matching work with records and sealed types?

Sealed hierarchy-র সব subtype compiler জানে, তাই Java 21-এর `switch` **exhaustive** কিনা যাচাই করতে পারে — `default` লাগে না:

```java
static double area(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Rectangle(double w, double h) -> w * h;        // record pattern — destructuring
        case Square s -> s.side() * s.side();
    };   // নতুন Shape যোগ করলে এই switch compile error দেবে
}
```

Java 16+ এর `instanceof` pattern-ও একই ধারণা ব্যবহার করে (দেখুন প্রশ্ন ১০৬): `if (shape instanceof Circle c) { ... }`।

**Design insight:** এটি polymorphism-এর (দেখুন প্রশ্ন ৩৫) একটি বিকল্প পথ। Polymorphism-এ নতুন **type** যোগ করা সহজ (শুধু নতুন class), কিন্তু নতুন **operation** যোগ করতে সব class বদলাতে হয়। Sealed + pattern matching-এ উল্টো: নতুন operation (নতুন `switch` function) যোগ করা সহজ, আর নতুন type যোগ করলে compiler প্রতিটি অসম্পূর্ণ `switch` দেখিয়ে দেয়। Type-এর সেট স্থির ও জানা থাকলে sealed hierarchy ভালো; type বাড়তে থাকলে polymorphism ভালো।

---

## 122. What are marker interfaces and functional interfaces?

### What is a marker interface?

**Marker interface** হলো এমন একটি interface যার **কোনো method নেই** — এটি শুধু একটি class-কে "চিহ্নিত" (tag) করে, যাতে JVM বা অন্য code সেই class-এর জন্য বিশেষ আচরণ করে।

| Marker interface | কী নির্দেশ করে |
|---|---|
| `Serializable` | Object byte stream-এ রূপান্তর (serialize) করা যাবে |
| `Cloneable` | `Object.clone()` এই class-এর জন্য কাজ করবে (দেখুন প্রশ্ন ১২৭) |
| `RandomAccess` | List-টি index দিয়ে দ্রুত (O(1)) access সমর্থন করে, যেমন `ArrayList` |

```java
class User implements Serializable {   // কোনো method implement করতে হয় না
    private String name;
}

// ObjectOutputStream ভেতরে এমন check করে:
// if (!(obj instanceof Serializable)) throw new NotSerializableException(...);
```

### Why are marker interfaces still used when annotations exist?

Annotation (`@Entity`, `@Deprecated`) দিয়েও class চিহ্নিত করা যায়, এবং নতুন framework সাধারণত annotation-ই ব্যবহার করে। তবে marker interface-এর একটি বড় সুবিধা আছে: এটি একটি **type** তৈরি করে, তাই compiler সেটি যাচাই করতে পারে:

```java
void save(Serializable data) { }   // compile time-এই নিশ্চিত: শুধু Serializable object পাস করা যাবে
```

Annotation দিয়ে এই check শুধু runtime-এ reflection দিয়ে করা যায়। **নিয়ম:** "এই object-কে একটি নির্দিষ্ট type হিসেবে method-এ পাস করা হবে" — এমন হলে marker interface; শুধু metadata দরকার হলে annotation।

### What is a functional interface?

**Functional interface** হলো এমন interface যার **ঠিক একটি abstract method** আছে। Lambda expression ও method reference শুধু functional interface-এর জায়গাতেই ব্যবহার করা যায়।

- `default` ও `static` method গণনায় ধরা হয় না।
- `Object` class-এর public method (যেমন `equals`) abstract হিসেবে declare করলেও গণনায় ধরা হয় না — তাই `Comparator`-এ `equals()` declare থাকা সত্ত্বেও এটি functional interface।
- `@FunctionalInterface` annotation বাধ্যতামূলক নয়, কিন্তু দিলে compiler নিশ্চিত করে যে interface-এ ঠিক একটি abstract method আছে।

```java
@FunctionalInterface
interface DiscountRule {
    double apply(double price);                    // একমাত্র abstract method

    default DiscountRule andThen(DiscountRule next) {   // default — গণনায় নেই
        return price -> next.apply(apply(price));
    }
}

DiscountRule tenPercent = price -> price * 0.9;
DiscountRule minus50 = price -> price - 50;
System.out.println(tenPercent.andThen(minus50).apply(1000));   // 850.0
```

### What are the common built-in functional interfaces?

| Interface | Method | কাজ | উদাহরণ |
|---|---|---|---|
| `Runnable` | `void run()` | কিছু নেয় না, কিছু দেয় না | Thread task |
| `Supplier<T>` | `T get()` | কিছু নেয় না, value দেয় | `() -> new ArrayList<>()` |
| `Consumer<T>` | `void accept(T t)` | value নেয়, কিছু দেয় না | `s -> System.out.println(s)` |
| `Function<T,R>` | `R apply(T t)` | T থেকে R বানায় | `s -> s.length()` |
| `Predicate<T>` | `boolean test(T t)` | শর্ত যাচাই | `s -> s.isEmpty()` |
| `Comparator<T>` | `int compare(T a, T b)` | দুটি object তুলনা | দেখুন প্রশ্ন ১১৬ |

---

## 123. Where are objects, references, and static variables stored in Java memory?

JVM runtime memory-কে কয়েকটি এলাকায় ভাগ করে। OOP-এর দৃষ্টিতে সবচেয়ে গুরুত্বপূর্ণ তিনটি:

| এলাকা | কী থাকে | কার জন্য | Lifetime |
|---|---|---|---|
| **Stack** (প্রতি thread-এ আলাদা) | Method call frame: local primitive variable, local reference variable, parameter | শুধু সেই thread | Method শেষ হলে frame মুছে যায় |
| **Heap** (সব thread-এ shared) | সব object ও array, তাদের instance field; String pool; static variable (JDK 7+, class-এর `Class` object-এর সাথে) | সব thread | GC unreachable object মুছে দেয় |
| **Metaspace** (Java 8+, native memory) | Class metadata: method code, class structure, constant pool | সব thread | Class unload হওয়া পর্যন্ত |

```java
class Student {
    static int count = 0;      // heap (Student-এর Class object-এর সাথে)
    String name;               // heap (object-এর ভেতরে)
    int age;                   // heap (object-এর ভেতরে, primitive হলেও)

    Student(String name, int age) {
        this.name = name;
        this.age = age;
        count++;
    }
}

public class Main {
    public static void main(String[] args) {
        int x = 5;                               // stack (local primitive)
        Student s = new Student("Rahim", 20);    // s → stack, Student object → heap
    }
}
```

```mermaid
graph LR
    subgraph "Stack (main thread)"
        X["x = 5"]
        S["s (reference)"]
    end
    subgraph "Heap"
        OBJ["Student object<br/>age = 20<br/>name → ..."]
        STR["String: Rahim<br/>(string pool)"]
        CNT["static count = 1"]
    end
    subgraph "Metaspace"
        META["Student class metadata<br/>(methods, structure)"]
    end
    S --> OBJ
    OBJ --> STR
```

একটি common ভুল ধারণা: "primitive সবসময় stack-এ থাকে।" **না** — local primitive variable stack-এ থাকে, কিন্তু object-এর field হিসেবে থাকা primitive (`age`) object-এর সাথে heap-এ থাকে।

### What errors relate to stack and heap?

- **`StackOverflowError`** — stack frame শেষ হয়ে গেলে, সাধারণত base case ছাড়া infinite recursion-এ।
- **`OutOfMemoryError: Java heap space`** — heap-এ আর জায়গা নেই, সাধারণত memory leak বা খুব বড় data-র কারণে (দেখুন প্রশ্ন ৫৮)।
- **`OutOfMemoryError: Metaspace`** — অনেক বেশি class load হলে (যেমন dynamic proxy/class generation-এ leak)।

### Why does this matter for thread safety?

প্রতিটি thread-এর stack আলাদা, তাই **local variable স্বভাবতই thread-safe**। কিন্তু heap shared — দুটি thread-এর local reference যদি একই heap object নির্দেশ করে, তাহলে সেই object-এর mutable state-এ race condition হতে পারে। এই কারণেই immutable object (দেখুন প্রশ্ন ১৫) multithreaded code-এ এত উপযোগী।

(Advanced note: JIT compiler-এর **escape analysis** যদি প্রমাণ করে কোনো object method-এর বাইরে যায় না, তাহলে সেটি heap-এ allocate না করে optimize করতে পারে — কিন্তু conceptual model হিসেবে "object heap-এ থাকে" ধরে নেওয়াই সঠিক।)

---

## 124. What does `final` mean for variables, references, and parameters?

`final` class ও method নিয়ে প্রশ্ন ৩২-এ আলোচনা হয়েছে। Variable-এর ক্ষেত্রে `final` মানে: **variable-টি একবারই assign করা যায়।** এখানেই সবচেয়ে বড় ভুল বোঝাবুঝি হয় — `final` **reference**-কে আটকায়, **object**-কে নয়।

```java
final int limit = 10;
// limit = 20;                       // ❌ compile error

final List<String> names = new ArrayList<>();
names.add("Rahim");                  // ✅ object mutate করা যায়
names.clear();                       // ✅
// names = new ArrayList<>();        // ❌ reference reassign করা যায় না

final int[] scores = {1, 2, 3};
scores[0] = 99;                      // ✅ array-এর element বদলানো যায়
```

### What is the difference between `final` and immutable?

| বিষয় | `final` variable | Immutable object |
|---|---|---|
| কী আটকায় | Variable-কে অন্য object/value-তে reassign | Object-এর state পরিবর্তন |
| প্রয়োগ | Variable/field-এর ওপর | Class design-এর ওপর (দেখুন প্রশ্ন ১০৫) |
| উদাহরণ | `final List<String> list` — list-এ add করা যায় | `List.of("a")` — add করলে `UnsupportedOperationException` |

সত্যিকারের অপরিবর্তনীয় data চাইলে **`final` reference + immutable object** — দুটোই দরকার।

### What is a blank final variable?

যে `final` field declaration-এর সময় initialize করা হয়নি, তাকে **blank final** বলে। Compiler নিশ্চিত করে যে এটি ঠিক একবার assign হবে:

```java
class User {
    private final String id;            // blank final instance field
    private static final Map<String, String> CONFIG;   // blank final static field

    static {
        CONFIG = Map.of("env", "prod"); // static blank final → static block-এ assign
    }

    User(String id) {
        this.id = id;                   // প্রতিটি constructor path-এ ঠিক একবার assign
    }

    User() {
        this("guest");                  // this() দিয়ে delegate করলেও চলে
    }
}
```

কোনো constructor-এ assign করতে ভুলে গেলে compile error: *variable id might not have been initialized*।

### What is "effectively final"?

যে local variable `final` লেখা না থাকলেও initialize হওয়ার পর আর কখনো বদলায় না, সেটি **effectively final**। Lambda, anonymous class এবং local class শুধু final বা effectively final local variable capture করতে পারে (দেখুন প্রশ্ন ১১৫):

```java
int base = 10;                             // effectively final
Function<Integer, Integer> add = n -> n + base;   // ✅

int counter = 0;
// Runnable r = () -> counter++;           // ❌ counter বদলাচ্ছে — effectively final নয়
```

Method parameter-কেও `final` করা যায় (`void process(final Order order)`), যাতে method-এর ভেতরে ভুলবশত parameter reassign না হয়।

---

## 125. What are common tricky overloading and overriding output questions in Java?

Java exam-এ সবচেয়ে বেশি আসে "এই code-এর output কী?" অথবা "এটি compile হবে কি?" ধরনের প্রশ্ন। এগুলো সমাধানের মূল নিয়ম দুটি:

1. **Overloading** compile time-এ resolve হয় — argument-এর **declared (static) type** দেখে (দেখুন প্রশ্ন ৩৯)।
2. **Overriding** runtime-এ resolve হয় — object-এর **actual type** দেখে (দেখুন প্রশ্ন ৪৫)।

### Which overloaded method is chosen in tricky cases?

```java
class Demo {
    static void m(Object o)  { System.out.println("Object"); }
    static void m(String s)  { System.out.println("String"); }

    public static void main(String[] args) {
        m(null);              // String — সবচেয়ে specific type বেছে নেওয়া হয়

        Object x = "hello";
        m(x);                 // Object — declared type Object, actual type দেখা হয় না!
    }
}
```

```java
static void m(String s)  { }
static void m(Integer i) { }

m(null);   // ❌ compile error: ambiguous — String ও Integer-এর কোনোটি অপরটির subtype নয়
```

```java
static void m(long x)    { System.out.println("long"); }
static void m(Integer x) { System.out.println("Integer"); }
static void m(int... x)  { System.out.println("varargs"); }

m(5);   // long — widening, boxing-এর চেয়ে আগে বিবেচিত হয়
```

```java
static void m(Integer x) { System.out.println("Integer"); }
static void m(int... x)  { System.out.println("varargs"); }

m(5);   // Integer — boxing, varargs-এর চেয়ে আগে
```

```java
static void m(Object o) { System.out.println("Object"); }
static void m(long x)   { System.out.println("long"); }

m(5);   // long — Object পেতে boxing লাগত; widening আগে
```

```java
static void m(Long x) { }

m(5);   // ❌ compile error — int → Long সম্ভব নয় (boxing হয় Integer-এ, আর Integer ও Long সম্পর্কহীন)
```

```java
static void m(int x)       { System.out.println("int"); }
static void m(Character c) { System.out.println("Character"); }

m('a'); // int — char → int widening, boxing-এর আগে
```

| Priority | কী অনুমতি দেওয়া হয় |
|---|---|
| ১ম | Exact match বা widening (subtype, primitive widening) — boxing/varargs ছাড়া |
| ২য় | Boxing/unboxing |
| ৩য় | Varargs |

একই phase-এ একাধিক method মিললে **most specific** method বেছে নেওয়া হয়; most specific নির্ধারণ করা না গেলে compile error (ambiguous)।

### What happens when overloading and overriding are mixed?

```java
class A {
    void show(Object o) { System.out.println("A.show(Object)"); }
}

class B extends A {
    void show(String s) { System.out.println("B.show(String)"); }   // overload, override নয়!
}

A ref = new B();
ref.show("hi");   // A.show(Object)

B b = new B();
b.show("hi");     // B.show(String)
```

`ref`-এর declared type `A`, আর `A`-তে শুধু `show(Object)` আছে — তাই compile time-এই `show(Object)` signature নির্বাচিত হয়। Runtime-এ JVM দেখে `B` কি `show(Object)` override করেছে — করেনি, তাই `A`-এর version চলে। `@Override` annotation দিলে এই ভুল compile time-এই ধরা পড়ত।

### What do private methods and fields do in tricky inheritance code?

```java
class A {
    int x = 10;
    private void greet() { System.out.println("A.greet"); }
    void call()         { greet(); }
    int getX()          { return x; }
}

class B extends A {
    int x = 20;
    void greet()        { System.out.println("B.greet"); }   // A.greet() override নয় — নতুন method
    @Override int getX() { return x; }
}

A ref = new B();
ref.call();                    // A.greet — private method dynamic dispatch হয় না
System.out.println(ref.x);     // 10 — field static type অনুযায়ী
System.out.println(ref.getX());// 20 — overridden method actual type অনুযায়ী
```

### Which combinations cause compile errors?

```java
class A {
    static void s() { }
    void i() { }
    protected void p() { }
    void e() throws java.io.IOException { }
}

class B extends A {
    // void s() { }                 // ❌ instance method static method-কে override করতে পারে না
    // static void i() { }          // ❌ static method instance method-কে hide করতে পারে না
    // void p() { }                 // ❌ protected → default: access narrowing
    // void e() throws Exception { } // ❌ broader checked exception (দেখুন প্রশ্ন ১১৮)
    // int i() { return 0; }        // ❌ একই signature, incompatible return type
}
```

### What is the `protected` access trap across packages?

```java
package shop;
public class Product {
    protected double price = 100;
}

package sale;
import shop.Product;

class DiscountProduct extends Product {
    void test(Product other, DiscountProduct same) {
        System.out.println(price);         // ✅ নিজের inherited member
        System.out.println(same.price);    // ✅ subclass type-এর reference দিয়ে
        // System.out.println(other.price); // ❌ compile error — অন্য package-এ parent-type reference দিয়ে নয়
    }
}
```

অন্য package-এর subclass `protected` member access করতে পারে শুধু **নিজের (বা নিজের subclass-এর) object-এর মাধ্যমে** — যেকোনো parent-type object-এর মাধ্যমে নয়। প্রশ্ন ১৩-এর table-এ "Subclass (different package) ✅" এর সূক্ষ্ম অর্থ এটাই।

---

## 126. What are the illegal modifier combinations in Java OOP?

MCQ ও "compile হবে কি?" প্রশ্নে এই combination-গুলো প্রায়ই আসে। প্রতিটির পেছনের যুক্তি বুঝলে মুখস্থ করতে হয় না।

### Which method modifier combinations are illegal?

| Combination | কেন অবৈধ |
|---|---|
| `abstract` + `final` | abstract মানে "override করতে হবে", final মানে "override করা যাবে না" — পরস্পরবিরোধী |
| `abstract` + `static` | Static method override হয় না (hide হয়), তাই abstract static method implement করার উপায় নেই |
| `abstract` + `private` | Private method subclass দেখতে পায় না, তাই implement করতে পারবে না |
| `abstract` + `synchronized` | Synchronization implementation-এর বিষয়, কিন্তু abstract method-এর implementation নেই |
| `abstract` + `native` | Native মানে implementation অন্য ভাষায় আছে; abstract মানে implementation নেই |

`private final`, `static final` method বৈধ (যদিও `private` method-এ `final` লেখা অপ্রয়োজনীয়, কারণ private method এমনিতেই override হয় না)।

### Which class-level modifiers are allowed?

| Class ধরন | বৈধ modifier | অবৈধ |
|---|---|---|
| Top-level class | `public`, default (কিছু না), `abstract`, `final`, `sealed`, `non-sealed`, `strictfp` | `private`, `protected`, `static` |
| Nested class | উপরের সব + `private`, `protected`, `static` | — |
| যেকোনো class | — | `abstract` + `final` একসাথে |

একটি `.java` file-এ সর্বোচ্চ **একটি** `public` top-level class থাকতে পারে, এবং file-এর নাম সেই class-এর নামের সাথে মিলতে হবে।

### What are the rules for constructors and interface members?

**Constructor:**
- বৈধ: `public`, `protected`, default, `private` (Singleton/factory-তে)।
- অবৈধ: `static`, `final`, `abstract`, `synchronized` — constructor inherit/override হয় না এবং প্রতিটি object-এর জন্য চলে, তাই এগুলোর কোনো অর্থ নেই।
- Constructor-এর কোনো return type থাকে না; `void Student() {}` লিখলে সেটি constructor নয়, একটি সাধারণ method (compile হয় — এটিও একটি trap)।

**Interface:**
- Field implicitly `public static final` — `private` বা non-final field রাখা যায় না।
- Abstract method implicitly `public abstract`।
- Method `protected` বা `final` হতে পারে না।
- `private` method (Java 9+) অবশ্যই body-সহ হতে হবে, এবং `default` এর সাথে মেলানো যায় না।
- Interface নিজে `final` হতে পারে না (তাহলে কেউ implement করতে পারত না)।

**Local variable:** শুধু `final` modifier ব্যবহার করা যায় — `public`, `private`, `static` লিখলে compile error।

### What surprising combinations are actually legal?

- Abstract class-এ `main()` method থাকতে পারে এবং সেটি run করা যায়।
- Abstract class-এ constructor, `final` method ও `static` method থাকতে পারে (দেখুন প্রশ্ন ১৮)।
- Abstract class একটি interface implement করে তার কোনো method implement না করেও থাকতে পারে — দায়িত্ব প্রথম concrete subclass-এর।
- Interface-এ `main()` (static method হিসেবে) থাকতে পারে।
- একটি class-এর নাম ও method-এর নাম একই হতে পারে (return type থাকলে সেটি method)।

---

## 127. How does `clone()` work, and why is a copy constructor often preferred?

`Object` class-এ একটি `protected native Object clone()` method আছে, যা object-এর একটি **field-by-field shallow copy** তৈরি করে (দেখুন প্রশ্ন ৫৪)। কিন্তু এটি কাজ করার জন্য কয়েকটি শর্ত আছে।

```java
class Address implements Cloneable {        // 1. Cloneable implement করতে হবে
    String city;

    Address(String city) { this.city = city; }

    @Override
    public Address clone() {                // 2. public করে override, covariant return type
        try {
            return (Address) super.clone(); // 3. Object.clone() call
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);    // Cloneable implement করা আছে, তাই কখনো ঘটবে না
        }
    }
}
```

### How does `Cloneable` change the behavior of `Object.clone()`?

- `Cloneable` একটি marker interface (দেখুন প্রশ্ন ১২২) — এতে `clone()` method **নেই**।
- `Object.clone()` ভেতরে check করে object-টি `Cloneable` কিনা; না হলে `CloneNotSupportedException` throw করে।
- `Object.clone()` `protected`, তাই বাইরে থেকে call করাতে হলে subclass-এ `public` করে override করতে হয়।
- Clone করার সময় **কোনো constructor call হয় না** — JVM সরাসরি memory copy করে। ফলে constructor-এর validation বা counter (যেমন `count++`) চলে না।

### What are the problems with `clone()`?

1. **Default shallow copy** — mutable reference field shared থেকে যায়; deep copy নিজে লিখতে হয় (দেখুন প্রশ্ন ৫৪)।
2. **`final` field-এর সাথে বিরোধ** — deep copy করতে `super.clone()`-এর পর field reassign করতে হয়, কিন্তু `final` field reassign করা যায় না।
3. **Checked exception** — `CloneNotSupportedException` handle করতে হয়, যা প্রায় কখনো ঘটে না।
4. **Constructor bypass** — invariant ও initialization logic এড়িয়ে যায়।
5. **Design ত্রুটি** — `Cloneable`-এ `clone()` না থাকায় `Cloneable` type-এর variable দিয়ে `clone()` call করা যায় না।

### How does cloning work for arrays?

Array-এর `clone()` public এবং cast ছাড়াই সঠিক type ফেরত দেয়, কিন্তু এটিও **shallow**:

```java
int[] a = {1, 2, 3};
int[] b = a.clone();
b[0] = 99;
System.out.println(a[0]);       // 1 — primitive array, আলাদা copy

int[][] grid = {{1, 2}, {3, 4}};
int[][] copy = grid.clone();
copy[0][0] = 99;
System.out.println(grid[0][0]); // 99 — inner array shared!
```

### Why are copy constructors usually preferred?

```java
class Person {
    private final String name;
    private final Address address;

    Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    Person(Person other) {                           // copy constructor
        this(other.name, new Address(other.address.city));   // deep copy, final field-ও কাজ করে
    }

    static Person copyOf(Person other) {             // copy factory — বিকল্প
        return new Person(other);
    }
}
```

| বিষয় | `clone()` | Copy constructor / factory |
|---|---|---|
| `final` field | Deep copy-তে সমস্যা | স্বাভাবিকভাবে কাজ করে |
| Constructor logic | Bypass হয় | চলে — validation বজায় থাকে |
| Checked exception | `CloneNotSupportedException` | নেই |
| Marker interface দরকার | হ্যাঁ (`Cloneable`) | না |
| ভিন্ন type-এ copy | সম্ভব নয় | সম্ভব (যেমন `new ArrayList<>(anySet)`) |

*Effective Java*-এর পরামর্শ: নতুন class-এ `Cloneable` এড়িয়ে **copy constructor বা copy factory** ব্যবহার করুন; array copy করার ক্ষেত্রে `clone()` ঠিক আছে।

---
