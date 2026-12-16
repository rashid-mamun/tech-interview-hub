---
sidebar_position: 9
title: 'C++ OOP'
---


## 128. What is a virtual function in C++?

**Virtual function** হলো C++-এর একটি member function, যাকে base class-এ `virtual` keyword দিয়ে declare করা হয়, এবং derived class-এ override করা যায়। যখন একটি virtual function-কে base class pointer বা reference-এর মাধ্যমে call করা হয়, তখন actual object-এর type অনুযায়ী সঠিক (derived class-এর) function call হয় — compile-time-এ নয়, বরং **runtime**-এ এই সিদ্ধান্ত নেওয়া হয়।

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void makeSound() {
        cout << "Animal কিছু একটা শব্দ করছে..." << endl;
    }
};

class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Dog বলছে: Bark!" << endl;
    }
};

class Cat : public Animal {
public:
    void makeSound() override {
        cout << "Cat বলছে: Meow!" << endl;
    }
};

int main() {
    Animal* animals[2];
    animals[0] = new Dog();
    animals[1] = new Cat();

    for (Animal* a : animals) {
        a->makeSound(); // runtime-এ সঠিক derived class-এর function call হয়
    }

    delete animals[0];
    delete animals[1];
    return 0;
}
```

**Output:**
```text
Dog বলছে: Bark!
Cat বলছে: Meow!
```

### Why is the `virtual` keyword used?

`virtual` keyword ব্যবহার করা হয় compiler-কে বলার জন্য যে, এই function-এর জন্য **dynamic dispatch (late binding)** ব্যবহার করতে হবে, static binding নয়। যদি `virtual` keyword না থাকতো, তাহলে C++ default-ভাবে **static binding** ব্যবহার করতো — অর্থাৎ, pointer-এর **declared type** (static type) অনুযায়ী function call হতো, actual object-এর type (dynamic type) অনুযায়ী নয়।

```cpp
class Animal {
public:
    void makeSound() { // virtual নেই
        cout << "Animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void makeSound() {
        cout << "Bark!" << endl;
    }
};

Animal* a = new Dog();
a->makeSound(); // যদি virtual না থাকে, এটি "Animal sound" প্রিন্ট করবে, "Bark!" নয় — ভুল/অপ্রত্যাশিত behavior!
```

`virtual` keyword ছাড়া, polymorphism কাজ করে না — base class pointer দিয়ে derived class-এর overridden method call করলে base class-এর version-ই execute হবে, যা প্রায়ই প্রোগ্রামারের প্রত্যাশার বিপরীত।

### How does it enable runtime polymorphism?

`virtual` function runtime polymorphism সম্ভব করে **vtable (virtual table)** নামক একটি mechanism-এর মাধ্যমে। এভাবে কাজ করে:

1. যখন একটি class-এ কমপক্ষে একটি `virtual` function থাকে, compiler সেই class-এর জন্য একটি **vtable** তৈরি করে — এটি একটি array, যেখানে সেই class-এর সব virtual function-এর actual address (pointer) থাকে।
2. প্রতিটি object-এ একটি hidden pointer (**vptr**) থাকে, যা তার class-এর সংশ্লিষ্ট vtable-কে point করে।
3. যখন base class pointer/reference দিয়ে virtual function call করা হয়, compiler সরাসরি function address ব্যবহার না করে, object-এর `vptr` অনুসরণ করে সঠিক vtable-এ গিয়ে, সেখান থেকে সঠিক (derived class-এর) function address খুঁজে বের করে call করে — এটাই **dynamic dispatch**।

```mermaid
graph TD
    subgraph "Dog Object"
        vptr1[vptr] --> VT1[Dog's vtable]
    end
    VT1 --> DogFunc["makeSound() → Dog::makeSound"]

    subgraph "Cat Object"
        vptr2[vptr] --> VT2[Cat's vtable]
    end
    VT2 --> CatFunc["makeSound() → Cat::makeSound"]

    Caller[Animal* a] -.runtime lookup via vptr.-> vptr1
    Caller -.runtime lookup via vptr.-> vptr2
```

এই কারণেই, যদিও `Dog` এবং `Cat` উভয়ই `Animal*` type pointer-এ store করা, তাদের `makeSound()` call করলে প্রতিটি object তার নিজস্ব vtable-এর মাধ্যমে সঠিক (Dog বা Cat-এর) implementation খুঁজে পায় — এটাই runtime polymorphism-এর মূল mechanism।

---

## 129. What is a pure virtual function?

**Pure virtual function** হলো এমন একটি virtual function, যার কোনো implementation (body) base class-এ দেওয়া থাকে না (বা optional ভাবে দেওয়া যায়, কিন্তু virtual dispatch দিয়ে call করা যায় না — শুধু qualified call `Shape::calculateArea()` দিয়ে যায়) এবং একে `= 0` দিয়ে declare করা হয়। যেকোনো derived class, যদি সে instantiate হতে চায়, তাকে অবশ্যই এই function-টি override/implement করতে হবে।

```cpp
class Shape {
public:
    // Pure virtual function
    virtual double calculateArea() const = 0;

    virtual void display() const {
        cout << "একটি Shape, area = " << calculateArea() << endl;
    }
};

class Circle : public Shape {
private:
    double radius;
public:
    Circle(double r) : radius(r) {}

    double calculateArea() const override {
        return 3.1416 * radius * radius;
    }
};

int main() {
    // Shape s; // ❌ Error: abstract class instantiate করা যায় না
    Circle c(5);
    c.display(); // Output: একটি Shape, area = 78.54
    return 0;
}
```

### How does it make a class abstract?

C++-এ যেকোনো class-এ **কমপক্ষে একটি pure virtual function** থাকলেই সেই class স্বয়ংক্রিয়ভাবে **abstract class** হয়ে যায়। Abstract class-এর নিয়ম:

- এই class-কে সরাসরি `new Shape()` বা `Shape s;` দিয়ে instantiate করা যায় না — compile error দেবে।
- এই class শুধুমাত্র base class হিসেবে ব্যবহার করা যায়, যেখান থেকে derived class তৈরি করে pure virtual function গুলো implement করতে হবে।
- যদি কোনো derived class সব pure virtual function override না করে, তাহলে সেই derived class-ও automatically abstract হয়ে যায় (এটিও instantiate করা যাবে না)।

এইভাবে, pure virtual function C++-এ Java/C#-এর `interface` বা `abstract method`-এর concept-টাকেই প্রকাশ করে — এটি একটি "contract" তৈরি করে, যা প্রতিটি concrete derived class-কে অবশ্যই পূরণ করতে হবে।

### Can an abstract C++ class contain concrete methods and fields?

**হ্যাঁ, সম্পূর্ণভাবে সম্ভব।** একটি abstract class-এ pure virtual function থাকার পাশাপাশি:

- সাধারণ (non-pure) **virtual বা non-virtual method** থাকতে পারে, যার সম্পূর্ণ implementation দেওয়া থাকে (উপরের উদাহরণে `display()` method)।
- সাধারণ **data member (fields)** থাকতে পারে।
- **Constructor** থাকতে পারে (যদিও object সরাসরি তৈরি করা যায় না, derived class-এর constructor-এর **member initializer list**-এ base constructor call করা হয় — যেমন `Circle(double r) : Shape("Circle"), radius(r) {}`)।
- **Destructor** থাকতে পারে (এবং এটি সাধারণত `virtual` হওয়া উচিত, যা প্রশ্ন ১৩০-এ বিস্তারিত আলোচনা করা হয়েছে)।

```cpp
class Shape {
protected:
    string name; // concrete field

public:
    Shape(const string& n) : name(n) {} // constructor আছে

    virtual double calculateArea() const = 0; // pure virtual — must override

    void printName() const { // concrete method
        cout << "Shape name: " << name << endl;
    }

    virtual ~Shape() {} // concrete (virtual) destructor
};
```

এই flexibility-এর কারণেই C++-এ abstract class, একই সাথে "pure interface" (সব method pure virtual) এবং "partial implementation base class" (কিছু concrete, কিছু pure virtual) — উভয় ভূমিকা পালন করতে পারে।

---

## 130. What is a virtual destructor?

**Virtual destructor** হলো এমন একটি destructor, যাকে `virtual` keyword দিয়ে declare করা হয়, যাতে যখন কোনো derived class object-কে base class pointer-এর মাধ্যমে `delete` করা হয়, তখন সঠিক (derived class-এর) destructor প্রথমে call হয়, তারপর base class-এর destructor — অর্থাৎ পুরো destruction chain সঠিকভাবে সম্পন্ন হয়।

```cpp
class Base {
public:
    virtual ~Base() { // virtual destructor
        cout << "Base destructor called" << endl;
    }
};

class Derived : public Base {
private:
    int* data;
public:
    Derived() {
        data = new int[100]; // resource allocate করা হচ্ছে
        cout << "Derived constructor: memory allocated" << endl;
    }

    ~Derived() override {
        delete[] data; // resource release করা হচ্ছে
        cout << "Derived destructor: memory freed" << endl;
    }
};

int main() {
    Base* obj = new Derived();
    delete obj; // ✅ সঠিকভাবে Derived, তারপর Base destructor call হবে
    return 0;
}
```

**Output (virtual destructor থাকলে):**
```text
Derived constructor: memory allocated
Derived destructor: memory freed
Base destructor called
```

### Why should a polymorphic base class usually have a virtual destructor?

যেকোনো class, যা polymorphically ব্যবহার করা হবে (অর্থাৎ base class pointer/reference-এর মাধ্যমে derived class object handle করা হবে), তার destructor `virtual` হওয়া **অত্যাবশ্যক**। কারণ:

1. যদি destructor `virtual` না হয়, তাহলে base class pointer-এর মাধ্যমে derived object `delete` করলে শুধুমাত্র **base class-এর destructor** call হবে, derived class-এর destructor কখনো call হবে না।
2. এর ফলে derived class-এ allocate করা resource (dynamic memory, file handle, network connection ইত্যাদি) কখনো release হবে না — এটি একটি **resource leak (memory leak)** তৈরি করে।
3. C++ standard অনুযায়ী, non-virtual destructor-এর মাধ্যমে base pointer দিয়ে derived object delete করা **undefined behavior** — যদিও বাস্তবে প্রায়ই এটি শুধু derived class-এর destructor skip করার মতো আচরণ করে, তবে এর উপর নির্ভর করা উচিত নয়।

**General rule:** যদি একটি class-এ কমপক্ষে একটি `virtual` function থাকে (অর্থাৎ এটি polymorphic ব্যবহারের উদ্দেশ্যে design করা হয়েছে), তাহলে সেই class-এর destructor-ও `virtual` হওয়া উচিত।

### What can go wrong when deleting a derived object through a base pointer without one?

```cpp
class Base {
public:
    ~Base() { // ❌ virtual নেই!
        cout << "Base destructor called" << endl;
    }
};

class Derived : public Base {
private:
    int* data;
public:
    Derived() {
        data = new int[100];
        cout << "Derived constructor: memory allocated" << endl;
    }

    ~Derived() {
        delete[] data;
        cout << "Derived destructor: memory freed" << endl;
    }
};

int main() {
    Base* obj = new Derived();
    delete obj; // ❌ Undefined Behavior!
    return 0;
}
```

**Output (non-virtual destructor থাকলে — problematic):**
```text
Derived constructor: memory allocated
Base destructor called
```

লক্ষ্য করুন — `Derived destructor: memory freed` লাইনটি **কখনো print হয় না**! এর ফলাফল:

1. **Memory leak** — `Derived` class-এর `data` array কখনো `delete[]` হয় না, ফলে সেই memory চিরতরে "leaked" থেকে যায়, program-এর জীবনচক্র জুড়ে।
2. **Resource leak** — যদি `Derived` class-এ file handle, database connection, বা network socket থাকতো, সেগুলোও কখনো সঠিকভাবে বন্ধ হতো না।
3. **Undefined Behavior (UB)** — C++ standard technically এটাকে undefined behavior হিসেবে গণ্য করে, যার মানে compiler-ভেদে ভিন্ন ভিন্ন (এবং সম্ভাব্য আরও খারাপ) আচরণ হতে পারে — শুধু destructor skip হওয়া নয়, বরং crash বা memory corruption-ও ঘটতে পারে বিশেষ ক্ষেত্রে (যেমন multiple inheritance বা virtual inheritance-এর সাথে জড়িত জটিল object layout-এ)।

এই কারণেই, C++-এ যেকোনো base class, যেটি inheritance এবং polymorphism-এর জন্য design করা হয়েছে, তার destructor সবসময় `virtual` রাখা একটি গুরুত্বপূর্ণ best practice।

---

## 131. How does C++ handle the diamond problem?

**Diamond problem** তখন ঘটে, যখন একটি class দুইটি ভিন্ন class থেকে inherit করে, এবং সেই দুইটি class একই common base class থেকে inherit করে থাকে — ফলে ultimate derived class-এ সেই common base class-এর **দুটি আলাদা copy (subobject)** তৈরি হয়ে যায়, যা ambiguity তৈরি করে।

```mermaid
graph TD
    A[Animal] --> B[Mammal]
    A --> C[Bird]
    B --> D[Bat]
    C --> D
```

```cpp
class Animal {
public:
    string name = "Animal";
};

class Mammal : public Animal {};
class Bird : public Animal {};

class Bat : public Mammal, public Bird {};

int main() {
    Bat b;
    // b.name = "X"; // ❌ Ambiguous! কম্পাইলার জানে না কোন copy — Mammal::Animal::name নাকি Bird::Animal::name
    b.Mammal::name = "via Mammal"; // explicitly specify করতে হয়
    b.Bird::name = "via Bird";
    return 0;
}
```

এখানে `Bat` object-এর ভিতরে `Animal`-এর **দুটি আলাদা subobject** তৈরি হয়ে যায় (একটি `Mammal`-এর মাধ্যমে, আরেকটি `Bird`-এর মাধ্যমে), যার ফলে `b.name` লিখলে compiler বুঝতে পারে না কোন `name`-এর কথা বলা হচ্ছে — এটাই **diamond problem**।

### What is virtual inheritance?

**Virtual inheritance** হলো C++-এর একটি বিশেষ mechanism, যেখানে `virtual` keyword ব্যবহার করে base class inherit করা হয়, যাতে সেই base class-এর **শুধুমাত্র একটি single, shared copy (subobject)** তৈরি হয়, একাধিক inheritance path থাকলেও।

```cpp
class Animal {
public:
    string name = "Animal";
};

class Mammal : virtual public Animal {}; // virtual inheritance
class Bird : virtual public Animal {};   // virtual inheritance

class Bat : public Mammal, public Bird {};

int main() {
    Bat b;
    b.name = "Bat"; // ✅ এখন কোনো ambiguity নেই, কারণ শুধুমাত্র একটি Animal subobject আছে
    cout << b.name << endl; // Output: Bat
    return 0;
}
```

### How does it prevent duplicate base-class subobjects?

Virtual inheritance ব্যবহার করলে, C++ compiler নিশ্চিত করে যে, inheritance hierarchy-তে যতগুলো path দিয়েই common base class-এ পৌঁছানো হোক না কেন, শুধুমাত্র **একটি single instance** সেই base class-এর তৈরি হবে — একে বলা হয় **shared/virtual base class subobject**।

এটি কাজ করে নিচের mechanism-এর মাধ্যমে:

1. যখন `Mammal` এবং `Bird` উভয়ই `Animal`-কে `virtual` হিসেবে inherit করে, compiler একটি বিশেষ internal pointer (vbase pointer, অনেকটা vtable-এর মতো একটি mechanism) রাখে, যা most-derived class (`Bat`)-এর মধ্যে থাকা shared `Animal` subobject-কে locate করে।
2. Object construction-এর সময়, **most-derived class**-এর constructor-ই দায়িত্ব নেয় virtual base class-কে (এই ক্ষেত্রে `Animal`) initialize করার — intermediate class (`Mammal`, `Bird`)-এর constructor এই দায়িত্ব থেকে bypass হয়ে যায়। এই কারণেই `Bat`-এর constructor-কে explicitly `Animal`-এর constructor call করার সুযোগ (এবং কখনো কখনো প্রয়োজন) থাকে, এমনকি `Animal` তার direct base না হলেও।

```mermaid
graph TD
    A["Animal (single shared subobject)"]
    B[Mammal] -->|virtual inheritance| A
    C[Bird] -->|virtual inheritance| A
    D[Bat] --> B
    D --> C
    D -.constructs directly.-> A
```

এইভাবে virtual inheritance diamond problem-এর মূল সমস্যা — duplicate subobject এবং তার ফলে সৃষ্ট ambiguity — সম্পূর্ণভাবে দূর করে দেয়, যদিও এর ব্যবহার object layout-কে কিছুটা জটিল এবং সামান্য বেশি overhead-যুক্ত করে তোলে (extra pointer indirection-এর কারণে)।

---

## 132. What is object slicing in C++?

**Object slicing** হলো একটি সমস্যা, যা তখন ঘটে যখন একটি derived class object-কে **value দিয়ে (by value)** একটি base class object-এ assign বা copy করা হয় — এর ফলে derived class-এর যেই অতিরিক্ত member (data এবং behavior) base class-এ নেই, সেগুলো "কেটে ফেলা (sliced off)" হয়ে যায়, শুধুমাত্র base class অংশটুকু অবশিষ্ট থাকে।

```cpp
class Animal {
public:
    string name = "Animal";
    virtual void makeSound() const {
        cout << name << " makes a generic sound" << endl;
    }
};

class Dog : public Animal {
public:
    string breed = "Labrador"; // Dog-এর extra member
    void makeSound() const override {
        cout << name << " (" << breed << ") says: Bark!" << endl;
    }
};

void printAnimal(Animal a) { // ❌ by value — object slicing হবে!
    a.makeSound();
}

int main() {
    Dog d;
    d.name = "Tommy";

    printAnimal(d); // Dog object কে Animal (by value) হিসেবে pass করা হচ্ছে

    return 0;
}
```

**Output:**
```text
Tommy makes a generic sound
```

লক্ষ্য করুন — যদিও আমরা `Dog` object পাস করেছি, output-এ `Dog::makeSound()`-এর পরিবর্তে `Animal::makeSound()` call হয়েছে, এবং `breed` field সম্পূর্ণভাবে হারিয়ে গেছে — এটাই **object slicing**।

### When does object slicing occur?

Object slicing সাধারণত নিচের পরিস্থিতিতে ঘটে:

1. **Function parameter হিসেবে by-value pass করলে** — যখন একটি derived object-কে base class type parameter-এ (pointer/reference ছাড়া) pass করা হয় (উপরের উদাহরণে `printAnimal(Animal a)`)।
2. **Direct assignment করলে** — `Animal a = derivedObject;` — এভাবে সরাসরি assign করলে।
3. **Container-এ base class object হিসেবে store করলে** — যেমন `vector<Animal> animals;` -এ `Dog` object push করলে, প্রতিটি element base class-এ "sliced" হয়ে store হবে।
4. **Function থেকে base class type by-value return করলে** — যদি একটি function derived object তৈরি করে base class type হিসেবে return করে (pointer/reference ছাড়া)।

মূল কারণ হলো — C++-এ by-value copy করার সময়, compiler শুধুমাত্র destination type (এই ক্ষেত্রে `Animal`)-এর জন্য প্রয়োজনীয় memory allocate করে এবং শুধু সেই অংশটুকুই copy করে — derived class-এর অতিরিক্ত অংশ কপি করার কোনো জায়গাই নেই।

### Why are references or pointers commonly used for polymorphic objects?

Polymorphic object নিয়ে কাজ করার সময় reference বা pointer ব্যবহার করা হয় object slicing এড়ানোর জন্য, কারণ:

1. **Reference/Pointer কখনো object copy করে না** — এটি শুধু existing object-এর একটি "handle" (memory address), তাই কোনো slicing হওয়ার সুযোগই নেই।
2. **vptr (vtable pointer) সংরক্ষিত থাকে** — যেহেতু কোনো নতুন object তৈরি হচ্ছে না, original object-এর vptr অক্ষত থাকে, ফলে virtual function call সঠিকভাবে dynamic dispatch (runtime polymorphism) ব্যবহার করে সঠিক derived class-এর function-কে call করতে পারে।

```cpp
void printAnimal(const Animal& a) { // ✅ reference দিয়ে — slicing হবে না
    a.makeSound();
}

int main() {
    Dog d;
    d.name = "Tommy";
    printAnimal(d); // ✅ সঠিক output: "Tommy (Labrador) says: Bark!"
    return 0;
}
```

এই কারণেই C++-এ polymorphism-নির্ভর কোনো function design করার সময়, parameter type হিসেবে সবসময় base class-এর `reference` (`Animal&` বা `const Animal&`) অথবা `pointer` (`Animal*`) ব্যবহার করা হয়, কখনো by-value (`Animal`) নয় — এটি একটি well-known best practice, যা object slicing-এর সমস্যা সম্পূর্ণভাবে এড়িয়ে যায়।

---

## 133. What is the difference between static binding and dynamic binding in C++?

**Static binding (early binding)** হলো সেই process, যেখানে কোন function call হবে তা **compile-time**-এই নির্ধারিত হয়ে যায়, program-এর actual runtime behavior-এর উপর নির্ভর না করে। **Dynamic binding (late binding)** হলো সেই process, যেখানে কোন function call হবে তা **runtime**-এ, object-এর actual (dynamic) type অনুযায়ী নির্ধারিত হয়।

| বিষয় | Static Binding | Dynamic Binding |
|---|---|---|
| কখন নির্ধারিত হয় | Compile-time | Runtime |
| কীসের উপর নির্ভর করে | Pointer/Reference-এর **declared (static) type** | Object-এর **actual (dynamic) type** |
| Function type | Non-virtual function | Virtual function (শুধু pointer/reference দিয়ে call করলে; object-এ সরাসরি call হলে static binding) |
| Performance | দ্রুততর (কোনো runtime lookup নেই) | সামান্য ধীর (vtable lookup প্রয়োজন) |
| Polymorphism | সমর্থন করে না | Runtime polymorphism সমর্থন করে |

### What happens when a function is not virtual?

যদি একটি function `virtual` না হয়, compiler **static binding** ব্যবহার করে — অর্থাৎ, compile-time-এই সিদ্ধান্ত নিয়ে নেয় কোন function call হবে, শুধুমাত্র pointer/reference-এর **declared type** দেখে, object-এর actual type-কে বিবেচনা না করেই।

```cpp
class Base {
public:
    void show() { // non-virtual
        cout << "Base::show()" << endl;
    }
};

class Derived : public Base {
public:
    void show() {
        cout << "Derived::show()" << endl;
    }
};

int main() {
    Base* ptr = new Derived();
    ptr->show(); // Output: "Base::show()" — static binding, declared type (Base*) অনুযায়ী
    delete ptr;
    return 0;
}
```

এখানে যদিও `ptr` আসলে একটি `Derived` object-কে point করছে, `ptr`-এর declared type যেহেতু `Base*`, compile-time-এই compiler সিদ্ধান্ত নিয়ে নেয় যে `Base::show()` call হবে — এটাই static binding।

### What changes when it is virtual?

যদি function-টি `virtual` declare করা হয়, compiler **dynamic binding** ব্যবহার করে — অর্থাৎ, compile-time-এ শুধু vtable lookup করার code বসিয়ে দেয়, কিন্তু actual function selection হয় **runtime**-এ, object-এর প্রকৃত (dynamic) type অনুযায়ী।

```cpp
class Base {
public:
    virtual void show() { // virtual
        cout << "Base::show()" << endl;
    }
};

class Derived : public Base {
public:
    void show() override {
        cout << "Derived::show()" << endl;
    }
};

int main() {
    Base* ptr = new Derived();
    ptr->show(); // Output: "Derived::show()" — dynamic binding, actual type (Derived) অনুযায়ী
    delete ptr;
    return 0;
}
```

এখানে `virtual` keyword যোগ করার ফলে, `ptr`-এর declared type `Base*` হলেও, runtime-এ object-এর actual type (`Derived`) অনুযায়ী সঠিক function call হয়েছে — এটাই dynamic binding, এবং এটাই C++-এ **runtime polymorphism**-এর মূল ভিত্তি।

---

## 134. What is a copy constructor in C++?

**Copy constructor** হলো একটি বিশেষ constructor, যা একই class-এর একটি existing object থেকে একটি নতুন object তৈরি করে, existing object-এর সব member-এর value নতুন object-এ কপি করার মাধ্যমে।

```cpp
class Point {
private:
    int x, y;
public:
    Point(int x, int y) : x(x), y(y) {}

    // Copy constructor
    Point(const Point& other) : x(other.x), y(other.y) {
        cout << "Copy constructor called" << endl;
    }

    void display() const {
        cout << "(" << x << ", " << y << ")" << endl;
    }
};

int main() {
    Point p1(3, 4);
    Point p2 = p1;    // copy constructor call হয় (copy initialization)
    Point p3(p1);     // copy constructor call হয় (direct initialization)

    p2.display(); // (3, 4)
    return 0;
}
```

### When is it called?

Copy constructor স্বয়ংক্রিয়ভাবে (implicitly) call হয় নিচের পরিস্থিতিতে:

1. যখন একটি object-কে একই type-এর আরেকটি existing object দিয়ে **initialize** করা হয় — `Point p2 = p1;` অথবা `Point p3(p1);`।
2. যখন একটি object **function-এ by-value pass** করা হয় — `void func(Point p);` কল করার সময়।
3. যখন একটি function **object by-value return** করে (যদিও modern compiler প্রায়ই Return Value Optimization (RVO) এর মাধ্যমে এই copy এড়িয়ে যায়)।
4. যখন একটি exception object throw বা catch করা হয় by-value।

> লক্ষ্যণীয়: `p2 = p1;` (যদি `p2` ইতিমধ্যে তৈরি করা থাকে) copy constructor নয়, বরং **copy assignment operator** call করে — এই পার্থক্যটি প্রশ্ন ১৩৫-এ বিস্তারিত আলোচনা করা হয়েছে।

### How is it related to shallow and deep copying?

Copy constructor-এর default (compiler-generated) behavior হলো **member-wise copy**, যা মূলত **shallow copy** — অর্থাৎ, প্রতিটি member-এর value হুবহু কপি করা হয়, কিন্তু যদি কোনো member একটি **pointer** হয়, তাহলে শুধু pointer-এর address কপি হয়, সেই pointer যে data-কে point করছে সেটা নয়। এর ফলে দুটি object একই memory location-কে share করা শুরু করে, যা বিপজ্জনক (যেমন একটি object destroy হলে সেই memory free হয়ে যায়, কিন্তু অন্য object তখনো সেই freed memory-কে point করে থাকে — **dangling pointer**)।

```cpp
class ShallowBuffer {
private:
    int* data;
public:
    ShallowBuffer(int size) {
        data = new int[size];
    }
    // কোনো custom copy constructor নেই — compiler default shallow copy generate করে
    ~ShallowBuffer() {
        delete[] data; // ❌ সমস্যা: দুটি object একই data point করলে double-delete হবে!
    }
};
```

এই সমস্যা এড়াতে, যেসব class dynamically allocated resource ধারণ করে, তাদের একটি **custom copy constructor** define করে **deep copy** implement করতে হয় — যেখানে pointer-এর মাধ্যমে referenced data-এর একটি সম্পূর্ণ, স্বতন্ত্র (independent) নতুন কপি তৈরি করা হয়।

```cpp
class DeepBuffer {
private:
    int* data;
    int size;
public:
    DeepBuffer(int s) : size(s) {
        data = new int[size];
    }

    // Custom copy constructor — deep copy
    DeepBuffer(const DeepBuffer& other) : size(other.size) {
        data = new int[size]; // নতুন, স্বতন্ত্র memory allocate করা হচ্ছে
        for (int i = 0; i < size; i++) {
            data[i] = other.data[i]; // actual data কপি করা হচ্ছে
        }
    }

    ~DeepBuffer() {
        delete[] data; // ✅ নিরাপদ — প্রতিটি object তার নিজস্ব memory-এর মালিক
    }
};
```

```mermaid
graph LR
    subgraph "Shallow Copy (❌ সমস্যাজনক)"
        A1[Object A] --> D1[Shared Data]
        B1[Object B] --> D1
    end
    subgraph "Deep Copy (✅ নিরাপদ)"
        A2[Object A] --> D2[Data Copy 1]
        B2[Object B] --> D3[Data Copy 2]
    end
```

---

## 135. What is the copy assignment operator?

**Copy assignment operator** হলো একটি overloaded `operator=`, যা একটি **already-existing object**-কে আরেকটি existing object-এর value দিয়ে overwrite/update করে।

```cpp
class Point {
private:
    int x, y;
public:
    Point(int x = 0, int y = 0) : x(x), y(y) {}

    // Copy assignment operator
    Point& operator=(const Point& other) {
        cout << "Copy assignment operator called" << endl;
        if (this != &other) { // self-assignment check
            x = other.x;
            y = other.y;
        }
        return *this; // chaining সমর্থন করার জন্য (a = b = c)
    }

    void display() const {
        cout << "(" << x << ", " << y << ")" << endl;
    }
};

int main() {
    Point p1(3, 4);
    Point p2(10, 20);

    p2 = p1; // copy assignment operator call হয় — p2 ইতিমধ্যে তৈরি করা আছে
    p2.display(); // (3, 4)
    return 0;
}
```

### How is copy assignment different from copy construction?

| বিষয় | Copy Constructor | Copy Assignment Operator |
|---|---|---|
| কখন call হয় | যখন একটি **নতুন object তৈরি** হচ্ছে, existing object থেকে | যখন একটি **already-existing object**-কে অন্য object-এর value দিয়ে overwrite করা হয় |
| Syntax | `Point p2 = p1;` অথবা `Point p2(p1);` | `p2 = p1;` (যেখানে `p2` আগে থেকেই তৈরি করা আছে) |
| Old resource handling | কোনো পুরনো resource নেই (নতুন object) | পুরনো resource (যদি থাকে) প্রথমে release করতে হয়, তারপর নতুন value assign করতে হয়, নাহলে memory leak হবে |
| Return type | কিছু return করে না (এটি একটি constructor) | সাধারণত `Point&` return করে, যাতে chaining (`a = b = c`) সম্ভব হয় |
| Self-assignment ঝুঁকি | নেই (নতুন object, তাই self-assignment সম্ভব নয়) | আছে — `p1 = p1;`-এর ক্ষেত্রে সাবধানতা প্রয়োজন (self-assignment check করা উচিত) |

একটি গুরুত্বপূর্ণ পার্থক্য হলো — যদি class dynamically allocated resource (যেমন pointer) ধারণ করে, তাহলে copy assignment operator-কে অবশ্যই প্রথমে **destination object-এর পুরনো resource release** করতে হবে, তারপর নতুন resource-এর deep copy করতে হবে:

```cpp
class DeepBuffer {
private:
    int* data;
    int size;
public:
    DeepBuffer(int s) : size(s) { data = new int[s]; }

    DeepBuffer& operator=(const DeepBuffer& other) {
        if (this == &other) return *this; // self-assignment check

        delete[] data; // ✅ পুরনো resource release করা হচ্ছে, নাহলে memory leak হবে

        size = other.size;
        data = new int[size]; // নতুন resource allocate
        for (int i = 0; i < size; i++) {
            data[i] = other.data[i]; // deep copy
        }
        return *this;
    }

    ~DeepBuffer() { delete[] data; }
};
```

---

## 136. What are the Rule of Three, Rule of Five, and Rule of Zero?

এই তিনটি rule হলো C++-এ resource management (বিশেষ করে dynamic memory বা অন্য কোনো resource-এর ownership) সংক্রান্ত class design করার জন্য সাধারণ guideline।

**Rule of Three:** যদি একটি class-এর নিচের তিনটি special member function-এর যেকোনো **একটি** custom implementation প্রয়োজন হয়, তাহলে সাধারণত **তিনটিই** define করা উচিত:
1. **Destructor**
2. **Copy constructor**
3. **Copy assignment operator**

**Rule of Five:** C++11-এ move semantics চালু হওয়ার পর, Rule of Three আরও দুটি member function দিয়ে বিস্তৃত হয়েছে:
4. **Move constructor**
5. **Move assignment operator**

**Rule of Zero:** সম্ভব হলে, একটি class-এ এই পাঁচটি special member function-এর **কোনোটিই** নিজে থেকে define করা উচিত নয় — বরং resource management-এর দায়িত্ব সম্পূর্ণভাবে existing RAII-compliant type (যেমন `std::vector`, `std::unique_ptr`, `std::string`)-এর উপর ছেড়ে দেওয়া উচিত, যাতে compiler-generated default version গুলোই সঠিকভাবে কাজ করে।

```cpp
// Rule of Zero — কোনো custom special member function দরকার নেই
class Team {
private:
    std::vector<std::string> members; // resource management vector নিজেই সামলায়
    std::unique_ptr<Logger> logger;   // ownership unique_ptr নিজেই সামলায়
public:
    // কোনো destructor, copy/move constructor, copy/move assignment define করার প্রয়োজন নেই
    // compiler-generated default গুলোই সঠিকভাবে কাজ করবে
    // (unique_ptr member থাকায় Team move-only — implicit copy constructor/assignment deleted)
};
```

```cpp
// Rule of Five — raw pointer দিয়ে resource ownership manage করছি, তাই সব পাঁচটি প্রয়োজন
class Buffer {
private:
    size_t size;   // member-গুলো declaration-এর ক্রমেই initialize হয়, তাই size আগে
    int* data;
public:
    Buffer(size_t s) : size(s), data(new int[s]) {}

    ~Buffer() { delete[] data; } // 1. Destructor

    Buffer(const Buffer& other) : size(other.size), data(new int[other.size]) { // 2. Copy constructor
        std::copy(other.data, other.data + size, data);
    }

    Buffer& operator=(const Buffer& other) { // 3. Copy assignment
        if (this == &other) return *this;
        delete[] data;
        size = other.size;
        data = new int[size];
        std::copy(other.data, other.data + size, data);
        return *this;
    }

    Buffer(Buffer&& other) noexcept : size(other.size), data(other.data) { // 4. Move constructor
        other.data = nullptr;
        other.size = 0;
    }

    Buffer& operator=(Buffer&& other) noexcept { // 5. Move assignment
        if (this == &other) return *this;
        delete[] data;
        data = other.data;
        size = other.size;
        other.data = nullptr;
        other.size = 0;
        return *this;
    }
};
```

### Why are these rules important for resource-owning classes?

এই rule গুলো গুরুত্বপূর্ণ, কারণ:

1. **Compiler-generated default গুলো raw resource-এর জন্য বিপজ্জনক** — যদি একটি class raw pointer দিয়ে dynamic memory ধারণ করে, এবং আমরা copy constructor/copy assignment custom define না করি, compiler default-ভাবে **shallow copy** generate করবে, যা double-delete, dangling pointer-এর মতো bug তৈরি করে (প্রশ্ন ১৩৪-এ আলোচিত)।
2. **"একটি প্রয়োজন হলে, প্রায়ই বাকিগুলোও প্রয়োজন হয়"** — এই পর্যবেক্ষণের ভিত্তিতেই Rule of Three/Five তৈরি হয়েছে। যদি একটি class-এর custom destructor দরকার হয় (কারণ এটি কোনো resource সরাসরি manage করছে), তাহলে প্রায় নিশ্চিতভাবেই copy constructor এবং copy assignment operator-ও custom define করা প্রয়োজন হবে, নাহলে অসামঞ্জস্যপূর্ণ (inconsistent) resource management হবে।
3. **Move semantics performance বাড়ায়** — Rule of Five অনুসরণ করে move constructor/move assignment define করলে, বড় resource (যেমন বড় buffer, container) copy করার বদলে দ্রুত "move" (ownership transfer) করা যায়, যা performance উল্লেখযোগ্যভাবে বাড়ায়। যদি এগুলো define না করা হয়, compiler অনেক ক্ষেত্রে move-এর বদলে copy fall back করে, যা অপ্রয়োজনীয় overhead তৈরি করে।
4. **Rule of Zero সবচেয়ে নিরাপদ এবং maintainable** — যখনই সম্ভব, raw resource ব্যবহার না করে existing RAII wrapper (`std::vector`, `std::unique_ptr`, `std::shared_ptr`) ব্যবহার করে Rule of Zero অনুসরণ করা উচিত। এতে বাগ হওয়ার সম্ভাবনা কমে যায়, কারণ resource management logic আর নিজে লিখতে হয় না — well-tested standard library-এর উপর নির্ভর করা হয়।

```mermaid
graph TD
    A["class-এ raw resource আছে? (pointer, handle)"] -->|হ্যাঁ| B[Rule of Three/Five অনুসরণ করুন]
    A -->|না, RAII wrapper ব্যবহার করছি| C[Rule of Zero অনুসরণ করুন]
    B --> D[Destructor + Copy Ctor/Assign + Move Ctor/Assign - সব define করুন]
    C --> E[কোনো special member function-ই define করার দরকার নেই]
```

---

## 137. What are move constructor and move assignment in C++?

**Move constructor** এবং **move assignment operator** হলো C++11-এ প্রবর্তিত বিশেষ member function, যেগুলো একটি **temporary বা "rvalue" object**-এর resource-এর **ownership স্থানান্তর (transfer)** করে একটি নতুন object-এ (বা existing object-এ), copy না করে — এতে expensive deep copy এড়ানো যায়।

```cpp
class Buffer {
private:
    int* data;
    size_t size;
public:
    Buffer(size_t s) : data(new int[s]), size(s) {
        cout << "Constructor: memory allocated" << endl;
    }

    // Move constructor
    Buffer(Buffer&& other) noexcept : data(other.data), size(other.size) {
        cout << "Move constructor: ownership transferred" << endl;
        other.data = nullptr; // source object-কে "খালি" করে দেওয়া হচ্ছে
        other.size = 0;
    }

    // Move assignment operator
    Buffer& operator=(Buffer&& other) noexcept {
        cout << "Move assignment: ownership transferred" << endl;
        if (this != &other) {
            delete[] data;       // পুরনো resource release
            data = other.data;   // নতুন resource-এর ownership নেওয়া (কপি নয়, শুধু pointer স্থানান্তর)
            size = other.size;
            other.data = nullptr;
            other.size = 0;
        }
        return *this;
    }

    ~Buffer() { delete[] data; }
};

Buffer createBuffer() {
    Buffer b(1000);
    return b; // সাধারণত NRVO-তে copy/move সম্পূর্ণ বাদ যায়; elide না হলে move হবে
}

int main() {
    Buffer b1 = createBuffer(); // C++17: prvalue থেকে initialization — guaranteed copy elision, কোনো copy/move হয় না
    Buffer b2(500);
    b2 = createBuffer(); // move assignment call হবে
    return 0;
}
```

### Why were move semantics introduced?

Move semantics C++11-এ যুক্ত হওয়ার মূল কারণ ছিল **অপ্রয়োজনীয় deep copy এড়িয়ে performance বাড়ানো**। C++11-এর আগে, যখনই কোনো object (যেমন একটি বড় `vector` বা dynamic buffer) একটি function থেকে return হতো, বা একটি temporary object অন্য object-এ assign হতো, compiler প্রতিবার একটি সম্পূর্ণ deep copy তৈরি করতো — এমনকি যখন source object (temporary/rvalue) এমনিতেই এর ঠিক পরেই ধ্বংস (destroy) হয়ে যেত!

এটি একটি অপ্রয়োজনীয় ও ব্যয়বহুল operation ছিল — কারণ, যেহেতু source object যাইহোক destroy হয়ে যাবে, তার resource "কপি" করার বদলে সরাসরি "স্থানান্তর (steal/move)" করে নেওয়াই অনেক বেশি efficient।

### How do move operations differ from copying?

| বিষয় | Copy | Move |
|---|---|---|
| Resource handling | Source object-এর resource-এর একটি **নতুন, স্বতন্ত্র কপি** তৈরি করা হয় | Source object-এর resource-এর **ownership সরাসরি স্থানান্তর** করা হয়, কোনো নতুন allocation ছাড়াই |
| Source object-এর অবস্থা | অপরিবর্তিত থাকে (এখনো সম্পূর্ণ valid এবং ব্যবহারযোগ্য) | "খালি" বা "moved-from" অবস্থায় চলে যায় (সাধারণত null/empty, কিন্তু valid destructible state) |
| Cost | Resource-এর আকার অনুযায়ী costly (O(n) বা তার বেশি হতে পারে) | সাধারণত খুবই সস্তা — মাত্র কয়েকটি pointer/primitive সোয়াপ করা হয় (O(1)) |
| কখন ব্যবহৃত হয় | যখন source object পরবর্তীতেও ব্যবহার করা প্রয়োজন | যখন source object temporary (rvalue), যা যাইহোক শীঘ্রই ধ্বংস হয়ে যাবে |
| Parameter type | `const T&` (lvalue reference) | `T&&` (rvalue reference) |

```mermaid
graph LR
    subgraph "Copy Semantics"
        S1["Source Object (unchanged)"] -->|deep copy - costly| D1[New Object]
    end
    subgraph "Move Semantics"
        S2["Source Object (moved-from, now empty)"] -.ownership transferred - cheap.-> D2[New Object]
    end
```

`std::move()` function ব্যবহার করে আমরা একটি lvalue-কে explicitly rvalue হিসেবে "cast" করতে পারি, যাতে move constructor/assignment ব্যবহার করা যায়, এমনকি যখন source object টেকনিক্যালি একটি named variable (lvalue):

```cpp
Buffer b1(1000);
Buffer b2 = std::move(b1); // explicitly move করা হচ্ছে — b1 এখন "moved-from" অবস্থায়
```

---

## 138. What is the `this` pointer in C++?

**`this` pointer** হলো C++-এর একটি implicit (স্বয়ংক্রিয়) pointer, যা প্রতিটি non-static member function-এর ভিতরে automatically পাওয়া যায়, এবং এটি **সেই object-কেই point করে, যার উপর function-টি call করা হয়েছে** (current object-এর নিজের address)।

```cpp
class Point {
private:
    int x, y;
public:
    Point(int x, int y) {
        this->x = x; // parameter এবং member variable-এর নাম একই হওয়ায়, this ব্যবহার করা হচ্ছে
        this->y = y;
    }

    void display() const {
        cout << "(" << this->x << ", " << this->y << ")" << endl;
    }
};
```

### When is it useful?

`this` pointer বিভিন্ন পরিস্থিতিতে ব্যবহার করা হয়:

1. **Parameter name এবং member variable name-এর মধ্যে conflict resolve করতে** — যখন constructor বা setter-এর parameter-এর নাম member field-এর সাথে একই হয় (উপরের উদাহরণে `x`, `y`), `this->x` লিখে স্পষ্টভাবে member variable-কে refer করা যায়।

2. **Method chaining (fluent interface) সমর্থন করতে** — যখন কোনো member function `*this` (dereferenced `this`, অর্থাৎ current object) return করে, একাধিক method call chain করা যায়:

```cpp
class StringBuilder {
private:
    string content;
public:
    StringBuilder& append(const string& text) {
        content += text;
        return *this; // current object-এর reference return করা হচ্ছে
    }

    string build() const {
        return content;
    }
};

int main() {
    StringBuilder sb;
    string result = sb.append("Hello, ").append("World").append("!").build();
    cout << result << endl; // Output: Hello, World!
    return 0;
}
```

3. **Copy assignment operator-এ self-assignment check করতে** — `if (this != &other)` লিখে নিশ্চিত করা হয় যে object নিজেকে নিজের সাথে assign করছে না (প্রশ্ন ১৩৫-এ আলোচিত)।

4. **একটি object তার নিজের address অন্য function-এ পাস করতে** — যেমন যখন একটি object-কে কোনো callback-এ বা container-এ নিজের pointer হিসেবে register করতে হয় (`someList.add(this);`)।

---

## 139. What are `override` and `final` in C++?

C++11-এ প্রবর্তিত `override` এবং `final` হলো দুটি **contextual keyword** (identifier হিসেবেও ব্যবহারযোগ্য, শুধু নির্দিষ্ট context-এ special অর্থ বহন করে), যা virtual function-এর সাথে সম্পর্কিত ভুল প্রতিরোধ করতে এবং inheritance নিয়ন্ত্রণ করতে ব্যবহৃত হয়।

**`override`** ব্যবহার করা হয় derived class-এ, নিশ্চিত করতে যে একটি function সত্যিই base class-এর একটি virtual function-কে override করছে।

```cpp
class Base {
public:
    virtual void show(int x) {
        cout << "Base::show(int)" << endl;
    }
};

class Derived : public Base {
public:
    void show(double x) override { // ❌ Compile Error!
        cout << "Derived::show(double)" << endl;
    }
};
```

উপরের উদাহরণে, `override` keyword ছাড়া, `Derived::show(double)` compile হয়ে যেত, কিন্তু এটি আসলে base class-এর `show(int)` কে override না করে একটি সম্পূর্ণ নতুন, unrelated (overloaded) function হয়ে যেত — একটি সূক্ষ্ম কিন্তু বিপজ্জনক bug। `override` keyword ব্যবহার করার ফলে compiler নিজে থেকেই এই ভুল ধরে ফেলে এবং compile error দেয়, কারণ signature (parameter type) mismatch হচ্ছে।

**`final`** ব্যবহার করা হয় দুইভাবে:
1. একটি class-এ, যাতে সেই class থেকে আর কোনো নতুন class inherit (derive) করতে না পারে।
2. একটি virtual function-এ, যাতে derived class-এ সেই function আর override করা না যায়।

```cpp
class Base {
public:
    virtual void show() final { // এই function আর override করা যাবে না
        cout << "Base::show()" << endl;
    }
};

class Derived : public Base {
public:
    void show() override { // ❌ Compile Error! Base::show() final ছিল
        cout << "Derived::show()" << endl;
    }
};

class FinalClass final { // এই class inherit করা যাবে না
    // ...
};

class AnotherClass : public FinalClass { // ❌ Compile Error!
};
```

### Why is `override` safer than relying only on matching method signatures?

`override` ব্যবহার করা শুধুমাত্র function signature ঠিকভাবে match করার উপর নির্ভর করার চেয়ে অনেক বেশি নিরাপদ, কারণ:

1. **Compile-time-এ ভুল ধরা পড়ে** — `override` ছাড়া, যদি কোনো developer ভুলবশত parameter type, `const`-qualifier, বা এমনকি function-এর নাম সামান্য ভুল লেখেন (typo), compiler কোনো error দেয় না — এটি নীরবে একটি নতুন, unrelated function হিসেবে তৈরি হয়ে যায়, এবং base class-এর virtual function অপরিবর্তিত থেকে যায়। এই bug detect করা অনেক সময় খুব কঠিন, কারণ code compile হয়ে যায়, কোনো warning ছাড়াই (compiler-ভেদে ভিন্ন হতে পারে, কিন্তু guaranteed নয়)।
2. **Documentation হিসেবে কাজ করে** — `override` লেখা থাকলে, যেকোনো developer কোড পড়েই সহজে বুঝতে পারেন যে এই function ইচ্ছাকৃতভাবে একটি base class virtual function-কে override করছে, এটি একটি নতুন, স্বতন্ত্র function নয়।
3. **Refactoring safety বাড়ায়** — যদি ভবিষ্যতে base class-এর virtual function-এর signature পরিবর্তন করা হয় (যেমন একটি নতুন parameter যোগ করা), এবং derived class-এ `override` keyword ব্যবহার করা থাকে, compiler তৎক্ষণাৎ error দেবে যে derived class-এর function আর base class-এর কোনো virtual function-কে override করছে না — এতে সেই bug অবিলম্বে ধরা পড়ে, production-এ পৌঁছানোর আগেই।

সংক্ষেপে: **`override` কোনো নতুন functionality যোগ করে না, বরং একটি "intent verification" mechanism হিসেবে কাজ করে, যা compiler-কে দিয়ে developer-এর উদ্দেশ্য যাচাই করিয়ে নেওয়ার একটি নিরাপদ উপায়।**

---

## 140. What is operator overloading in C++?

**Operator overloading** হলো C++-এর একটি feature, যা একটি built-in operator (যেমন `+`, `-`, `==`, `<<`, `[]` ইত্যাদি)-কে user-defined class/type-এর জন্য custom behavior দিয়ে redefine করার সুযোগ দেয়, যাতে সেই class-এর object গুলোর সাথে সেই operator ব্যবহার করা যায় স্বাভাবিক, স্বজ্ঞাত (intuitive) সিনট্যাক্সে।

```cpp
class Complex {
private:
    double real, imag;
public:
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}

    // '+' operator overload করা হচ্ছে
    Complex operator+(const Complex& other) const {
        return Complex(real + other.real, imag + other.imag);
    }

    // '==' operator overload করা হচ্ছে
    bool operator==(const Complex& other) const {
        return real == other.real && imag == other.imag;
    }

    // '<<' operator overload করা হচ্ছে (friend function হিসেবে, output stream-এর জন্য)
    friend ostream& operator<<(ostream& os, const Complex& c) {
        os << c.real << " + " << c.imag << "i";
        return os;
    }
};

int main() {
    Complex c1(3, 4);
    Complex c2(1, 2);

    Complex sum = c1 + c2; // operator+ call হচ্ছে
    cout << sum << endl;   // Output: 4 + 6i (operator<< call হচ্ছে)

    if (c1 == c2) { // operator== call হচ্ছে
        cout << "সমান" << endl;
    } else {
        cout << "সমান নয়" << endl;
    }
    return 0;
}
```

### How does it relate to ad-hoc polymorphism?

**Ad-hoc polymorphism** হলো polymorphism-এর একটি রূপ, যেখানে একই নাম (এই ক্ষেত্রে, একই operator symbol) বিভিন্ন, সম্পূর্ণ unrelated type-এর জন্য **ভিন্ন ভিন্ন, বিশেষায়িত (specific)** implementation থাকতে পারে — এটি runtime polymorphism (যা একটি common interface-এর মাধ্যমে কাজ করে) থেকে আলাদা।

Operator overloading হলো ad-hoc polymorphism-এর একটি classic উদাহরণ, কারণ:

1. `+` operator, `int` type-এর জন্য built-in arithmetic addition করে, কিন্তু `Complex` type-এর জন্য custom complex-number addition করে, আবার `std::string`-এর জন্য concatenation করে — একই operator symbol, কিন্তু type অনুযায়ী **সম্পূর্ণ ভিন্ন, নির্দিষ্টভাবে define করা** behavior।
2. এটি "ad-hoc" (তাৎক্ষণিক/বিশেষ-উদ্দেশ্যমূলক), কারণ প্রতিটি type-এর জন্য implementation আলাদাভাবে, স্বাধীনভাবে লেখা হয় — কোনো একটি common inheritance hierarchy বা interface-এর মাধ্যমে নয় (যা হলে সেটা subtype polymorphism হতো)।
3. Compile-time-এই compiler ঠিক করে দেয় কোন `operator+` implementation call হবে, operand-এর (compile-time) type দেখে — এটি অনেকটা function overloading-এর মতোই কাজ করে (আসলে, operator overloading টেকনিক্যালি function overloading-এরই একটি বিশেষ রূপ)।

### What are the risks of abusing operator overloading?

Operator overloading একটি শক্তিশালী feature, কিন্তু ভুলভাবে বা অতিরিক্ত ব্যবহার করলে বিভিন্ন সমস্যা তৈরি করতে পারে:

1. **Readability হ্রাস পায় (surprising behavior)** — যদি একটি operator-কে তার স্বাভাবিক, প্রচলিত অর্থের সম্পূর্ণ বিপরীত কোনো কাজে ব্যবহার করা হয় (যেমন `+` operator দিয়ে subtraction করা, বা `==` দিয়ে কোনো side-effect তৈরি করা), তাহলে code পড়ে বোঝা কঠিন এবং বিভ্রান্তিকর হয়ে যায় — একে বলা হয় **"principle of least astonishment" লঙ্ঘন**।

```cpp
// ❌ খারাপ practice — '+' operator দিয়ে সম্পূর্ণ অপ্রাসঙ্গিক কাজ করা
class BankAccount {
public:
    BankAccount operator+(const BankAccount& other) {
        // এখানে দুই account merge করার বদলে, hypothetically কিছু অদ্ভুত জিনিস করা,
        // যেমন account বন্ধ করে দেওয়া — completely surprising!
    }
};
```

2. **Performance-এর ভুল ধারণা তৈরি হতে পারে** — যেহেতু operator-এর syntax simple দেখায় (যেমন `a + b`), user ধরে নিতে পারেন এটি একটি সস্তা, দ্রুত operation, কিন্তু বাস্তবে এর ভিতরে ব্যয়বহুল deep copy, memory allocation, বা জটিল computation লুকানো থাকতে পারে — এটি একটি ধরনের "hidden cost"।

3. **Overuse করলে code জটিল হয়ে যায়** — প্রতিটি সম্ভাব্য operator (যেমন `[]`, `()`, `->`, `++`, `--`) overload করার প্রলোভন তৈরি হতে পারে, এমনকি যখন একটি সাধারণ, স্পষ্ট নামের member function (যেমন `getElementAt()`) অনেক বেশি readable এবং maintainable হতো।

4. **Operator precedence এবং associativity পরিবর্তন করা যায় না** — যেহেতু C++ built-in operator-এর precedence rule অপরিবর্তিত থাকে, overloaded operator ব্যবহার করার সময় ভুল ধারণা তৈরি হতে পারে যদি precedence প্রত্যাশিত আচরণের সাথে না মেলে (যেমন `a + b * c` — এখানে `*` এখনো `+`-এর আগে evaluate হবে, এমনকি উভয় operator overload করা থাকলেও)।

**Best practice:** operator overloading তখনই ব্যবহার করা উচিত, যখন সেই operator-এর ব্যবহার class-এর domain-এর জন্য **স্বাভাবিক এবং স্বজ্ঞাত (intuitive)** — যেমন `Complex` number-এর জন্য `+`, `Matrix`-এর জন্য `*`, `Vector`-এর জন্য `+`/`-`, বা custom container-এর জন্য `[]`। যদি operator-এর অর্থ স্পষ্ট এবং প্রচলিত না হয়, তাহলে একটি সাধারণ, named member function ব্যবহার করাই ভালো পছন্দ।

---

## 141. What is the difference between public, protected, and private inheritance in C++?

Java-তে inheritance সবসময় "public" ধরনের, কিন্তু C++-এ `class Derived : <access> Base` লিখে inheritance-এর access level বেছে নেওয়া যায়। এটি নির্ধারণ করে base class-এর member-গুলো derived class-এ **কোন access level নিয়ে** আসবে।

| Base-এর member | `public` inheritance | `protected` inheritance | `private` inheritance |
|---|---|---|---|
| `public` | `public` থাকে | `protected` হয়ে যায় | `private` হয়ে যায় |
| `protected` | `protected` থাকে | `protected` থাকে | `private` হয়ে যায় |
| `private` | Inaccessible | Inaccessible | Inaccessible |

Base-এর `private` member কোনো inheritance-এই derived class সরাসরি access করতে পারে না (তবে object-এর ভেতরে memory-তে সেগুলো থাকে)।

```cpp
class Engine {
public:
    void start() { cout << "Engine started" << endl; }
};

class Car : public Engine { };       // Car is-a Engine (ভুল design, শুধু উদাহরণ)
class Truck : private Engine {       // Truck is-implemented-in-terms-of Engine
public:
    void drive() { start(); }        // ভেতরে ব্যবহার করা যায়
};

int main() {
    Car car;
    car.start();                     // ✅ public থেকে গেছে

    Truck truck;
    truck.drive();                   // ✅
    // truck.start();                // ❌ private হয়ে গেছে

    Engine* e1 = &car;               // ✅ public inheritance → implicit upcast
    // Engine* e2 = &truck;          // ❌ private inheritance → base inaccessible
}
```

### What is the default inheritance mode?

- `class Derived : Base` → default **private** inheritance।
- `struct Derived : Base` → default **public** inheritance।

এই পার্থক্য একটি common bug-এর উৎস: `class` দিয়ে লিখে access specifier ভুলে গেলে polymorphism কাজ করে না, কারণ base pointer-এ upcast করা যায় না।

### When does each inheritance type make sense?

- **Public inheritance** = সত্যিকারের **is-a** সম্পর্ক (Liskov Substitution মেনে, দেখুন প্রশ্ন ২৪)। বাইরের code-এর কাছে `Derived`-কে `Base` হিসেবে ব্যবহার (upcast ও polymorphism) শুধু এখানেই সম্ভব। ৯৫% ক্ষেত্রে এটিই ব্যবহার হয়।
- **Private inheritance** = **"is-implemented-in-terms-of"** — বাইরের জগতের কাছে কোনো is-a সম্পর্ক নেই, শুধু ভেতরে base-এর implementation reuse। সাধারণত **composition** (base-কে member হিসেবে রাখা) বেশি ভালো; private inheritance বেছে নেওয়া হয় তখন, যখন base-এর `protected` member access বা virtual function override করা দরকার, অথবা empty base class-এর জায়গা বাঁচাতে (Empty Base Optimization; C++20-এ `[[no_unique_address]]` এর বিকল্প)। Private inheritance-এও derived class-এর ভেতরে ও তার friend-দের কাছে upcast ও virtual override কাজ করে — শুধু বাইরের code `Derived`-কে `Base` হিসেবে দেখতে পারে না।
- **Protected inheritance** খুবই বিরল — implementation reuse, কিন্তু আরও নিচের derived class-গুলোকেও সেই অ্যাক্সেস দিতে চাইলে।

---

## 142. What are friend functions and friend classes in C++?

**`friend`** declaration একটি নির্দিষ্ট function বা class-কে অন্য class-এর `private` ও `protected` member access করার অনুমতি দেয়। Class নিজেই সিদ্ধান্ত নেয় কাকে "বন্ধু" বানাবে — বাইরের কেউ নিজে থেকে friend হতে পারে না।

```cpp
class BankAccount {
private:
    double balance = 0;

    friend class Auditor;                               // পুরো class friend
    friend ostream& operator<<(ostream& os, const BankAccount& acc);   // একটি function friend

public:
    void deposit(double amount) { balance += amount; }
};

ostream& operator<<(ostream& os, const BankAccount& acc) {
    os << "Balance: " << acc.balance;                   // ✅ private access
    return os;
}

class Auditor {
public:
    bool isSuspicious(const BankAccount& acc) {
        return acc.balance > 1000000;                   // ✅ private access
    }
};
```

### What are the rules of friendship?

- **Inherited হয় না** — `Auditor`-এর subclass `BankAccount`-এর friend নয়।
- **Transitive নয়** — A, B-এর friend এবং B, C-এর friend হলেও A, C-এর friend নয়।
- **Reciprocal নয়** — `Auditor`, `BankAccount`-এর friend হলেও `BankAccount`, `Auditor`-এর private দেখতে পারে না।
- Friend function class-এর member নয় — তার কোনো `this` pointer নেই, object parameter হিসেবে নিতে হয়।
- `friend` declaration class-এর `public`/`private` যেকোনো অংশে লেখা যায় — access specifier এর ওপর প্রভাব ফেলে না।

### Does friend break encapsulation?

আংশিকভাবে — তবে নিয়ন্ত্রিতভাবে। Friend শুধু class-এর নিজের সিদ্ধান্তে, নির্দিষ্ট কয়েকজনকে access দেয় — getter/setter দিয়ে সবার জন্য data খুলে দেওয়ার চেয়ে এটি প্রায়ই **বেশি** encapsulated। সবচেয়ে common সঠিক ব্যবহার:

- `operator<<`/`operator>>` overload (left operand `ostream`, তাই member function বানানো যায় না — দেখুন প্রশ্ন ১৪০)।
- দুটি ঘনিষ্ঠভাবে সম্পর্কিত class, যেমন container ও তার iterator।
- Unit test-এ internal state যাচাই (যদিও সাধারণত public behavior test করাই ভালো)।

Java-তে `friend` নেই; কাছাকাছি সমাধান হলো package-private access (দেখুন প্রশ্ন ১৩)।

---

## 143. What are const member functions and const correctness in C++?

**Const member function** (method signature-এর শেষে `const`) প্রতিশ্রুতি দেয় যে এটি object-এর observable state পরিবর্তন করবে না। Compiler এটি enforce করে — ভেতরে `this`-এর type হয়ে যায় `const ClassName*`।

```cpp
class Account {
private:
    double balance = 0;
public:
    double getBalance() const {        // const — শুধু পড়ে
        // balance = 5;                // ❌ compile error
        return balance;
    }

    void deposit(double amount) {      // non-const — state বদলায়
        balance += amount;
    }
};

void printBalance(const Account& acc) {
    cout << acc.getBalance();          // ✅ const object-এ const method
    // acc.deposit(10);                // ❌ const object-এ non-const method call করা যায় না
}
```

### Why does const correctness matter?

- **Const object/reference-এ শুধু const method call করা যায়।** `getBalance()`-এ `const` লিখতে ভুলে গেলে, `const Account&` parameter নেওয়া প্রতিটি function-এ সেটি আর call করা যাবে না — তাই const ভুলে যাওয়া "সংক্রামক" সমস্যা তৈরি করে।
- Large object pass করার idiomatic পদ্ধতি হলো `const T&` — copy-এর খরচ নেই, আবার caller নিশ্চিত যে object বদলাবে না।
- এটি compiler-checked documentation: signature দেখেই বোঝা যায় কোন method read-only।

### Can a method be overloaded on const?

হ্যাঁ। Const ও non-const দুই version রাখা যায়; object const কিনা তার ওপর ভিত্তি করে compiler বেছে নেয়। Container-এর `operator[]` এর classic উদাহরণ:

```cpp
class IntArray {
    int data[10];
public:
    int& operator[](size_t i)             { return data[i]; }  // non-const object: লেখা যায়
    const int& operator[](size_t i) const { return data[i]; }  // const object: শুধু পড়া যায়
};
```

### What is the `mutable` keyword?

`mutable` member const method-এর ভেতরেও পরিবর্তন করা যায়। এটি ব্যবহার হয় যখন field-টি object-এর **logical state**-এর অংশ নয় — যেমন cache, lazy computation বা mutex:

```cpp
class Report {
    vector<int> data;
    mutable bool cached = false;
    mutable double cachedAverage = 0;
public:
    double average() const {               // logically read-only
        if (!cached) {
            cachedAverage = /* ব্যয়বহুল হিসাব */ 0;
            cached = true;                 // ✅ mutable, তাই const method-এও বদলানো যায়
        }
        return cachedAverage;
    }
};
```

এটি **logical constness** (caller-এর দৃষ্টিতে কিছু বদলায়নি) এবং **bitwise constness** (memory-র একটি bit-ও বদলায়নি)-এর পার্থক্য দেখায়।

---

## 144. What is a constructor member initializer list in C++?

Constructor-এর `:` এর পরের অংশ হলো **member initializer list** — এখানে member-গুলো **initialize** হয়, constructor body-তে শুধু **assign** হয়। পার্থক্যটি গুরুত্বপূর্ণ:

```cpp
class SlowPerson {
    string name;
    int age;
public:
    // ❌ body-তে assignment: name আগে default-construct হয় (empty string), তারপর আবার assign
    SlowPerson(const string& n, int a) {
        name = n;
        age = a;
    }
};

class Person {
    string name;
    int age;
public:
    // ✅ initializer list: name সরাসরি n দিয়ে একবারেই তৈরি হয়
    Person(const string& n, int a) : name(n), age(a) { }
};
```

### When is an initializer list mandatory?

নিচের ক্ষেত্রে constructor body-তে assign করা সম্ভব নয় — member-টিকে **তৈরির মুহূর্তেই** initialize করতে হয়:

1. **`const` member** — একবার তৈরি হলে আর assign করা যায় না।
2. **Reference member** (`T&`) — reference অবশ্যই তৈরির সময় bind হতে হয়।
3. **Default constructor নেই এমন class-type member।**
4. **Base class-এর parameterized constructor** — Java-র `super(...)`-এর সমতুল্য।

প্রথম তিনটির ক্ষেত্রে C++11 থেকে দুটি পথ আছে: member initializer list, অথবা declaration-এই **default member initializer** (যেমন `const int id = 5;`)। Constructor parameter থেকে value নিতে হলে initializer list-ই লাগে। চতুর্থটির (base class constructor-এ argument পাঠানো) জন্য initializer list একমাত্র উপায়।

```cpp
class Logger;

class Service : public BaseService {
    const int id;
    Logger& logger;
public:
    Service(int id, Logger& logger)
        : BaseService("service"),    // base constructor
          id(id),                    // const member
          logger(logger) { }         // reference member
};
```

### In what order are members initialized?

Member-গুলো initialize হয় **class-এ declare করার ক্রমে** — initializer list-এ লেখার ক্রমে নয়। এটি একটি সূক্ষ্ম bug-এর উৎস:

```cpp
class Range {
    int size;      // ১ম declare
    int start;     // ২য় declare
public:
    Range(int s) : start(s), size(start * 2) { }
    // ❌ size আগে initialize হয়, তখনও start-এ garbage value — size ভুল হবে
};
```

পূর্ণ ক্রম: virtual base class → direct base class (declaration ক্রমে) → member (declaration ক্রমে) → constructor body। Destruction ঠিক এর উল্টো ক্রমে হয়। Compiler `-Wreorder` warning দিয়ে এই অমিল ধরিয়ে দেয়।

### What does the `explicit` keyword do?

একটি argument নেওয়া constructor C++-এ implicit conversion হিসেবেও কাজ করে, যা অপ্রত্যাশিত code compile করিয়ে দেয়। `explicit` এটি বন্ধ করে:

```cpp
class Meters {
    double value;
public:
    explicit Meters(double v) : value(v) { }
};

void setHeight(Meters m) { }

setHeight(Meters(5.0));   // ✅
// setHeight(5.0);        // ❌ explicit না থাকলে 5.0 নীরবে Meters-এ রূপান্তরিত হতো
```

**নিয়ম:** single-argument constructor-কে সাধারণত `explicit` রাখুন, যদি না implicit conversion সত্যিই কাম্য হয় (যেমন `std::string`-এর `const char*` constructor)।

C++11 থেকে একটি constructor অন্য constructor-কেও initializer list-এ call করতে পারে (**delegating constructor**) — Java-র `this(...)`-এর মতো: `Person() : Person("Unknown", 0) { }`।

---

## 145. What is RAII, and how do smart pointers manage object ownership in C++?

**RAII (Resource Acquisition Is Initialization)** হলো C++-এর resource management-এর মূল নীতি: resource (memory, file, lock, socket) **constructor-এ acquire** করা হয় এবং **destructor-এ release** করা হয়। Object scope থেকে বের হলেই destructor স্বয়ংক্রিয়ভাবে চলে — normal return হোক বা exception — তাই resource leak হয় না।

```cpp
class FileHandle {
    FILE* file;
public:
    explicit FileHandle(const char* path) : file(fopen(path, "r")) {
        if (!file) throw runtime_error("Cannot open file");
    }
    ~FileHandle() { fclose(file); }                  // সবসময় চলবে

    FileHandle(const FileHandle&) = delete;          // copy বন্ধ (দেখুন প্রশ্ন ১৫৩)
    FileHandle& operator=(const FileHandle&) = delete;
};

void process() {
    FileHandle f("data.txt");
    riskyOperation();          // exception হলেও f-এর destructor চলবে, file বন্ধ হবে
}                              // scope শেষ → file বন্ধ
```

Java-র `try-with-resources` (দেখুন প্রশ্ন ৫৫) একই লক্ষ্য পূরণ করে, কিন্তু C++-এ RAII-এর জন্য কোনো বিশেষ syntax লাগে না — প্রতিটি local object-ই এভাবে কাজ করে। `std::vector`, `std::string`, `std::lock_guard` সবই RAII।

### What are `unique_ptr`, `shared_ptr`, and `weak_ptr`?

Smart pointer হলো raw pointer-এর RAII wrapper, যা heap object-এর **ownership** স্পষ্ট করে এবং `delete` স্বয়ংক্রিয়ভাবে করে:

| Smart pointer | Ownership | Copy করা যায়? | কখন delete হয় | Overhead |
|---|---|---|---|---|
| `unique_ptr<T>` | একক (exclusive) | না, শুধু move | Owner scope থেকে বের হলে | প্রায় শূন্য (raw pointer-এর সমান) |
| `shared_ptr<T>` | যৌথ (shared) | হ্যাঁ | শেষ owner শেষ হলে (reference count = 0) | Atomic reference count |
| `weak_ptr<T>` | কোনো ownership নেই | হ্যাঁ | — (object-কে বাঁচিয়ে রাখে না) | Control block-এ weak count |

```cpp
auto order = make_unique<Order>(101);          // unique owner
// auto copy = order;                          // ❌ copy নিষিদ্ধ
auto newOwner = move(order);                   // ✅ ownership হস্তান্তর, order এখন nullptr

auto config = make_shared<Config>();           // ref count = 1
{
    auto alias = config;                       // ref count = 2
}                                              // ref count = 1
```

**নিয়ম:** default হিসেবে `unique_ptr` ব্যবহার করুন; শুধু সত্যিকারের shared ownership দরকার হলে `shared_ptr`। `new` সরাসরি না লিখে `make_unique`/`make_shared` ব্যবহার করুন।

### How can `shared_ptr` leak memory, and how does `weak_ptr` fix it?

`shared_ptr` reference counting ব্যবহার করে, তাই প্রশ্ন ৫৭-এ আলোচিত **cyclic reference** সমস্যা এখানেও হয়:

```cpp
struct Employee;

struct Department {
    vector<shared_ptr<Employee>> employees;
};

struct Employee {
    shared_ptr<Department> dept;    // ❌ cycle: Department ↔ Employee
    // weak_ptr<Department> dept;   // ✅ non-owning back-reference cycle ভাঙে
};
```

দুটি object একে অপরকে `shared_ptr` দিয়ে ধরে রাখলে কোনোটির count কখনো 0 হয় না — leak। সমাধান: "child → parent" বা back-reference-কে `weak_ptr` বানানো। ব্যবহারের সময় `weak_ptr::lock()` একটি অস্থায়ী `shared_ptr` দেয় (object ইতিমধ্যে মুছে গেলে empty)।

---

## 146. What is the difference between `new`/`delete` and `malloc`/`free` in C++?

| বিষয় | `new` / `delete` | `malloc` / `free` |
|---|---|---|
| ধরন | C++ operator | C library function |
| Constructor/Destructor | `new` constructor call করে, `delete` destructor call করে | কোনোটিই call করে না — শুধু raw memory |
| Type safety | সঠিক type-এর pointer দেয় | `void*` দেয়, cast করতে হয় |
| Size | Compiler নিজেই হিসাব করে | `sizeof` দিয়ে নিজে দিতে হয় |
| ব্যর্থ হলে | `std::bad_alloc` exception throw করে | `NULL` return করে |
| Customization | Class-ভিত্তিক `operator new` overload করা যায় | করা যায় না |
| Array | `new T[n]` / `delete[]` | একই function, size গুণ করে |

```cpp
Person* p1 = new Person("Rahim");                            // memory + constructor
delete p1;                                                   // destructor + memory free

Person* p2 = (Person*) malloc(sizeof(Person));               // শুধু memory — object তৈরি হয়নি!
free(p2);                                                    // destructor চলেনি
```

`malloc` দিয়ে পাওয়া memory-তে `Person`-এর constructor চলে না, তাই এর `std::string` member-টিও তৈরি হয়নি — ব্যবহার করলে undefined behavior। OOP code-এ object তৈরিতে কখনো `malloc` ব্যবহার করা উচিত নয়।

### What happens if you mix them or mismatch `delete` and `delete[]`?

সবগুলোই **undefined behavior** (crash, heap corruption, বা নীরব leak):

```cpp
int* a = new int[10];
delete a;          // ❌ delete[] লাগত

Person* p = new Person("A");
free(p);           // ❌ new-এর সাথে delete লাগত, destructor-ও চলবে না

int* m = (int*) malloc(40);
delete m;          // ❌ malloc-এর সাথে free লাগত
```

**নিয়ম:** `new` ↔ `delete`, `new[]` ↔ `delete[]`, `malloc` ↔ `free` — জোড়া কখনো মেশাবেন না। আধুনিক C++-এ সবচেয়ে ভালো হলো নিজে `new`/`delete` না লেখা — `make_unique`, `make_shared`, `std::vector` ব্যবহার করা (দেখুন প্রশ্ন ১৪৫)।

---

## 147. What are the different cast operators in C++, and how does `dynamic_cast` work?

C++-এ চারটি named cast আছে, প্রতিটির উদ্দেশ্য আলাদা। পুরনো C-style cast `(T)x` এগুলোর যেকোনোটি নীরবে করে ফেলতে পারে, তাই বিপজ্জনক — named cast উদ্দেশ্য স্পষ্ট করে এবং code-এ খুঁজে পাওয়া সহজ।

| Cast | কাজ | Runtime check |
|---|---|---|
| `static_cast<T>` | Related type-এর মধ্যে conversion: numeric (`double` → `int`), upcast, **unchecked** downcast | নেই |
| `dynamic_cast<T>` | Polymorphic hierarchy-তে **নিরাপদ downcast** বা cross-cast | আছে (RTTI ব্যবহার করে) |
| `const_cast<T>` | `const`/`volatile` যোগ বা সরানো | নেই |
| `reinterpret_cast<T>` | Pointer/reference-কে unrelated type-এ, বা pointer ↔ integer রূপান্তর; রূপান্তরিত pointer দিয়ে object পড়লে সাধারণত strict aliasing ভাঙে (UB) — bit নিরাপদে reinterpret করতে `std::memcpy` বা C++20 `std::bit_cast` | নেই — সবচেয়ে বিপজ্জনক |

```cpp
class Animal { public: virtual ~Animal() = default; };
class Dog : public Animal { public: void bark() { cout << "Woof"; } };
class Cat : public Animal { };

Animal* a = new Cat();

Dog* d1 = static_cast<Dog*>(a);    // ⚠️ compile হয়, কিন্তু *a আসলে Cat → এই cast নিজেই undefined behavior
Dog* d2 = dynamic_cast<Dog*>(a);   // ✅ runtime check → nullptr
if (d2) d2->bark();
```

### How does `dynamic_cast` behave on failure?

- **Pointer cast** ব্যর্থ হলে `nullptr` return করে।
- **Reference cast** ব্যর্থ হলে `std::bad_cast` exception throw করে (reference null হতে পারে না)।
- Downcast বা cross-cast-এর জন্য `dynamic_cast`-এর source type **polymorphic** হতে হয় — base class-এ অন্তত একটি virtual function (সাধারণত virtual destructor) থাকতে হয়, কারণ runtime type information vtable-এর মাধ্যমে পাওয়া যায়। (Upcast-এর জন্য এই শর্ত নেই, তবে upcast এমনিতেই implicit, তাই সেখানে `dynamic_cast` লাগে না।)

Java-তে প্রতিটি downcast নিজেই `dynamic_cast`-এর মতো runtime-checked (ব্যর্থ হলে `ClassCastException`, দেখুন প্রশ্ন ১০৬)। C++-এ `static_cast` দিয়ে ভুল downcast কোনো error দেয় না — নীরবে undefined behavior।

### What is RTTI?

**RTTI (Run-Time Type Information)** হলো polymorphic object-এর actual type runtime-এ জানার mechanism। `dynamic_cast` এবং `typeid` এটি ব্যবহার করে:

```cpp
Animal* a = new Dog();
cout << typeid(*a).name();     // Dog-এর (compiler-নির্ভর) নাম
cout << (typeid(*a) == typeid(Dog));   // 1
```

ঘন ঘন `dynamic_cast`/`typeid` দিয়ে type check করা প্রায়ই design smell — Java-র `instanceof` chain-এর মতোই এটি polymorphism (virtual function) দিয়ে প্রতিস্থাপন করা উচিত (দেখুন প্রশ্ন ১৫৮)।

`const_cast` দিয়ে const সরিয়ে **মূলত const হিসেবে তৈরি** object-কে পরিবর্তন করা undefined behavior; এর বৈধ ব্যবহার শুধু const-incorrect পুরনো API-এর সাথে কাজ করার সময়।

---

## 148. What is name hiding in C++ inheritance?

C++-এ derived class যদি base class-এর কোনো function-এর **নামে** একটি function declare করে, তাহলে base-এর **ওই নামের সব overload** derived class-এর scope থেকে লুকিয়ে যায় — parameter আলাদা হলেও। এটি Java থেকে সম্পূর্ণ ভিন্ন আচরণ।

```cpp
class Printer {
public:
    void print(int x)    { cout << "int: " << x << endl; }
    void print(double x) { cout << "double: " << x << endl; }
};

class LabelPrinter : public Printer {
public:
    void print(const string& s) { cout << "label: " << s << endl; }
};

int main() {
    LabelPrinter lp;
    lp.print("Hello");      // ✅ label: Hello
    // lp.print(42);        // ❌ compile error — Printer::print(int) hidden!
    lp.Printer::print(42);  // ✅ explicitly qualify করলে চলে
}
```

C++ name lookup প্রথমে সবচেয়ে ভেতরের scope (`LabelPrinter`)-এ `print` নাম খোঁজে; পেয়ে গেলে base class-এ আর খোঁজে না, তারপর শুধু সেই scope-এর overload-গুলোর মধ্যে resolution করে।

### How do you bring hidden base overloads back?

`using` declaration দিয়ে base-এর সব overload derived scope-এ আনা যায়:

```cpp
class LabelPrinter : public Printer {
public:
    using Printer::print;                                   // ✅ base-এর সব print overload দৃশ্যমান
    void print(const string& s) { cout << "label: " << s << endl; }
};

LabelPrinter lp;
lp.print(42);       // int: 42
lp.print(3.5);      // double: 3.5
lp.print("Hi");     // label: Hi
```

### How does this differ from Java?

Java-তে subclass-এ একই নামের নতুন overload যোগ করলে parent-এর overload-গুলো hide হয় না — সব overload একসাথে দৃশ্যমান থাকে। C++-এ virtual function-এর ক্ষেত্রেও একই সমস্যা: base-এ `virtual void f(int)` ও `virtual void f(double)` থাকলে derived শুধু `f(int)` override করলে `f(double)` hide হয়ে যায় — তাই একটি overload override করলে `using Base::f;` লেখা একটি ভালো অভ্যাস।

---

## 149. What happens when virtual functions are called from constructors or destructors in C++?

C++ ও Java এখানে **বিপরীত** আচরণ করে। Java-তে parent constructor থেকে overridable method call করলে child-এর version চলে (দেখুন প্রশ্ন ১১২)। C++-এ base class-এর constructor/destructor চলার সময় object-এর dynamic type **base class-ই** ধরা হয়, তাই **base-এর version** চলে:

```cpp
class Base {
public:
    Base()          { cout << "Base ctor → "; init(); }
    virtual ~Base() { cout << "Base dtor → "; cleanup(); }
    virtual void init()    { cout << "Base::init" << endl; }
    virtual void cleanup() { cout << "Base::cleanup" << endl; }
};

class Derived : public Base {
    string name = "derived";
public:
    void init() override    { cout << "Derived::init " << name << endl; }
    void cleanup() override { cout << "Derived::cleanup" << endl; }
};

int main() {
    Derived d;
}
```

**Output:**

```text
Base ctor → Base::init
Base dtor → Base::cleanup
```

### Why does C++ behave this way?

Base constructor চলার সময় `Derived`-এর member (`name`) এখনো তৈরি হয়নি; base destructor চলার সময় সেগুলো ইতিমধ্যে ধ্বংস হয়ে গেছে। Derived version call করলে uninitialized/destroyed member ব্যবহার হতো। তাই C++ construction ও destruction-এর প্রতিটি ধাপে vptr-কে সেই মুহূর্তের class-এর vtable-এ সেট রাখে। Java এই নিরাপত্তা দেয় না — সেখানে child method চলে, কিন্তু field default value (`null`/`0`) দেখে।

Constructor থেকে **pure virtual** function call করলে (সরাসরি বা পরোক্ষভাবে) undefined behavior — সাধারণত "pure virtual function called" error দিয়ে program crash করে।

### Why should default arguments not be used with virtual functions?

Virtual function **runtime**-এ বাছাই হয়, কিন্তু default argument **compile time**-এ, pointer-এর static type দেখে বসানো হয়:

```cpp
class Shape {
public:
    virtual void draw(int scale = 1) { cout << "Shape " << scale << endl; }
};

class Circle : public Shape {
public:
    void draw(int scale = 10) override { cout << "Circle " << scale << endl; }
};

Shape* s = new Circle();
s->draw();      // Circle 1  ← Circle-এর function, কিন্তু Shape-এর default value!
```

**নিয়ম:** overriding function-এ base-এর default argument বদলাবেন না; সম্ভব হলে virtual function-এ default argument এড়িয়ে চলুন।

---

## 150. What is the difference between `struct` and `class` in C++, and how do static members work?

### What is the difference between `struct` and `class`?

C++-এ `struct` ও `class` প্রায় হুবহু একই — দুটিতেই constructor, method, virtual function, inheritance সব থাকতে পারে। পার্থক্য শুধু **default access**-এ:

| বিষয় | `struct` | `class` |
|---|---|---|
| Default member access | `public` | `private` |
| Default inheritance | `public` | `private` (দেখুন প্রশ্ন ১৪১) |

Convention হিসেবে: invariant ছাড়া plain data group-এর জন্য `struct` (`struct Point { int x, y; };`), আর encapsulation ও invariant-যুক্ত type-এর জন্য `class`।

### What is the size of an empty class?

```cpp
class Empty { };
cout << sizeof(Empty);           // 1 — 0 নয়!

class WithVirtual { virtual void f() { } };
cout << sizeof(WithVirtual);     // সাধারণত 8 (64-bit-এ) — hidden vptr-এর জন্য
```

C++ নিশ্চিত করে যে দুটি আলাদা object-এর address কখনো এক হবে না, তাই empty class-এর size অন্তত 1 byte। তবে empty class যখন **base class** হিসেবে ব্যবহার হয়, compiler সেই 1 byte বাদ দিতে পারে — একে **Empty Base Optimization (EBO)** বলে। Virtual function যোগ করলেই প্রতিটি object-এ একটি vptr যুক্ত হয় (দেখুন প্রশ্ন ১২৮)।

### How do static members work in C++?

```cpp
class Counter {
public:
    static int count;                       // declaration
    inline static int maxLimit = 100;       // C++17: class-এর ভেতরেই definition

    Counter() { ++count; }

    static int getCount() { return count; } // static member function
};

int Counter::count = 0;                     // non-inline static member: class-এর বাইরে একবার definition বাধ্যতামূলক

int main() {
    Counter a, b;
    cout << Counter::getCount();            // 2
}
```

- Static data member সব object-এর মধ্যে shared (Java-র static field-এর মতো, দেখুন প্রশ্ন ৬)।
- `inline` নয় এমন static data member (যেমন `count`) ব্যবহার করলে class-এর বাইরে (একটি `.cpp` file-এ) ঠিক একবার definition দিতে হয়, নাহলে **linker error** ("undefined reference") — এই নিয়ম C++17-এও বদলায়নি। C++17 শুধু একটি বিকল্প যোগ করেছে: member-টিকে `inline static` (বা `constexpr static`) declare করলে class-এর ভেতরেই definition দেওয়া যায় (যেমন `maxLimit`)।
- Static member function-এর `this` pointer নেই, তাই এটি non-static member access করতে পারে না, এবং `virtual` বা `const` হতে পারে না।

---

## 151. How do you define an interface in C++, and what is a pure virtual destructor?

### How do you create an interface in C++?

C++-এ `interface` keyword নেই। Interface তৈরি করা হয় এমন একটি class দিয়ে যার **সব function pure virtual** এবং কোনো data member নেই — সাথে একটি **virtual destructor**:

```cpp
class PaymentMethod {                       // Java-র interface-এর সমতুল্য
public:
    virtual ~PaymentMethod() = default;     // polymorphic delete নিরাপদ রাখতে (দেখুন প্রশ্ন ১৩০)
    virtual bool pay(double amount) = 0;
    virtual string name() const = 0;
};

class Logger {
public:
    virtual ~Logger() = default;
    virtual void log(const string& msg) = 0;
};

class CardPayment : public PaymentMethod, public Logger {   // একাধিক "interface" — নিরাপদ
public:
    bool pay(double amount) override { log("paying"); return true; }
    string name() const override { return "Card"; }
    void log(const string& msg) override { cout << msg << endl; }
};
```

যেহেতু interface class-এ কোনো state নেই, একাধিক interface থেকে multiple inheritance করলে diamond problem-এর data duplication সমস্যা হয় না (দেখুন প্রশ্ন ১৩১)।

### What is a pure virtual destructor, and why must it have a body?

কখনো একটি class-কে abstract বানাতে চাই, কিন্তু pure virtual বানানোর মতো স্বাভাবিক কোনো function নেই। তখন destructor-কে pure virtual করা হয়:

```cpp
class Shape {
public:
    virtual ~Shape() = 0;                   // pure virtual destructor → Shape abstract
    void describe() const { cout << "A shape" << endl; }
};

Shape::~Shape() { }                         // ✅ body অবশ্যই দিতে হবে

class Square : public Shape { };            // destructor implicitly তৈরি হয় → concrete
```

Body বাধ্যতামূলক, কারণ derived class-এর destructor শেষে সবসময় base-এর destructor call করে — body না থাকলে **linker error** হয়। এটি দেখায় যে pure virtual function-এরও body থাকতে পারে; `= 0` শুধু বলে "derived class-কে এটি override করতে হবে, এবং এই class instantiate করা যাবে না"। এমন body explicitly `Base::function()` লিখে call করা যায়।

---

## 152. How do templates provide compile-time polymorphism in C++, and what is CRTP?

**Template** হলো C++-এর parametric polymorphism (দেখুন প্রশ্ন ৩৭)। Compiler প্রতিটি ব্যবহৃত type-এর জন্য template থেকে আলাদা code তৈরি করে (**instantiation**), তাই কোন function চলবে তা compile time-এই নির্ধারিত — কোনো vtable lookup নেই।

```cpp
template <typename T>
T maxOf(T a, T b) {
    return (a > b) ? a : b;   // T-তে operator> থাকলেই চলবে — "compile-time duck typing"
}

maxOf(3, 7);              // maxOf<int> তৈরি হয়
maxOf(2.5, 1.5);          // maxOf<double> তৈরি হয়
maxOf<string>("a", "b");  // maxOf<string> তৈরি হয়
```

Java generics-এর সাথে পার্থক্য: Java-তে erasure-এর কারণে একটিই compiled code থাকে (দেখুন প্রশ্ন ১১৭); C++-এ প্রতিটি type-এর জন্য আলাদা code তৈরি হয়, primitive type-ও সরাসরি চলে, কিন্তু binary বড় হতে পারে (**code bloat**)।

### How do templates compare with virtual functions?

| বিষয় | Virtual function (runtime) | Template (compile time) |
|---|---|---|
| কখন resolve হয় | Runtime, vtable দিয়ে | Compile time |
| Performance | Indirect call, inline করা কঠিন | Direct call, inline করা যায় |
| একই container-এ ভিন্ন type | ✅ `vector<unique_ptr<Shape>>` | ❌ প্রতিটি type আলাদা |
| Common base class দরকার | হ্যাঁ | না |
| Error message | স্পষ্ট | লম্বা ও জটিল (C++20 concepts-এ উন্নত) |
| Binary size | ছোট | বড় হতে পারে |

C++20 **concepts** দিয়ে template-এর requirement স্পষ্টভাবে লেখা যায় — compile-time interface-এর মতো:

```cpp
template <typename T>
concept HasArea = requires(const T& shape) {
    { shape.area() } -> std::convertible_to<double>;
};

template <HasArea T>
void printArea(const T& shape) { cout << shape.area() << endl; }
```

### What is CRTP?

**CRTP (Curiously Recurring Template Pattern)** হলো এমন pattern যেখানে derived class নিজেকেই base template-এর argument হিসেবে দেয়: `class Square : public Shape<Square>`। এতে base class compile time-এই জানে derived type কী, তাই virtual function ছাড়াই "polymorphic" behavior পাওয়া যায় — একে **static polymorphism** বলে:

```cpp
template <typename Derived>
class Shape {
public:
    void printArea() const {
        // virtual dispatch ছাড়াই derived-এর function call
        cout << static_cast<const Derived*>(this)->area() << endl;
    }
};

class Square : public Shape<Square> {
    double side;
public:
    explicit Square(double s) : side(s) { }
    double area() const { return side * side; }
};

Square sq(4);
sq.printArea();    // 16 — vtable lookup নেই, inline করা সম্ভব
```

সীমাবদ্ধতা: `Shape<Square>` ও `Shape<Circle>` সম্পূর্ণ আলাদা type, তাই এদের একটি common container-এ রাখা যায় না। CRTP performance-critical library-তে (যেমন Eigen) এবং mixin-style code reuse-এ (যেমন `enable_shared_from_this`) ব্যবহৃত হয়।

---

## 153. Which special member functions does the compiler generate, and what do `= default` and `= delete` do?

C++ compiler প্রয়োজনে নিজে থেকে ছয়টি **special member function** তৈরি করে:

| Function | কখন implicitly তৈরি হয় |
|---|---|
| Default constructor `T()` | কোনো constructor user-declared না থাকলে |
| Destructor `~T()` | User-declared না থাকলে |
| Copy constructor `T(const T&)` | User-declared না থাকলে (move operation declare করলে deleted হয়ে যায়) |
| Copy assignment | User-declared না থাকলে (move operation declare করলে deleted হয়ে যায়) |
| Move constructor `T(T&&)` | শুধু যদি copy operation, move operation ও destructor — কোনোটিই user-declared না থাকে |
| Move assignment | Move constructor-এর একই শর্তে |

গুরুত্বপূর্ণ trap: **destructor নিজে লিখলে move operation আর implicitly তৈরি হয় না** — তখন move-এর জায়গায় নীরবে copy হয়, যা performance কমায়। এজন্যই Rule of Five (দেখুন প্রশ্ন ১৩৬)।

### What does `= default` do?

Compiler-generated version explicitly চাওয়ার জন্য — যখন অন্য কোনো declaration-এর কারণে সেটি আর implicitly তৈরি হতো না, বা intent স্পষ্ট করতে:

```cpp
class Point {
    int x = 0, y = 0;
public:
    Point(int x, int y) : x(x), y(y) { }
    Point() = default;                       // parameterized constructor থাকায় default আর তৈরি হতো না
    virtual ~Point() = default;              // virtual, কিন্তু body compiler-এর
    Point(const Point&) = default;
    Point& operator=(const Point&) = default;
};
```

### What does `= delete` do?

কোনো function-কে explicitly **নিষিদ্ধ** করে — call করলে compile error। সবচেয়ে common ব্যবহার **non-copyable class** তৈরি করা, যেমন unique resource-এর owner:

```cpp
class DatabaseConnection {
public:
    DatabaseConnection() = default;
    DatabaseConnection(const DatabaseConnection&) = delete;             // copy নিষিদ্ধ
    DatabaseConnection& operator=(const DatabaseConnection&) = delete;
    DatabaseConnection(DatabaseConnection&&) = default;                 // move অনুমোদিত
    DatabaseConnection& operator=(DatabaseConnection&&) = default;
};

DatabaseConnection a;
// DatabaseConnection b = a;      // ❌ compile error
DatabaseConnection c = std::move(a);   // ✅
```

`std::unique_ptr`, `std::thread`, `std::mutex` এভাবেই non-copyable। `= delete` সাধারণ function-এও ব্যবহার করা যায় — অবাঞ্ছিত implicit conversion আটকাতে:

```cpp
void setAge(int age) { }
void setAge(double) = delete;    // setAge(25.7) → compile error, নীরবে 25 হয়ে যাবে না
```

C++11-এর আগে একই কাজ copy constructor-কে `private` রেখে ও definition না দিয়ে করা হতো; `= delete` এর চেয়ে স্পষ্ট এবং error message ভালো দেয়।

---
