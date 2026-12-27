C++ classes quick reference
===========================

This document is a collection of design guidelines for C++ classes. It is intended to be used as a quick reference when designing new classes or refactoring old ones.
For brevity and simplicity of use, it does not discuss at length the *whys* of the guidelines, but instead presents references to further reading about the subject.

The guidelines cover C++98 to C++23, with notes on what C++26 changes. C++26 isn't published yet, so those notes are provisional.

Where advice depends on the version of the standard, notes that start with "Since" or "Until" give it for each version, newest first. "Since C++20" includes C++20, and "until C++20" means any version before C++20.


General class design guidelines
-------------------------------

When deciding how to design a C++ class, there are several considerations to take into account.

Treat class design as type design. Before defining a new type, be sure to consider all these issues: [Meyers05](#Meyers05) §19
- How should objects of your new type be created and destroyed?
- How should object initialization differ from object assignment?
- What does it mean for objects of your new type to be passed by value?
- What are the restrictions on legal values for your new type?
- Does your new type fit into an inheritance graph?
- What kind of type conversions are allowed for your new type?
- What operators and functions make sense for the new type?
- What standard functions should be disallowed?
- Who should have access to the members of your new type?
- What is the "undeclared interface" of your new type?
- How general is your new type?
- Is a new type really what you need?


### Interface vs. Implementation

A class's interface is made up of the public (and protected) functions and data members it exposes, including non-member functions.

A class's implementation is encapsulated within the class, and includes the private functions and data members.

When designing a class, follow the Law of Second Chances: [Sutter05](#Sutter05) §36
- The most important thing to get right is the interface. Everything else can be fixed later. Get the interface wrong and you may never be allowed to fix it.

When designing a class, follow the Dependency Inversion Principle (DIP) and prefer to provide [Abstract interfaces](#AbstractInterfaces): [Sutter05](#Sutter05) §36, [CoreGuidelines](#CoreGuidelines) [C.122](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-separation)
- High-level modules should not depend on low-level modules. Rather, both should depend upon abstractions.
- Abstractions should not depend upon details. Rather, details should depend upon abstractions.

Make interfaces easy to use correctly and hard to use incorrectly: [Meyers05](#Meyers05) §18
- Good interfaces are easy to use correctly and hard to use incorrectly. Strive for these characteristics in all interfaces.
- Ways to facilitate correct use include consistency in interfaces and behavioral compatibility with built-in types.
- Ways to prevent errors include creating new types, restricting operations on types, constraining object values, and eliminating client resource management responsibilities.

By default, all data members should be private (except if the class is an [Aggregate](#Aggregates)) and accessible only through member functions. [Sutter05](#Sutter05) §41, [CoreGuidelines](#CoreGuidelines) [C.9](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-private)

By default, classes should never provide functions that return handles to internal (private) members, allowing external code to modify them (even const is not safe because it can be cast away).
The exception is if compatibility with existing (legacy) code is necessary, and then the reasoning behind these exceptions should be clearly documented. [Sutter05](#Sutter05) §42


### Composition vs. Inheritance

Composition is to embed a member variable of one class within another class, and use the member in ways that make sense to the outer class (like providing pass-through functions to some of the inner class' interface).

Composition has meanings completely different from that of public inheritance. In the application domain, composition means "has-a", in the implementation domain, it means "is-implemented-in-terms-of". [Meyers05](#Meyers05) §38

Prefer composition to implementing [Base classes](#BaseClasses), it minimizes coupling. [Sutter02](#Sutter02) §23, [Sutter05](#Sutter05) §34


### Inheritance guidelines

Inheritance in C++ comes in three flavors:

1.  Public inheritance

    Public inheritance, models the "is-a", or "works-like-a" relationship. Everything that applies to base classes must also apply to derived classes, because every derived class object is a base class object. [Meyers05](#Meyers05) §32

    Names in derived classes hide names in base classes. Under public inheritance, this is never desirable. To make hidden names visible again, employ `using` declarations or forwarding functions. [Meyers05](#Meyers05) §33

2.  Private inheritance

    Private inheritance, models the "has-a", or "is-implemented-in-terms-of" relationship. It's usually inferior to composition, but it makes sense when a derived class needs access to protected base class members or needs to redefine inherited virtual functions. [Meyers05](#Meyers05) §39

    Unlike composition, private inheritance can enable the [Empty Base Optimization](#EBO). This can be important for library developers who strive to minimize object sizes. [Meyers05](#Meyers05) §39

    - **Since C++20:** Composition can do the same, if the member is declared `[[no_unique_address]]`.

3.  Protected inheritance

    Under protected inheritance, public members of the base class becomes protected under the derived class.

Use private inheritance instead of composition only when absolutely necessary, which means when: [Sutter99](#Sutter99) §24
- You need access to the class's protected members.
- You need to override a virtual function.
- The object needs to be constructed before other base sub-objects.

Never use public inheritance except to model true Liskov "is-a" and "works-like-a". All overridden member functions must require no more and promise no less. [Sutter99](#Sutter99) §22

Never inherit from a class that was not designed to be a base class.
To add more functionality to a concrete class, define free (non-member) functions to do the job instead, and put them in the same namespace as the class they are designed to extend. [Sutter05](#Sutter05) §35

When two similar concrete classes duplicate code, don't make one class the base class of the other. Instead, define a new abstract base class and make the two old classes inherit publicly from that. [Meyers96](#Meyers96) §33

Never inherit publicly only because it allows you to reuse common code in the base class! Instead, inherit because it allows the derived class to be reused by code that uses objects of the base class polymorphically.
Before object orientation, it has always been easy for new code to call existing code. Public inheritance specifically makes it easier for existing code to seamlessly and safely call new code. (So do templates, which provide static polymorphism that can blend well with dynamic polymorphism.) [Sutter99](#Sutter99) §22 [Sutter05](#Sutter05) §37

Both classes and templates support interfaces and polymorphism. Templates can be an alternative to implementing public inheritance (static polymorphism instead of dynamic). [Meyers05](#Meyers05) §41, [Sutter05](#Sutter05) §37
- For classes, interfaces are explicit and centered on function signatures. Polymorphism occurs at runtime through virtual functions.
- For template parameters, interfaces are implicit and based on valid expressions. Polymorphism occurs during compilation through template instantiation and function overloading resolution.
    - **Since C++20:** Concepts can make the interface of a template parameter explicit (see [C++ concepts](concepts.md)).

Differentiate between inheritance of interface and inheritance of implementation: [Stroustrup13](#Stroustrup13) §3.2.4, [Meyers05](#Meyers05) §34, [CoreGuidelines](#CoreGuidelines) [C.129](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-kind)
- Inheritance of interface is different from inheritance of implementation. Under public inheritance, derived classes inherit base class interfaces.
- Pure virtual functions specify inheritance of interface only.
- Simple (impure) virtual functions specify inheritance of interface plus inheritance of a default implementation.
- Non-virtual functions specify inheritance of interface plus inheritance of a mandatory implementation.

Inheritance should be used only when: [Sutter05](#Sutter05) §34, [CoreGuidelines](#CoreGuidelines) [C.120](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-domain)
-   You want to model substitutability (public inheritance).
-   You need to override a virtual function (non-public inheritance).
-   You need to access a protected member (non-public inheritance).
    This applies to protected member functions in general, and to protected constructors in particular.
-   You need to construct the used object before, or destroy it after, a base class.
    This can be necessary when the used class provides a lock of some sort, such as a critical section or a database transaction, which must cover the entire lifetime of another base sub-object.
-   You need to share a common virtual base class, or override the construction of a virtual base class (non-public inheritance).
    The first part applies if the using class has to inherit from one of the same virtual bases as the used class. If it does not, the second part may still apply: The most-derived class is responsible for initializing all virtual base classes, and so if you need to use a different constructor or different constructor parameters for a virtual base, then you must inherit.
-   You benefit from the [Empty Base Optimization](#EBO) and it matters to the program (non-public inheritance).
-   You need controlled polymorphism (non-public inheritance).
    Public inheritance should always model "is-a" as per the Liskov Substitution Principle (LSP).
    Non-public inheritance can express a restricted form of "is-a", even though most people identify "is-a" with public inheritance alone. Given `class Derived : private Base`, from the point of view of outside code, a Derived object "is-not-a" Base, and so of course can't be used polymorphically as a Base because of the access restrictions imposed by private inheritance.
    However, inside Derived's own member functions and friends only, a Derived object can indeed be used polymorphically as a Base (you can supply a pointer or reference to a Derived object where a Base object is expected), because members and friends have the necessary access.
    If instead of private inheritance you use protected inheritance, then the "is-a" relationship is additionally visible to further-derived classes, which means subclasses can also make use of the polymorphism.

Never override an inherited non-virtual function. [Meyers05](#Meyers05) §36

When overriding a virtual base class function: [Sutter05](#Sutter05) §38
- Make it clear that the function overrides another one:
    - **Since C++11:** Declare it `override` (see [override](#Override)). This implies `virtual`, which doesn't need to be repeated. [CoreGuidelines](#CoreGuidelines) [C.128](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-override)
    - **Until C++11:** Make the overriding function virtual as well.
- Make the overriding function respect the same pre- and post-conditions as the base class function. (overrides should never require more or provide less than the original function.)
- Never change the value of default arguments. [Meyers05](#Meyers05) §37, [CoreGuidelines](#CoreGuidelines) [C.140](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-virtual-default-arg)
- If the base class has multiple functions with the same name but different signatures, overriding just one hides all the others in the derived class. To bring them back into scope in the derived class, add a `using BaseClass::functionName` declaration in the derived class. [CoreGuidelines](#CoreGuidelines) [C.138](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-using)

Try to avoid multiple inheritance of more than one class that is not an [Abstract interface](#AbstractInterfaces). [Meyers05](#Meyers05) §40, [Sutter02](#Sutter02) §24, [Sutter05](#Sutter05) §36, [CoreGuidelines](#CoreGuidelines) [C.135](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-mi-interface)
- Multiple inheritance is more complex than single inheritance. It can lead to new ambiguity issues and to the need for virtual inheritance.
- Virtual inheritance imposes costs in size, speed, and complexity of initialization and assignment. It's most practical when virtual base classes have no data.
- Multiple inheritance does have legitimate uses. One scenario involves combining public inheritance from an Abstract interface class with private inheritance from a class that helps with implementation. [Stroustrup13](#Stroustrup13) §21.3


<a name="MemberVsNonMember"></a>
### Member and friend functions vs. non-member, non-friend functions

Non-member, non-friend functions improve encapsulation by minimizing dependencies. Whenever possible, prefer making functions non-member non-friends. [Stroustrup13](#Stroustrup13) §16.3.2, [Meyers05](#Meyers05) §23, [CoreGuidelines](#CoreGuidelines) [C.4](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-member)

Always define a non-member function in the same namespace as its related class to make the association explicit. [Stroustrup13](#Stroustrup13) §16.3.2, [Sutter05](#Sutter05) §57, [CoreGuidelines](#CoreGuidelines) [C.5](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-helper)

If you need type conversions on all parameters to a function (including the one that would otherwise be pointed to by the `this` pointer), the function must be a non-member. [Meyers05](#Meyers05) §24, [CoreGuidelines](#CoreGuidelines) [C.161](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ro-symmetric)

The standard requires that the binary operators `=` (assignment), `->` (member access), `[]` (array subscription), and the n-ary `()` (function call) operator, must be members, and that the class-specific operators `new`, `new[]`, `delete`, and `delete[]` must be static members.

Use the following algorithm for determining whether a function should be a member and/or friend [Sutter05](#Sutter05) §44, [Sutter99](#Sutter99) §20:

    If: The function is required by the standard to be a member:
    
        Make it a member.
    
    Else if any of:
        a) The function needs a different type as its left-hand argument (as do `operator>>` and `operator<<`, for example).
        b) The function needs type conversions on its leftmost argument.
        c) The function can be implemented using the class's public interface alone:
    
        Make it a non-member (and friend if needed in cases a) and b) ).
    
        If it needs to behave virtually:
    
            Add a virtual member function to provide the virtual behavior, and implement the non-member in terms of that.
    
    Else:
    
        Make it a member.
    

### Exception guarantees

Provide the strongest possible exception guarantee for each function, and document it. A function can usually offer a guarantee no stronger than the weakest guarantee of the functions it calls. [Meyers05](#Meyers05) §29, [Sutter02](#Sutter02) §22, [Sutter05](#Sutter05) §71

Never make exception safety an afterthought. Exception safety affects a class's design. It is never "just an implementation detail". [Sutter99](#Sutter99) §5

Observe the canonical exception-safety rules: [Sutter99](#Sutter99) §8-18

1. Never allow an exception to escape from a destructor or from an overloaded `operator delete` or `operator delete[]`; write every destructor and deallocation function as though it had an exception specification that allows no exceptions. [CoreGuidelines](#CoreGuidelines) [E.16](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#re-never-fail)

    - **Since C++11:** That specification is `noexcept`. It is the default for `operator delete` and `operator delete[]`, which don't need to declare it. It is also the default for destructors, unless a member or a base class has a destructor that may throw. [CoreGuidelines](#CoreGuidelines) [C.37](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-dtor-noexcept)
    - **Until C++11:** That specification is `throw()`.

2. Always use the [RAII Idiom](#RAII) to isolate resource ownership and management. [CoreGuidelines](#CoreGuidelines) [E.6](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#re-raii) [R.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-raii)

3. In each function, take all the code that might emit an exception and do all that work safely off to the side. Only then, when you know that the real work has succeeded, should you modify the program state (and clean up) using only non-throwing operations.


<a name="NoFailGuarantee"></a>
#### No-fail Guarantee

The No-fail Guarantee is the strongest: The function simply cannot fail. The caller doesn't need to check for any errors.
A prerequisite for any destructor, deallocation function or `swap` function. [CoreGuidelines](#CoreGuidelines) [E.16](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#re-never-fail)


<a name="StrongGuarantee"></a>
#### Strong Guarantee

The Strong Guarantee is to ensure that failure leaves the program in the (visible) state it was before the call, (unwinding back to that state if necessary) so that nothing has changed in case of failure.
The immediate caller should check for failures (if it can handle them correctly on that level) but doesn't need to worry about having changed state just by making the failed call.

The Strong Guarantee can often be implemented via copy-and-swap, but the Strong Guarantee is not practical for all functions. [Meyers05](#Meyers05) §29

Instead of copy-and-swap, consider a utility template for the Strong Guarantee:

    template <typename T>
    T& strong_assign(T& dest, T src) {
        using std::swap;
        swap(dest, src);
        return dest;
    }

Both need a `swap` that provides the [No-fail Guarantee](#NoFailGuarantee). Swapping containers with different allocators can be undefined (see [Containers](stl.md#Containers)).


<a name="BasicGuarantee"></a>
#### Basic Guarantee

The Basic Guarantee is to ensure that the function either totally succeeds and reaches the intended target state, or it fails and leaves the program in state that is valid (but not predictable).
The caller needs to check the state on failure and handle it appropriately.

Anything less than the Basic Guarantee is to be considered a bug!


### Coding style

Avoid using leading underscore to indicate private members. Names that begin with an underscore followed by a capital letter, and names that contain two underscores in a row, are always reserved for the compiler and the standard library. Other names with a leading underscore are only reserved in the global namespace, so they are allowed for members but easy to get wrong. [Sutter05](#Sutter05) §0

Keep a class and its non-member function interface in the same namespace. Keep classes and functions in different namespaces if they are not specifically intended to work together. Especially important for templated functions or operators. [Sutter05](#Sutter05) §57 §58, [CoreGuidelines](#CoreGuidelines) [C.5](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-helper) [C.168](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ro-namespace)


Class types
-----------

C++ classes come in many flavors, and depending on which one you want to implement, different rules apply. Without being clear about what type of class you want, you are not likely to implement it correctly. [Sutter05](#Sutter05) §32

A class should neatly fall into one of the categories below. If it doesn't it is probably a sign that the class is doing too much and should be divided into multiple classes.


<a name="ValueClasses"></a>
### Value classes

Value classes are intended to be used as concrete classes, not as base classes. They should be modeled after built-in types and usually be instantiated on the stack or as directly held members of other classes. When applicable, prefer value classes over more complicated classes and over plain data structures. [Stroustrup13](#Stroustrup13) §3.2.1 §16.3, [Sutter05](#Sutter05) §32, [CoreGuidelines](#CoreGuidelines) [C.10](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-concrete)

Example: `std::vector`

If all data members already have value semantics and manage their own resources, such as `std::string` and `std::vector`, the compiler-generated functions are correct. Don't write any of them (the rule of zero). [CoreGuidelines](#CoreGuidelines) [C.20](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-zero)

**Example implementation:**

    class ValueClass {
    private:
        std::string name_;
        std::vector<int> values_;
    public:
        // Only the functions that use the members
        // No virtual functions!
    };

If the class has to manage something by itself, it needs functions of its own:

- **Since C++11:** Define or delete all of the copy operations, the move operations and the destructor (the rule of five). [CoreGuidelines](#CoreGuidelines) [C.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-five)
- **Until C++11:** Define or disable both copy operations, and define the destructor (the rule of three). [Sutter05](#Sutter05) §52

**Example implementation:**

    // C++11 version
    class ValueClass {
    public:
        // Default constructor: Public
        ValueClass() { /*...*/ }
    
        // Copy constructor: Public and non-virtual
        ValueClass(const ValueClass& rhs) { /*...*/ }
    
        // Copy assignment operator with value semantics: Public and non-virtual
        ValueClass& operator=(const ValueClass& rhs) { /*...*/ return *this; }
    
        // Move constructor: Public and non-virtual
        ValueClass(ValueClass&& rhs) noexcept { /*...*/ }
    
        // Move assignment operator: Public and non-virtual
        ValueClass& operator=(ValueClass&& rhs) noexcept { /*...*/ return *this; }
    
        // Destructor: Public and non-virtual [Meyers05] §7
        ~ValueClass() { /*...*/ }
    
        // No virtual functions!
    };
    
    // C++98 version
    class ValueClass {
    public:
        // Default constructor: Public
        ValueClass() { /*...*/ }
    
        // Copy constructor: Public and non-virtual
        ValueClass(const ValueClass& rhs) { /*...*/ }
    
        // Copy assignment operator with value semantics: Public and non-virtual
        ValueClass& operator=(const ValueClass& rhs) { /*...*/ return *this; }
    
        // Destructor: Public and non-virtual [Meyers05] §7
        ~ValueClass() { /*...*/ }
    
        // No virtual functions!
    };

Never use a value class as a base class! [Sutter05](#Sutter05) §35


<a name="Aggregates"></a>
#### Aggregates

Aggregates are a special case of [Value classes](#ValueClasses) that also have:
- No private or protected non-static data members.
- No virtual functions.

The other requirements depend on the version:

- **Since C++20:** No user-declared or inherited constructors, not even deleted or defaulted ones. Base classes must be public and non-virtual. Default member initializers are allowed.
- **Since C++17, until C++20:** No user-provided, `explicit` or inherited constructors. Base classes must be public and non-virtual. Default member initializers are allowed.
- **Since C++14, until C++17:** No user-provided or `explicit` constructors and no base classes. Default member initializers are allowed.
- **Since C++11, until C++14:** No user-provided or `explicit` constructors, no base classes and no default member initializers.
- **Until C++11:** No user-declared constructors and no base classes.

They hold a collection of values, and don't pretend to encapsulate or provide any behavior. C-style `struct`s are Aggregates in C++. So are arrays.

Examples: `std::array`, `std::div_t`

**Example implementation:**

    struct Aggregate {
        std::string member1;
        SomeClass member2;
    };

By default, reserve usage of the `struct` keyword for Aggregates, because it requires no extra syntax for them and makes the intent clear. [CoreGuidelines](#CoreGuidelines) [C.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-struct) [C.8](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-class)

Aggregates can be instantiated with curly braces:

- **Since C++20:** The members can be named, in the order they are declared (designated initializers). Members that are left out get their default values.
- **Until C++20:** The values must be listed in the order the members are declared. Only the last ones can be left out.

**Example:**

    Aggregate a1 = {};
    
    // C++20 version
    Aggregate a2 = {.member1 = "one", .member2 = SomeClass()};
    
    // C++98 version
    Aggregate a2 = {"one", SomeClass()};


#### POD-structs

POD-structs (Plain Old Data) are classes that can be shared with C code, and copied with functions such as `std::memcpy`. The requirements depend on the version:

- **Since C++20:** The term is deprecated, together with `std::is_pod`, because it combines two separate properties. Check the one that you need. A class that is shared with C code must have *standard layout* (`std::is_standard_layout`). A class that is copied with `std::memcpy` must be *trivially copyable* (`std::is_trivially_copyable`). C++26 also deprecates `std::is_trivial`. [CoreGuidelines](#CoreGuidelines) [C.90](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-memset), [cppreference](#cppreference) [`std::is_pod`](https://en.cppreference.com/cpp/types/is_pod) [`std::is_trivial`](https://en.cppreference.com/cpp/types/is_trivial)
- **Since C++11, until C++20:** A POD-struct is trivial and has standard layout, and so are all its non-static data members (`std::is_pod`). It doesn't have to be an [Aggregate](#Aggregates). [Stroustrup13](#Stroustrup13) §8.2.6
- **Until C++11:** A POD-struct is an [Aggregate](#Aggregates) without reference members, a user-defined assignment operator or a user-defined destructor. All its non-static data members must be of POD types.

**Example implementation:**

    struct PodStruct {
        int member1;
        AnotherPodStruct member2[3];
    };

POD-structs are typically compatible with C-style `struct`s.


<a name="BaseClasses"></a>
### Base classes

Base classes are the building blocks of class hierarchies. They establish interfaces through virtual functions. They are usually instantiated dynamically on the free store or heap as part of a concrete derived class object, and used via a (smart) pointer. They should be used to represent concepts with inherent hierarchical structure. [Stroustrup13](#Stroustrup13) §3.2.4, [CoreGuidelines](#CoreGuidelines) [C.120](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-domain)

**Example implementations:**

    // C++11 version
    class BaseClass {
    public:
        // Destructor allowing polymorphic deletion
        virtual ~BaseClass() = default;
    
        // Non-virtual functions, defining interface
    protected:
        // Default constructor, called by derived classes
        BaseClass() = default;
    
        // Copy constructor, protected to prevent accidental slicing
        BaseClass(const BaseClass&) = default; // or delete to disable
    
        // Copy assignment operator, protected to prevent accidental slicing
        BaseClass& operator=(const BaseClass&) = default; // or delete to disable
    
        // Move constructor, protected to prevent accidental slicing
        BaseClass(BaseClass&&) = default; // or delete to disable
    
        // Move assignment operator, protected to prevent accidental slicing
        BaseClass& operator=(BaseClass&&) = default; // or delete to disable
    private:
        // Virtual functions (protected if needed), defining implementation details
    };
    
    // C++98 version
    class BaseClass {
    public:
        // Destructor allowing polymorphic deletion
        virtual ~BaseClass() {}
    
        // Non-virtual functions, defining interface
    protected:
        // Default constructor, called by derived classes
        BaseClass() {}
    private:
        // Copy constructor not implemented to disable copying, preventing accidental slicing
        BaseClass(const BaseClass&);
    
        // Copy assignment operator not implemented to disable copying, preventing accidental slicing
        BaseClass& operator=(const BaseClass&);
    
        // Virtual functions (protected if needed), defining implementation details
    };

Base classes with a high cost of change should have public functions that are non-virtual rather than (non-pure) virtual.
Virtual functions should be made private, or protected if derived classes need to be able to call them (see [NVI](#NVI)). Destructors are an exception to this rule. [Sutter05](#Sutter05) §39

Base classes should always be abstract if they don't need to be used as leaf classes in an inheritance hierarchy.
If a Base class is concrete because some aspects of it require it to be, while it's also used to implement common functionality of derived classes, separate out the common parts into an abstract Base class and make the original Base class inherit from that along with the other leaf classes. [Meyers96](#Meyers96) §33

Normally, Base class destructors should be public and virtual. To prevent polymorphic deletion through Base class pointers, make the destructor non-virtual and protected. [Sutter02](#Sutter02) §27, [CoreGuidelines](#CoreGuidelines) [C.35](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-dtor-virtual)

Not all Base classes are designed to be used polymorphically. Examples are the standard container types. As a result, they don't need virtual destructors. [Meyers05](#Meyers05) §7


<a name="AbstractInterfaces"></a>
### Abstract interfaces

Abstract interfaces are classes made up entirely of (pure) virtual functions and containing no state. Usually they don't have any member function implementations. [CoreGuidelines](#CoreGuidelines) [C.121](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-abstract) [I.25](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ri-abstract)

**Implementation:**

    // C++11 version
    class Interface {
    public:
        // Public virtual destructor to allow polymorphic deletion. [Sutter02] §27
        virtual ~Interface() = default;
    
        // Only pure virtual interface functions.
        virtual SomeType interfaceFunction() = 0;
    protected:
        // Default constructor, called by derived classes
        Interface() = default;
    
        // Copy and move operations, protected to prevent accidental slicing (or delete them to disable copying)
        Interface(const Interface&) = default;
        Interface& operator=(const Interface&) = default;
        Interface(Interface&&) = default;
        Interface& operator=(Interface&&) = default;
    
        // No data members!
    };
    
    // C++98 version
    class Interface {
    public:
        // Public virtual destructor to allow polymorphic deletion. [Sutter02] §27
        virtual ~Interface() {}
    
        // Only pure virtual interface functions.
        virtual SomeType interfaceFunction() = 0;
    protected:
        // Default constructor, called by derived classes
        Interface() {}
    
        // Copy operations, protected to prevent accidental slicing (or make them private and don't implement them to disable copying)
        Interface(const Interface&) {}
        Interface& operator=(const Interface&) { return *this; }
    
        // No data members!
    };


### Traits classes

Traits classes are templates that carry information about types. They contain only typedefs and static functions, and have no modifiable state or virtual functions.
Traits classes make information about types available during compilation (as opposed to virtual functions or function pointers).
In conjunction with overloading, traits classes make it possible to perform compile-time if...else tests on types. [Meyers05](#Meyers05) §47, [Sutter02](#Sutter02) §4 [Sutter05](#Sutter05) §32

> Think of a trait as a small object whose main purpose is to carry information used by another object or algorithm to determine "policy" or "implementation details"
> -- <cite>Bjarne Stroustrup</cite>

Traits classes can solve the problem of generalizing functions on different types when templates alone aren't sufficient (because of different behavior) and you cannot use class polymorphism (because the types are primitive).
Traits classes rely on explicit template specialization for different types.

Examples: `std::iterator_traits`, `std::numeric_limits`

Write your own traits classes for properties that the standard library doesn't know about. For everything else:

- **Since C++20:** Use the traits classes in `<type_traits>`. Choose between overloads with concepts (see [C++ concepts](concepts.md)), and between code paths inside a function with `if constexpr`. C++26 adds reflection (`<meta>`), which can answer questions that no traits class covers, such as which members a class has. [P2996](https://wg21.link/p2996)
- **Since C++17, until C++20:** Use the traits classes in `<type_traits>`. Choose between overloads with `std::enable_if`, and between code paths inside a function with `if constexpr`.
- **Since C++11, until C++17:** Use the traits classes in `<type_traits>`. Choose between overloads with `std::enable_if`, or by passing an object of type `std::true_type` or `std::false_type`.
- **Until C++11:** Use a library, or write the traits classes yourself as in the example below.

**Example implementations:**

    // Traits class template to determine if a type is void
    template <typename T>
    struct is_void {
       static const bool value = false;
    };
    
    // Template specialization for void
    template <>
    struct is_void<void> {
        static const bool value = true;
    };
    
    bool t = is_void<void>::value; // true
    bool f = is_void<int>::value;  // false


<a name="FunctorClasses"></a>
### Functor classes

A functor is a class modeled after function pointers. The convention in STL is to pass functors by value. Therefore, they should be lightweight and have valid copy-semantics. They also need to be monomorphic, i.e. not use virtual functions.
State and polymorphism can be implemented using the [Pimpl idiom](#Pimpl). [Meyers01](#Meyers01) §38

Functors that are predicates (i.e. return `bool` or something that can be implicitly converted into `bool`) should be pure functions, i.e. they should always return the same value for the same input values. State that doesn't change, such as a limit to compare with, is fine.
Define `operator()` `const` for predicates, since some uses require it. The result must also not depend on mutable data members, static objects or global objects that change between the calls.
The C++ standard doesn't guarantee that predicates with changing state will work with standard algorithms, which can copy them freely! [Meyers01](#Meyers01) §39 [Sutter02](#Sutter02) §3, [algorithms.requirements](https://eel.is/c++draft/algorithms.requirements)

How to define functors, so that they can be used in as many contexts as possible, depends on the version:

- **Since C++17:** Use lambda expressions, or standard functors without a type argument such as `std::less<>`, for most functors. A functor class needs no special typedefs. `std::not_fn` negates any functor, and `std::unary_function` and `std::binary_function` are gone. The typedefs `argument_type`, `first_argument_type`, `second_argument_type` and `result_type` in the standard functors are deprecated, and were removed in C++20. [CoreGuidelines](#CoreGuidelines) [F.11](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-lambda), [cppreference](#cppreference) [`std::less`](https://en.cppreference.com/cpp/utility/functional/less) [`std::not_fn`](https://en.cppreference.com/cpp/utility/functional/not_fn) [`std::unary_function`](https://en.cppreference.com/cpp/utility/functional/unary_function)
- **Since C++11, until C++17:** Use lambda expressions to define most functors with a much terser and more convenient syntax. `std::unary_function` and `std::binary_function` have been deprecated. Instead, adaptable function objects can be created from functors using the `std::function` template. [Stroustrup13](#Stroustrup13) §11.4 §44.2.3, [CoreGuidelines](#CoreGuidelines) [F.11](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-lambda)
- **Until C++11:** Make functors adaptable, because they can be used in many more contexts than functors that are not. Making them adaptable simply means to define some of the typedefs `argument_type`, `first_argument_type`, `second_argument_type`, and `result_type`. The conventional way to do so is to inherit from `std::unary_function` or `std::binary_function`, depending on if the functor takes one or two arguments. These base structs are templates, taking either two or three types. The last one is the return type of `operator()`, the first one(s) are its argument type(s). When the input parameters are `const` and not pointers, it is conventional to strip off const qualifiers for these types, while for pointers the `const` should be kept. Adaptable functors do not define more than one `operator()` function. [Meyers01](#Meyers01) §40

If the functor has to call itself:

- **Since C++23:** Use a lambda expression with an explicit object parameter, `[](this const auto& self, int n) -> int { ... }`, and call `self(n - 1)` (see [Deducing this](#DeducingThis)). [P0847](https://wg21.link/p0847)
- **Until C++23:** Write a functor class and call `(*this)(n - 1)`. Since C++11, a lambda expression can also call a `std::function` variable that it is stored in and captures by reference, but then a copy of the `std::function` still calls the original variable.

**Example implementations:**

    // Lightweight predicate functor
    // C++14 version
    auto predicate = [](const auto& value) { return value.fulfillsPredicate(); };
    
    // C++11 version
    template <typename T>
    class Predicate {
    public:
        bool operator()(const T& value) const
        { return value.fulfillsPredicate(); }
    };
    
    // C++98 version
    template <typename T>
    class Predicate : public std::unary_function<T, bool> {
    public:
        bool operator()(const T& value) const
        { return value.fulfillsPredicate(); }
    };
    
    // Heavy polymorphic functor implemented using [Pimpl]
    // The implementation class, holding state
    // C++11 version
    template <typename T>
    class FunctorImpl {
    public:
        FunctorImpl() = default;
        virtual ~FunctorImpl() = default; // Polymorphic classes need virtual destructors
    
        virtual void operator()(const T& value) const
        { ... }
    protected:
        // Copy and move operations, protected to prevent accidental slicing
        FunctorImpl(const FunctorImpl&) = default;
        FunctorImpl& operator=(const FunctorImpl&) = default;
        FunctorImpl(FunctorImpl&&) = default;
        FunctorImpl& operator=(FunctorImpl&&) = default;
    private:
        // Some heavy state
        Widget w_;
    };
    
    // C++98 version
    template <typename T>
    class FunctorImpl {
    public:
        FunctorImpl() {}
        virtual ~FunctorImpl() {} // Polymorphic classes need virtual destructors
    
        virtual void operator()(const T& value) const
        { ... }
    protected:
        // Copy operations, protected to prevent accidental slicing
        FunctorImpl(const FunctorImpl& rhs)
            : w_(rhs.w_)
        {}
    
        FunctorImpl& operator=(const FunctorImpl& rhs)
        {
            w_ = rhs.w_;
            return *this;
        }
    private:
        // Some heavy state
        Widget w_;
    };
    
    // The actual functor used
    // C++11 version
    template <typename T>
    class Functor {
    public:
        explicit Functor(std::shared_ptr<const FunctorImpl<T>> pimpl)
            : pimpl_(std::move(pimpl))
        {}
    
        void operator()(const T& value) const
        { pimpl_->operator()(value); }
    private:
        std::shared_ptr<const FunctorImpl<T>> pimpl_; // Shared by all copies of the functor
    };
    
    // C++98 version
    template <typename T>
    class Functor : public std::unary_function<T, void> {
    public:
        explicit Functor(const FunctorImpl<T>* pimpl)
            : pimpl_(pimpl)
        {}
    
        void operator()(const T& value) const
        { pimpl_->operator()(value); }
    private:
        const FunctorImpl<T>* pimpl_; // Not owned, must exist as long as any copy of the functor
    };

To accept a functor as argument, a function needs to be defined as a template:

    // C++20 version
    template <typename F>
        requires std::invocable<F&, int> // The compiler checks that the functor can be called with an int
    void foo(F functor)
    { std::invoke(functor, 1); }
    
    // C++98 version
    template <typename F>
    void foo(F functor)
    { functor(1); }

Such a function can accept both function pointers (`&fun`) and functors (`fun()`).

- **Since C++11:** It can also accept lambdas (`[](int n){ ... }`).

If the function can't be a template, for example because it is virtual, accept a type that can hold any functor with the right signature:

- **Since C++26:** Use `std::function_ref` if the functor is only called before the function returns. It doesn't own the functor, so never store it. To store the functor, use `std::copyable_function`, or [`std::move_only_function`](#MoveOnlyFunction) if it doesn't need to be copied. [cppreference](#cppreference) [`std::function_ref`](https://en.cppreference.com/cpp/utility/functional/function_ref) [`std::copyable_function`](https://en.cppreference.com/cpp/utility/functional/copyable_function)
- **Since C++23, until C++26:** Use [`std::move_only_function`](#MoveOnlyFunction), or `std::function` if the functor needs to be copied.
- **Since C++11, until C++23:** Use `std::function`. It only accepts functors that can be copied.
- **Until C++11:** Use a function pointer, or an [Abstract interface](#AbstractInterfaces) with a virtual `operator()`.


<a name="MoveOnlyFunction"></a>
#### std::move_only_function

To store a functor that can't be copied, for example a lambda that has captured a `std::unique_ptr`:

- **Since C++23:** Use `std::move_only_function`. It can only be moved, so it accepts functors that `std::function` doesn't. [P0288](https://wg21.link/p0288), [cppreference](#cppreference) [`std::move_only_function`](https://en.cppreference.com/cpp/utility/functional/move_only_function)
- **Since C++11, until C++23:** Use `std::function`, and capture a `std::shared_ptr` instead.

Take it by value and move it into the member, as you would with a `std::unique_ptr`. [CoreGuidelines](#CoreGuidelines) [F.18](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-consume)

**Example:**

    // C++23 version
    class Button {
    public:
        void onClick(std::move_only_function<void()> callback)
        { callback_ = std::move(callback); }
    
        void click()
        {
            if (callback_) // Calling an empty std::move_only_function is undefined
                callback_();
        }
    private:
        std::move_only_function<void()> callback_;
    };
    
    std::unique_ptr<Connection> connection = connect();
    button.onClick([connection = std::move(connection)] { connection->send("clicked"); });
    
    // C++11 version
    class Button {
    public:
        void onClick(std::function<void()> callback)
        { callback_ = std::move(callback); }
    
        void click()
        {
            if (callback_) // Calling an empty std::function throws std::bad_function_call
                callback_();
        }
    private:
        std::function<void()> callback_;
    };
    
    std::shared_ptr<Connection> connection = connect();
    button.onClick([connection] { connection->send("clicked"); });

It also differs from `std::function` in these ways:

- `const`, `&&` and `noexcept` can be part of its signature, and the functor must then support them. `std::move_only_function<void() const>` doesn't accept a functor that changes itself when it is called. A `const std::function<void()>` can be called even if its functor does.
- Use `std::move_only_function<void() &&>` for a callback that must only be called once. It has to be called as an rvalue, but that doesn't empty it. Move it out of the member first: `if (auto callback = std::exchange(callback_, nullptr)) std::move(callback)();`.
- After you have moved from it, it may or may not be empty. Assign to it before you use it again.


<a name="ExceptionClasses"></a>
### Exception classes

Exception classes can be implemented to define domain-specific exceptions. [CoreGuidelines](#CoreGuidelines) [E.14](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#re-exception-types)

Exceptions should be thrown by value and be caught by (const) reference. If re-thrown, it should be done with `throw;` [Meyers96](#Meyers96) §13, [Sutter05](#Sutter05) §73, [CoreGuidelines](#CoreGuidelines) [E.15](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#re-exception-ref)

**Example implementation:**

    class ExceptionClass : public std::exception {
    public:
        // No-fail constructor
        ExceptionClass() {}
    
        // No-fail copy constructor (throwing from this would abort the program!) [Sutter05] §32
        ExceptionClass(const ExceptionClass& rhs) : std::exception(rhs) {}
    
        // Destructor
        // C++11 version
        ~ExceptionClass() = default; // noexcept by default
    
        // C++98 version
        ~ExceptionClass() throw() {} // The destructor of std::exception is declared throw(), so this one must be too
    
        // Virtual functions, often implements Cloning and the Visitor Pattern [Sutter05] §54
    };


### Policy classes

Policy classes (normally templates) are fragments of pluggable behavior. They are not usually instantiated standalone but as a base or member of another class. They may or may not have state or virtual functions.

In brief, policy-based class design fosters assembling a class (called the *host*) with complex behavior out of many little classes (called *policies*), each of which takes care of only one behavioral or structural aspect. As the name suggests, a policy establishes an interface pertaining to a specific issue.
You can implement policies in various ways as long as you respect the policy interface.

Because you can mix and match policies, you can achieve a combinatorial set of behaviors by using a small core of elementary components.

**Example implementation:**

    // Policy class for using std::cout to print a message
    class OutputPolicyWriteToCout {
    protected:
        template <typename MessageType>
        void print(MessageType const& message) const
        { std::cout << message << std::endl; }
    };
    
    // Policy class for the "Hello World!" message in English
    class LanguagePolicyEnglish {
    protected:
        std::string message() const
        { return "Hello, World!"; }
    };
    
    // Policy class for the "Hello World!" message in German
    class LanguagePolicyGerman {
    protected:
        std::string message() const
        { return "Hallo Welt!"; }
    };
    
    // Host class, accepting two different policies
    template <typename OutputPolicy, typename LanguagePolicy>
    class HelloWorld : private OutputPolicy, private LanguagePolicy {
        using OutputPolicy::print;
        using LanguagePolicy::message;
    public:
        // Behavior member function
        void run() const
        { print(message()); } // Two policy member functions
    };
    
    typedef HelloWorld<OutputPolicyWriteToCout, LanguagePolicyEnglish> HelloWorldEnglish;
    typedef HelloWorld<OutputPolicyWriteToCout, LanguagePolicyGerman> HelloWorldGerman;
    
    void print() {
        HelloWorldEnglish hello_world;
        hello_world.run(); // prints "Hello, World!"
    
        HelloWorldGerman hello_world2;
        hello_world2.run(); // prints "Hallo Welt!"
    }


### Mixin classes

A C++ mixin class is a template class that is parameterized on its [Base class](#BaseClasses), implementing some specific fragment of functionality. It is intended to be composed with other classes.

- **Since C++23:** An explicit object parameter doesn't replace this kind of mixin, which inherits from the class that it extends. It can replace mixins that are base classes of the class that they extend (see [CRTP](#CRTP)). [P0847](https://wg21.link/p0847)

**Example implementation:**

    class ConcreteMessage {
    public:
        void print()
        { std::cout << "Hello!"; }
    };
    
    template <typename T>
    class BoldMixin : public T {
    public:
        void print()
        {
            std::cout << "<b>";
            T::print();
            std::cout << "</b>";
        }
    };
    
    template <typename T>
    class ItalicMixin : public T {
    public:
        void print()
        {
            std::cout << "<i>";
            T::print();
            std::cout << "</i>";
        }
    };
    
    ItalicMixin<BoldMixin<ConcreteMessage> > italicAndBold; // The space in "> >" is only needed until C++11
    italicAndBold.print(); // Prints the concrete message in italic and bold.


### Ancillary classes

Ancillary classes support specific [idioms](#CppIdioms). They should be easy to use correctly and hard to use incorrectly.


Class-related keywords, attributes, and identifiers
---------------------------------------------------

The following is a summary of the important class-related keywords in C++.


### class, struct, union

`class`, `struct` and `union` are all keywords used to define C++ classes.

For a class defined using `class`, the default member access level is `private`.

For a class defined using `struct`, the default member access level is `public`.

For a class defined using `union`, the default member access level is `public`. It cannot contain virtual functions, and cannot use inheritance.
It is specifically used for declaring variables that can hold data of different types, one at a time, using the same portion of memory (its size is at least the size of the biggest data member).

- **Since C++17:** Prefer `std::variant`. It keeps track of which type it holds, and destroys the old value when it gets a new one. For unions, the rules below since C++11 still apply. [CoreGuidelines](#CoreGuidelines) [C.181](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ru-naked)
- **Since C++11:** A union can have static data members, and data members of any non-reference type. If one of them has a constructor, copy operation, move operation or destructor that isn't trivial, such as `std::string`, the corresponding function of the union is deleted unless you write it. You must then create and destroy the data member yourself.
- **Until C++11:** A union cannot have static data members. Its data members cannot have constructors, copy operations or destructors that aren't trivial. POD types are always allowed.


### public, protected, private

These keywords may refer to class member access levels, or the form of inheritance used.

- `public` members are part of the class's interface and can be accessed by anyone.
- `protected` members are part of the class's interface only to classes that inherit from it.
- `private` members are accessible only to the class itself.

`protected` is no more encapsulated than public! (see `using`). [Meyers05](#Meyers05) §22

Declare data members `private`. It gives clients syntactically uniform access to data, affords fine-grained access control, allows invariants to be enforced, and offers class authors implementation flexibility. Don't declare data members `protected`. [Stroustrup13](#Stroustrup13) §20.5, [Meyers05](#Meyers05) §22, [CoreGuidelines](#CoreGuidelines) [C.9](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-private) [C.133](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-protected)


<a name="Const"></a>
### const

Use `const` proactively, it makes code simpler to understand. Declare class member functions `const` whenever possible. Avoid `const` pass-by-value parameters in function declarations though, it is equivalent and cleaner to omit it. Still, declare the same parameter `const` in the function definition if applicable, it can catch unintended changes to the parameter inside the function. [Meyers05](#Meyers05) §3, [Sutter05](#Sutter05) §15, [CoreGuidelines](#CoreGuidelines) [Con.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconst-immutable) [Con.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconst-fct)

When const and non-const member functions have essentially identical implementations, code duplication can be avoided:

- **Since C++23:** Write one function that works for both, with an explicit object parameter (see [Deducing this](#DeducingThis)). [P0847](https://wg21.link/p0847)
- **Until C++23:** Let the non-const version call the const version. [Meyers05](#Meyers05) §3


### virtual

`virtual` declares a function overrideable in a derived class. Accessing an object's virtual function through a base class pointer will invoke the most derived version of that function.

A "pure virtual" function is one declared as `virtual void f() = 0;` and forces derived classes to provide an implementation if they are not to be abstract classes themselves.

`virtual` can also be used before the name of the base class in a derived class definition to implement virtual inheritance, solving the diamond inheritance problem of having multiple base class versions of the same function.
Under virtual inheritance, a copy of the base class will not be included in the derived class and accessed directly. Instead, it will contain a (virtual) pointer to the base class so that further derived classes can inherit from multiple classes with the same base, and not get multiple, ambiguous implementations of inherited functions.
The constructor of a virtual base class is called by the most derived class. Calls to it in the member initializer lists of the classes in between are ignored. [cppreference](#cppreference) [Virtual base classes](https://en.cppreference.com/cpp/language/derived_class#Virtual_base_classes)


<a name="Override"></a>
### override

- **Since C++11:** The identifier `override` is used to explicitly declare that a virtual function in a derived class overrides a base class implementation. This is useful (especially in large class hierarchies) because there are many subtle ways to accidentally not override a base class function. With `override` the compiler will catch these errors. [Stroustrup13](#Stroustrup13) §20.3.4.1, [Meyers14](#Meyers14) §12


### final

- **Since C++11:** The identifier `final` is used to explicitly declare that a function cannot be overridden in derived classes. `final` may also be applied to a class, in which case the class is prohibited from being used as a base class. Use `final` only sparingly, when it reflects a semantic need. [Stroustrup13](#Stroustrup13) §20.3.4.2, [CoreGuidelines](#CoreGuidelines) [C.139](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-final)


<a name="Explicit"></a>
### explicit

Prevents implicit type conversions. By default, always use it on constructors that can be called with exactly one argument, except the copy and move constructors. [Sutter05](#Sutter05) §40, [CoreGuidelines](#CoreGuidelines) [C.46](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-explicit)

- **Since C++20:** `explicit(condition)` prevents implicit type conversions only if the condition is true. This is useful in class templates.
- **Since C++11:** Also use it on conversion operators, and consider it for constructors that take any other number of arguments. Without it, a call such as `foo({1, 2})` can convert the values to a class with a constructor that takes two arguments.


### static

The `static` keyword has multiple uses in C++, which can lead to a bit of confusion:

- Used before a variable or free function declaration at file scope, it defines internal linkage. The variable or function acts like a global, but only within that file.
- Used before a variable or function inside a class, it defines one shared copy of that member by all instances of a class. A variable is normally initialized where it is defined, in a .cpp file, but it can have an initializer inside the class in these cases:
    - **Since C++17:** It is declared `inline` or `constexpr`. It then needs no definition outside the class.
    - **Since C++11, until C++17:** It is declared `constexpr`, or it is `const` and has an integral or enumeration type. It still needs a definition in a .cpp file if its address is used, for example by a reference parameter.
    - **Until C++11:** It is `const` and has an integral or enumeration type. It still needs a definition in a .cpp file if its address is used, for example by a reference parameter.
- Used before a variable inside a function, that variable retains its state between function calls.
- A globally declared anonymous union must be declared static.


### using

Introduces a name that is declared elsewhere into the declarative region where the `using` declaration appears. A class definition is a scope, so `using` declarations inside a class definition only apply within that class.

`using` can be used to expose protected members of base classes as public members in derived classes:

    class Base {
    protected:
        int foo; // Base::foo is protected
    };
    
    class Derived : public Base {
    public:
        using Base::foo; // Derived::foo is public
    };


### inline

Functions declared `inline` can be defined in several .cpp files, as long as all definitions are the same. This is needed for functions defined in header files, except for templates and functions defined inside a class.
`inline` is also a hint to the compiler to replace calls to the function with a copy of the function body, but the compiler makes that decision for itself, for all functions. Inlining can optimize performance while avoiding code repetition.

- **Since C++17:** Variables, including static data members, can also be declared `inline`, so that they can be defined in a header file.

Limit most inlining to small, frequently called functions. This facilitates debugging and binary upgradability, minimizes potential code bloat, and maximizes the chances of greater program speed. [CoreGuidelines](#CoreGuidelines) [F.5](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-inline)
Don't second-guess the compiler and declare functions `inline` prematurely. Modern compilers do inlining automatically for most small functions not explicitly declared inline.
Don't declare function templates inline just because they appear in header files. [Meyers05](#Meyers05) §30


### template

When declaring template parameters, `class` and `typename` are interchangeable. Use `typename` to identify nested dependent type names, except in base class lists or as a base class identifier in a member initialization list. [Meyers05](#Meyers05) §42

In derived class templates, refer to names in base class templates via a `this->` prefix, via `using` declarations, or via an explicit base class qualification. [Meyers05](#Meyers05) §43


### friend

The `friend` keyword can be used to override access restrictions for other classes or functions.

**Example:**

    class Foo {
    private:
        int data;
    
        friend class Bar;      // Bar will be able to access Foo::data
        friend int Baz::fun(); // Baz::fun() (not Baz in general) will be able to access Foo::data
        friend void ::fun();   // The global fun() will be able to access Foo::data
    };

It is common to use friend functions for operator overloading, where an overloaded operator must have access to the internals of the classes that are arguments to the operator.


### operator

`operator` is not a standalone keyword, but prefix to a function name defining an overloaded operator (e.g. `Foo operator+(Foo &other);`). This name is nothing more than a glorified function name, and the function may in fact be called using it normally, but also allows it to be used with a corresponding C++ operator's syntax (see [Operators](#Operators)).


### throw

An exception specification that uses `throw`, such as `void foo() throw(std::bad_alloc);`, causes the compiler to inject implicit try/catch blocks around the function body to enforce via run-time checking that the function does in fact throw only the specified exceptions. As a rule of thumb, never ever use it! [Meyers96](#Meyers96) §14, [Sutter05](#Sutter05) §75, [CoreGuidelines](#CoreGuidelines) [E.30](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#re-specifications)

- **Since C++20:** These exception specifications are gone. Use `noexcept` instead of the empty one, `throw()`, and remove the others. [cppreference](#cppreference) [`noexcept`](https://en.cppreference.com/cpp/language/noexcept_spec)
- **Since C++17, until C++20:** Only `throw()` is left. It is deprecated and means the same as `noexcept`, so use that instead. [cppreference](#cppreference) [`noexcept`](https://en.cppreference.com/cpp/language/noexcept_spec)
- **Since C++11, until C++17:** These exception specifications are deprecated (but not the `throw` keyword itself). The `noexcept` keyword was added to supersede `throw()`. The exception below for virtual functions still applies. [cppreference](#cppreference) [`throw`](https://en.cppreference.com/cpp/language/except_spec)
- **Until C++11:** The only exception is if you are forced to use it when overriding a base class virtual function that uses it and you cannot remove that too. In that case, use the identical exception specification for the overriding function. [Meyers96](#Meyers96) §14, [Sutter05](#Sutter05) §75


### noexcept

- **Since C++17:** `noexcept` is part of the function's type. A pointer to a `noexcept` function can't point to a function that may throw.
- **Since C++11:** The `noexcept` keyword declares that the function (sometimes conditionally) will not throw exceptions. `noexcept` functions are more optimizable than non-`noexcept` functions and clearly communicates intent to clients. `noexcept` is particularly valuable for the move operations, `swap`, memory deallocation functions, and destructors. Declaring a function `noexcept` makes it hard to remove that promise later, without breaking client code. Use it only when willing to commit to a `noexcept` implementation over the long term. [Meyers14](#Meyers14) §14, [CoreGuidelines](#CoreGuidelines) [F.6](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-noexcept) [C.66](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-move-noexcept) [C.85](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-swap-noexcept)


### nodiscard

- **Since C++20:** The attribute can explain the warning: `[[nodiscard("reason")]]`.
- **Since C++17:** The `[[nodiscard]]` attribute encourages the compiler to issue a warning if the return value of a function declared with it is discarded. It is good practice to use it for potentially expensive functions or functions whose names can be confusing (e.g. a member function `.empty()`). It is not good practice to use it for functions whose return values are routinely ignored (e.g. assignment operators). Use `std::ignore` to turn off warnings if needed in specific places.


### delete

- **Since C++11:** The keyword `delete` is used to explicitly mark functions as deleted. This is primarily useful to disable compiler-generated constructors, but can also be used inside and outside classes to prevent functions to be called through implicit type conversions. [Meyers14](#Meyers14) §11, [CoreGuidelines](#CoreGuidelines) [C.81](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-delete)
- **Until C++11:** Declare the functions private and don't implement them. This only works for member functions. [Meyers05](#Meyers05) §6


### default

- **Since C++20:** The comparison operators can also be declared `default` (see [Relational operators](#RelationalOperators)).
- **Since C++11:** The keyword `default` is used to enable compiler-generated functions in cases where they would otherwise be deleted. This is often used to allow the default copy operations when providing user-defined move operations. For future compatibility it should also be used on classes declaring a destructor or only one of the copy operations to allow both copy operations. A base class with a virtual destructor doesn't get move operations either. Declare them `default` too if derived classes should be able to move the base class part, and make both the copy and move operations protected, because public ones allow slicing (see [Base classes](#BaseClasses)). [Meyers14](#Meyers14) §17, [CoreGuidelines](#CoreGuidelines) [C.67](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-virtual) [C.80](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-eqdefault)

**Example:**

    // C++11 version
    class Uncopyable {
    public:
        Uncopyable() = default; // Not generated when a copy constructor is declared
        Uncopyable(const Uncopyable&) = delete;
        Uncopyable& operator=(const Uncopyable&) = delete;
    
        bool takesInt(int number);
        bool takesInt(char) = delete;
        bool takesInt(bool) = delete;
        bool takesInt(double) = delete;
    };
    
    // C++98 version
    class Uncopyable {
    public:
        Uncopyable() {} // Not generated when a copy constructor is declared
        bool takesInt(int number);
    private:
        // Not implemented
        Uncopyable(const Uncopyable&);
        Uncopyable& operator=(const Uncopyable&);
    
        bool takesInt(char);
        bool takesInt(bool);
        bool takesInt(double);
    };


<a name="ReferenceQualifiers"></a>
Reference qualifiers
--------------------

Class member functions can behave differently for lvalue and rvalue objects:

- **Since C++23:** If the implementations are essentially identical, write one function with an explicit object parameter (see [Deducing this](#DeducingThis)). [P0847](https://wg21.link/p0847)
- **Since C++11:** Class member functions may be declared with reference qualifiers. This makes it possible to limit a function's accessibility to lvalue or rvalue objects. [Meyers14](#Meyers14) §12

**Example:**

    class Widget {
    public:
        // C++23 version
        template <typename Self>
        void doWork(this Self&& self); // Self is Widget& or const Widget& for an lvalue, Widget or const Widget for an rvalue
    
        // C++11 version
        void doWork() &;  // Called when *this is an lvalue
        void doWork() &&; // Called when *this is an rvalue
    };
    
    Widget w;
    w.doWork(); // w is an lvalue, calls & version
    
    Widget makeWidget();
    makeWidget().doWork(); // the returned object is an rvalue, calls && version


<a name="DeducingThis"></a>
Deducing this
-------------

A member function can take the object that it is called on as an explicit parameter. If the type of that parameter is deduced, one function can handle const and non-const objects, lvalues and rvalues, and objects of derived classes:

- **Since C++23:** Declare the first parameter with `this`, for example `void f(this auto&& self)`. This is an explicit object parameter, and the feature is often called "deducing this" after the paper that introduced it. The call is still `x.f()`. [P0847](https://wg21.link/p0847), [cppreference](#cppreference) [Explicit object member functions](https://en.cppreference.com/cpp/language/member_functions#Explicit_object_member_functions)
- **Until C++23:** Use the older techniques under [What it replaces](#DeducingThisReplaces).

Don't use it for a function that only needs a `const` version. An ordinary `const` member function says the same thing more clearly, and it isn't a template.


### Choosing the parameter type

- `this auto&& self`: For a function that should work for several kinds of objects. Write it as `template <typename Self>` and `this Self&& self` if the function needs the name of the type, for example in `std::forward<Self>(self)`.
- `this T self`: For a function that needs its own copy of the object, or if the object is small and cheap to copy.
- `this const T& self`: Works like an ordinary `const` member function, so prefer that. The difference is that a pointer to it is an ordinary function pointer (see [Limits](#DeducingThisLimits)).

**Example:**

    struct Point {
        int x;
        int y;
    
        // C++23 version
        Point translated(this Point self, int dx, int dy)
        {
            self.x += dx; // Changes the copy, not the object that the function is called on
            self.y += dy;
            return self;
        }
    
        // C++98 version
        Point translated(int dx, int dy) const
        {
            Point result(*this);
            result.x += dx;
            result.y += dy;
            return result;
        }
    };


<a name="DeducingThisReplaces"></a>
### What it replaces

- Overloads with the same code for const and non-const objects (see [const](#Const) and [operator[]](#IndexOperator)).
- Overloads with the same code for lvalue and rvalue objects (see [Reference qualifiers](#ReferenceQualifiers)).
- Base class templates that only exist to call functions in the derived class (see [CRTP](#CRTP), which also lists what still needs CRTP).
- Functor classes that only exist because the function calls itself (see [Functor classes](#FunctorClasses)).

**Example: One function for all kinds of objects**

    class Message {
    public:
        // C++23 version
        template <typename Self>
        auto&& text(this Self&& self)
        { return std::forward<Self>(self).text_; }
    
        // C++11 version
        std::string& text() & { return text_; }
        const std::string& text() const & { return text_; }
        std::string&& text() && { return std::move(text_); }
        const std::string&& text() const && { return std::move(text_); }
    
        // C++98 version
        std::string& text() { return text_; }
        const std::string& text() const { return text_; }
    private:
        std::string text_;
    };

**Example: Recursive lambda**

    // C++23 version
    auto factorial = [](this const auto& self, int n) -> int {
        return n <= 1 ? 1 : n * self(n - 1);
    };
    
    // C++98 version
    struct Factorial {
        int operator()(int n) const
        { return n <= 1 ? 1 : n * (*this)(n - 1); }
    };
    Factorial factorial;

Take the lambda by reference, as here, if it has captures. With `this auto self`, each call copies them. Give the return type, because it can't be deduced from an expression that contains the recursive call.


### Returning members

The return type decides what the caller gets when the object is an rvalue, for example in `makeMessage().text()`:

- `auto&&` with `std::forward<Self>(self).member`: An rvalue reference, so that the member is moved instead of copied. `auto& text = makeMessage().text();` doesn't compile.
- `auto&` with `self.member`: An lvalue reference. `auto& text = makeMessage().text();` compiles, but refers to an object that has been destroyed. Overloads without reference qualifiers, such as `operator[]` in the standard containers, have the same problem.
- `auto`: A new object, which is always safe to keep. With `std::forward<Self>(self).member`, it is moved from an rvalue object and copied from an lvalue object.

The references are only valid as long as the object. `const auto&` and `auto&&` can still bind to the rvalue reference, and they don't extend the lifetime of the object.

Use `std::forward_like<Self>()` for something that the object owns but that isn't a direct member, for example `std::forward_like<Self>(*self.pointer)` or `std::forward_like<Self>(self.vector[i])`. There, `std::forward<Self>(self)` still gives an lvalue, and a pointer also loses the `const` of the object. [cppreference](#cppreference) [`std::forward_like`](https://en.cppreference.com/cpp/utility/forward_like)


<a name="DeducingThisLimits"></a>
### Limits

- The function can't be `virtual` or `static`, and it can't have `const`, `volatile`, `&` or `&&` after its parameters. A lambda can't be `mutable` or `static`. [cppreference](#cppreference) [Explicit object member functions](https://en.cppreference.com/cpp/language/member_functions#Explicit_object_member_functions)
- There is no `this` in the function body, and members must be accessed through `self`, as in `self.member` and `self.function()`.
- `&T::f` is an ordinary function pointer, so call it with `f(x, 1)`, not `(x.*f)(1)`. `std::invoke()` works for both kinds of pointers. If the type of `self` is deduced, the pointer must be given a type, for example `void (*f)(T&, int) = &T::f;`. [cppreference](#cppreference) [Explicit object member functions](https://en.cppreference.com/cpp/language/member_functions#Explicit_object_member_functions)


### Pitfalls

- `self` can be an object of a derived class. If the derived class has a member with the same name, `self.member` finds that one. Write `self.Base::member` to always use the member of the base class. [P0847](https://wg21.link/p0847) §4.2.4
- If a class inherits privately from the base class and makes the function available with a `using` declaration, the function can't access the members of the base class through `self`. Use an ordinary member function if that has to work. [P0847](https://wg21.link/p0847) §4.2.5
- The type of `self` is the static type of the object expression. In a call through a `Base&`, it is `Base`, even if the object is of a derived class. It is therefore not a replacement for virtual functions.
- A function with a deduced `self` is a template. It must normally be defined in the header, and the compiler generates one function for each type of `self`, including each derived class.

**Example:**

    struct Base {
        int value = 1;
    
        int found(this const auto& self) { return self.value; }
        int own(this const auto& self) { return self.Base::value; }
    };
    
    struct Derived : Base {
        int value = 2; // Hides Base::value
    };
    
    Derived d;
    d.found(); // Returns 2, the member of Derived
    d.own();   // Returns 1, the member of Base
    
    const Base& b = d;
    b.found(); // Returns 1, because self is a const Base&


Functions with special semantics
--------------------------------

Functions that tie in to built-in features of C++ require extra special care because they will be expected to work in certain ways. If implemented well, they will make classes much more powerful, but if implemented badly they have the potential to cause unexpected or undefined behavior.


### Special member functions

The special member functions require special treatment because they will be implemented by the compiler if you do not provide an implementation of your own. Therefore, they should not be implemented if the default compiler implementation is correct, but this choice should always be documented to assure users of your class that you know this is the case and didn't just forget about it. Explicitly disallow the use of compiler-generated functions you do not want. [Meyers05](#Meyers05) §5 §6

- **Since C++11:** There are six of them: the default constructor, the destructor, the copy constructor, the copy assignment operator, the move constructor and the move assignment operator. Use the keyword `default` to document that the default implementation is correct. Declare the functions you do not want public and deleted. [Meyers14](#Meyers14) §11 §17, [CoreGuidelines](#CoreGuidelines) [C.80](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-eqdefault) [C.81](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-delete)
- **Until C++11:** There are four of them: the default constructor, the destructor, the copy constructor and the copy assignment operator. Document in a comment that the default implementation is correct. Declare the functions you do not want private and provide no implementation. [Meyers05](#Meyers05) §6

**Example:**

    // C++11 version
    class X {
    public:
        X() = default; // Not generated when a copy constructor is declared
        X(const X&) = delete;
        X& operator=(const X&) = delete;
    };
    
    // C++98 version
    class X {
    public:
        X() {} // Not generated when a copy constructor is declared
    private:
        X(const X&);            // Not implemented
        X& operator=(const X&); // Not implemented
    };

#### Constructor

For an [Exception class](#ExceptionClasses):
- Make sure that it can't fail.

For a [RAII class](#RAII):
- Allocate the resource in it (or do setup for lazy allocation later).

The default constructor is the one that takes no arguments. If possible, one should be defined by the class (must be done explicitly if other constructors are defined) because otherwise the class will not be usable in arrays or with all standard container functions, and in virtual base classes the lack of one means that all derived classes must explicitly define all the base class's arguments. [Meyers96](#Meyers96) §4, [CoreGuidelines](#CoreGuidelines) [C.43](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-default0)

The default constructor only has to leave the object in a partially formed state, i.e. a state from which assignment and destruction is valid. [Stepanov09](#Stepanov09) §1.5

If the constructor can take exactly one argument (default values may allow this for multi-argument constructors), use the `explicit` keyword to prevent implicit type conversion (almost always unwanted). See [explicit](#Explicit) for other constructors and for conversion operators. [Stroustrup13](#Stroustrup13) §16.2.6, [Meyers96](#Meyers96) §5, [Sutter05](#Sutter05) §40, [CoreGuidelines](#CoreGuidelines) [C.46](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-explicit)

Initialize using the initialization list rather than in the constructor body, except if you perform unmanaged resource acquisition (such as `new` expressions not immediately passed to a smart pointer). [Meyers05](#Meyers05) §4, [Sutter02](#Sutter02) §18 [Sutter05](#Sutter05) §9 §48, [CoreGuidelines](#CoreGuidelines) [C.49](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-initialize)

- **Since C++11:** If every constructor gives a member the same value, use a default member initializer in the class instead, such as `int count_ = 0;`. [CoreGuidelines](#CoreGuidelines) [C.48](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-in-class-initializer) [C.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-default)

Always initialize arguments in the initialization list in the same order as they are declared in the class. [Meyers05](#Meyers05) §4, [Sutter05](#Sutter05) §47, [CoreGuidelines](#CoreGuidelines) [C.47](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-order)

Always avoid calling virtual functions in constructors. [Sutter05](#Sutter05) §49, [CoreGuidelines](#CoreGuidelines) [C.82](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-ctor-virtual)

Prevent possible resource leaks in constructors by catching all possible exceptions during allocation and releasing previously allocated resources. The destructor will not be called if the constructor fails. [Meyers96](#Meyers96) §10 [Sutter02](#Sutter02) §18

Constructor function try blocks (i.e. `try`/`catch` around the initialization list + body) are useful to translate exceptions thrown by any sub-object constructor into a different exception, but they must (re)throw something. They are not useful for any other type of function. [Sutter02](#Sutter02) §18

If the class legally can have "optional" members that may throw during construction but should not prevent class construction:

- **Since C++17:** Declare them as `std::optional<T>`, and create the values inside a `try` block in the constructor body.
- **Until C++17:** Use the [Pimpl Idiom](#Pimpl) to group such individual members. [Sutter02](#Sutter02) §18

Making the constructor(s) private prevents object instantiation. A function made `friend` of the class, or defined `static` in the class, will be allowed to access the private constructor and can therefore be useful as a means to control object instantiation, by holding static instances inside it. [Meyers96](#Meyers96) §26

- **Since C++11:** A constructor that takes a single argument of type `std::initializer_list<>` is called an initializer-list constructor. It is used to construct objects when using a `{}`-list as its initializer value (with other types of construction it cannot be called). If a class is a container, give it an initializer-list constructor. [CoreGuidelines](#CoreGuidelines) [C.103](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rcon-init)
  During constructor overload resolution, braced initializers are matched to `std::initializer_list` parameters if at all possible, even if other constructors offer seemingly better matches. An example of where the choice can make a significant difference is creating a `std::vector<numeric type>` with two arguments. This also means that adding a `std::initializer_list` constructor overload can break client code that used braced initializers to call another constructor.
  A variable declared `auto` and using `=` and braced initializers, such as `auto x = {1};`, will be a `std::initializer_list<T>`. Without `=`, as in `auto x{1};`, it will have the type of the value between the braces, and there can only be one value. [Stroustrup13](#Stroustrup13) §17.3.4, [Meyers14](#Meyers14) §7


#### Destructor

For a [Value class](#ValueClasses):
- Make public.
- Make non-virtual.

For a [Base class](#BaseClasses):
- Implementation depends on if clients should be able to delete polymorphically using a pointer to the base class or not. [Meyers05](#Meyers05) §7, [Sutter02](#Sutter02) §27, [Sutter05](#Sutter05) §50, [CoreGuidelines](#CoreGuidelines) [C.35](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-dtor-virtual) [C.127](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-dtor)
    - Make public and virtual to allow polymorphic deletion.
    - Make protected and non-virtual to prevent it. Don't make private, because the destructors of derived classes must be able to call it.
- If a class has any virtual functions, choose one of these two. Never make its destructor public and non-virtual. [Stroustrup13](#Stroustrup13) §20.4, [Meyers05](#Meyers05) §7, [CoreGuidelines](#CoreGuidelines) [C.35](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-dtor-virtual) [C.127](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-dtor)
- Thinking in the future tense, it's usually best to prefer allowing polymorphic deletion, even if it is not currently required. [Meyers96](#Meyers96) §32

For a [RAII class](#RAII):
- Release the resource in it if still allocated.

Destructors need to release resources allocated by the class in order to prevent leaks. [Meyers96](#Meyers96) §9, [CoreGuidelines](#CoreGuidelines) [C.31](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-dtor-release)

Destructors must always provide the [No-fail Guarantee](#NoFailGuarantee). If a destructor calls a function that may throw, always wrap the call in a try/catch block that prevents the exception from escaping. [Stroustrup13](#Stroustrup13) §13.2 [Meyers05](#Meyers05) §8, [Meyers96](#Meyers96) §11, [Sutter02](#Sutter02) §19 [Sutter05](#Sutter05) §51, [CoreGuidelines](#CoreGuidelines) [C.36](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-dtor-fail)

- **Since C++11:** A destructor is `noexcept` by default, unless a member or a base class has a destructor that may throw, which makes it `noexcept(false)`. Use the `noexcept` keyword if in doubt about a member or a base class, but not on every destructor, as that would only be clutter. [Meyers14](#Meyers14) §14, [CoreGuidelines](#CoreGuidelines) [C.37](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-dtor-noexcept)

If you write the destructor, you probably need to explicitly write or disable the copy constructor and copy assignment operator. [Sutter05](#Sutter05) §52, [CoreGuidelines](#CoreGuidelines) [C.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-five)

- **Since C++11:** If you write the destructor and want to support default copy operations, declare them using `default` to make the class future-proof, as automatic generation of them has been deprecated. The move operations are not generated at all, so declare them using `default` too if you want them. In a base class with virtual functions, make all of them protected to prevent slicing. [Meyers14](#Meyers14) §17, [CoreGuidelines](#CoreGuidelines) [C.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-five) [C.67](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-virtual)

Always avoid calling virtual functions in destructors. [Sutter05](#Sutter05) §49, [CoreGuidelines](#CoreGuidelines) [C.82](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-ctor-virtual)

A destructor implies changing state outside of the object being destroyed. If the object is performing resource allocation, then the compiler generated/supplied member functions will be wrong!


#### Copy constructor

For a [Value class](#ValueClasses):
- Make public.
- Make non-virtual.

For a [Base class](#BaseClasses):
- If it has virtual functions, don't make public, because that allows slicing. Make protected, or disable it if the class has no data and derived classes don't need to be copied. [CoreGuidelines](#CoreGuidelines) [C.67](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-virtual)

For an [Exception class](#ExceptionClasses):
- Make public, even though it has virtual functions. Exception objects must be copyable. [CoreGuidelines](#CoreGuidelines) [C.67](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-virtual)
- Make sure that it can't fail. [CoreGuidelines](#CoreGuidelines) [E.16](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#re-never-fail)

If you write/disable the copy constructor, also do the same for the copy assignment operator. [Sutter05](#Sutter05) §52, [CoreGuidelines](#CoreGuidelines) [C.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-five)

Copy constructors and copy assignment operators should not implement copying in terms of one of the other. Instead, put common functionality in a third function that both call. [Meyers05](#Meyers05) §12

When writing a copy constructor, be careful to copy every element that needs to be copied (beware of default initializers). Copy operations should provide equivalence and independence. [Stroustrup13](#Stroustrup13) §17.5.1 [Stepanov09](#Stepanov09) §1.5, [CoreGuidelines](#CoreGuidelines) [C.61](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-semantic)

If you write the copy constructor, and allocate or duplicate some resource in it, you should also write a destructor that releases it. [Sutter05](#Sutter05) §52

- **Since C++11:** Default generation of the copy constructor if a user-declared copy assignment operator or destructor is provided has been deprecated, so declare one (using either `default` or custom implementation) to make it future-proof. The copy constructor is deleted if the class declares a move constructor or move assignment operator, and must be user-declared to enable copy construction. [Meyers14](#Meyers14) §17

Copy construction needs to be correct (and should be cheap) for [Value classes](#ValueClasses) in order to make them usable in standard containers. [Meyers01](#Meyers01) §3

If slicing should stay possible on purpose, a base class that isn't abstract can have a public copy constructor that is declared `explicit`. Objects of derived classes are then not sliced by accident when they are passed by value. Otherwise, follow the advice for base classes above. [Sutter05](#Sutter05) §54

Abstract base classes can also define a pure virtual `clone` function (otherwise known as a virtual copy constructor), returning a pointer to a (deep) copy of the object. This can be used by the normal copy constructor to avoid slicing. [Meyers96](#Meyers96) §25, [Sutter05](#Sutter05) §54, [CoreGuidelines](#CoreGuidelines) [C.130](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rh-copy)

- **Since C++26:** A class that holds such objects can use `std::polymorphic<Base>`, which copies and destroys them without a `clone` function. [P3019](https://wg21.link/p3019)
- **Since C++11, until C++26:** Return a `std::unique_ptr<Base>`, so that the copy can't leak.
- **Until C++11:** Return a raw pointer, and document that the caller must delete the copy.

If a class has a reference member, it probably needs a copy constructor. [Stroustrup13](#Stroustrup13) §17.4.1.1
If the class should be copyable or movable, use a pointer member instead. A reference can't be made to refer to another object, so a class with a reference member has no default copy assignment operator. [CoreGuidelines](#CoreGuidelines) [C.12](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-constref)

**Example:**

    // C++26 version
    struct NonSliceable {
        virtual ~NonSliceable() = 0; // Pure virtual, which makes the class abstract
    protected:
        NonSliceable() = default;
        NonSliceable(const NonSliceable&) = default;
        NonSliceable& operator=(const NonSliceable&) = default; // Protected to prevent slicing
    };
    
    inline NonSliceable::~NonSliceable() = default;
    
    struct Component : public NonSliceable {};
    
    class NonSliceableComponents {
    private:
        std::vector<std::polymorphic<NonSliceable>> components_; // Copying the vector deep-copies all components
    };
    
    // C++11 version
    struct NonSliceable {
        virtual ~NonSliceable() = default;
        virtual std::unique_ptr<NonSliceable> clone() const = 0;
    protected:
        NonSliceable() = default;
        NonSliceable(const NonSliceable&) = default;
        NonSliceable& operator=(const NonSliceable&) = default; // Protected to prevent slicing
    };
    
    struct Component : public NonSliceable {
        // Virtual copy constructor, using the normal copy constructor
        std::unique_ptr<NonSliceable> clone() const override
        { return std::unique_ptr<NonSliceable>(new Component(*this)); }
    };
    
    class NonSliceableComponents {
    public:
        NonSliceableComponents() = default;
    
        // Copy constructor
        NonSliceableComponents(const NonSliceableComponents& rhs)
        {
            // Deep-copy all components
            for (const auto& component : rhs.components_)
            { components_.push_back(component->clone()); }
        }
    
        // Move constructor
        NonSliceableComponents(NonSliceableComponents&&) = default;
    
        // Copy and move assignment operator
        NonSliceableComponents& operator=(NonSliceableComponents rhs) noexcept
        {
            components_.swap(rhs.components_);
            return *this;
        }
    private:
        std::vector<std::unique_ptr<NonSliceable>> components_;
    };
    
    // C++98 version
    struct NonSliceable {
        virtual ~NonSliceable() {}
        virtual NonSliceable* clone() const = 0; // The caller must delete the copy
    protected:
        NonSliceable() {}
        NonSliceable(const NonSliceable&) {}
        NonSliceable& operator=(const NonSliceable&) { return *this; } // Protected to prevent slicing
    };
    
    struct Component : public NonSliceable {
        // Virtual copy constructor, using the normal copy constructor
        virtual Component* clone() const
        { return new Component(*this); }
    };
    
    class NonSliceableComponents {
    public:
        NonSliceableComponents() {}
    
        // Copy constructor
        NonSliceableComponents(const NonSliceableComponents& rhs)
            : components_(rhs.components_.size()) // Null pointers, which are safe to delete
        {
            try {
                // Deep-copy all components
                for (std::size_t i = 0; i < components_.size(); ++i)
                { components_[i] = rhs.components_[i]->clone(); }
            } catch (...) {
                deleteComponents(); // The destructor is not called if the constructor fails
                throw;
            }
        }
    
        // Copy assignment operator
        NonSliceableComponents& operator=(NonSliceableComponents rhs)
        {
            components_.swap(rhs.components_);
            return *this;
        }
    
        ~NonSliceableComponents()
        { deleteComponents(); }
    private:
        void deleteComponents()
        {
            for (std::size_t i = 0; i < components_.size(); ++i)
            { delete components_[i]; }
        }
    
        std::vector<NonSliceable*> components_;
    };


#### Copy assignment operator

For a [Value class](#ValueClasses):
- Make public.
- Make non-virtual.

For a [Base class](#BaseClasses):
- If it has virtual functions, don't make public, because that allows slicing. Make protected, or disable it if the class has no data and derived classes don't need to be copied. [CoreGuidelines](#CoreGuidelines) [C.67](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-virtual)

If you write/disable the copy assignment operator, also do the same for the copy constructor [Sutter05](#Sutter05) §52, [CoreGuidelines](#CoreGuidelines) [C.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-five)

If you write the copy assignment operator, and allocate or duplicate some resource in it, you should also write a destructor that releases it. [Sutter05](#Sutter05) §52

Generation of a default copy assignment operator is disabled for a class containing a const member or reference member.

- **Since C++11:** Default generation of the copy assignment operator if a user-declared copy constructor or destructor is provided has been deprecated, so declare one (using either `default` or custom implementation) to make it future-proof. The copy assignment operator is deleted if the class declares a move constructor or move assignment operator, and must be user-declared to enable copy assignment. [Meyers14](#Meyers14) §17

The canonical form for copy assignment implementation is to provide a No-fail `swap` function and implement copy assignment by creating a temporary, swapping and then returning (see [swap](#swap)). [Sutter02](#Sutter02) §22, [CoreGuidelines](#CoreGuidelines) [C.83](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-swap)

Never write a copy assignment operator that relies on a check for self-assignment in order to work properly; a copy assignment operator that uses the create-a-temporary-and-swap idiom is automatically both strongly exception-safe and safe for self-assignment. It's all right to use a self-assignment check as an optimization to avoid needless work. [Sutter99](#Sutter99) §38, [CoreGuidelines](#CoreGuidelines) [C.62](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-self)

If a class has a reference member, it probably needs a copy assignment operator. [Stroustrup13](#Stroustrup13) §17.4.1.1
If the class should be copyable or movable, use a pointer member instead. A reference can't be made to refer to another object, so a class with a reference member has no default copy assignment operator. [CoreGuidelines](#CoreGuidelines) [C.12](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-constref)


#### Move constructor

- **Since C++11:** The default move constructor performs member-wise moving of non-static data members. It is generated only if the class contains no user-declared copy operations, move operations, or destructor. Declaring one deletes the default copy operations.
- **Until C++11:** There are no move operations. Provide a No-fail `swap` function to transfer the contents of an object cheaply (see [swap](#swap)).

For a [Base class](#BaseClasses):
- If it has virtual functions, don't make public, because that allows slicing. Make protected, or delete it if the class has no data and derived classes don't need to be moved. [CoreGuidelines](#CoreGuidelines) [C.67](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-virtual)
- Declaring the destructor, for example to make it virtual, suppresses the default move constructor. Declare it `default` to let derived classes move the base class part, and do the same with the copy operations to enable default copying. [Meyers14](#Meyers14) §17

For a [RAII class](#RAII):
- Assign members from the source object and then assign default values to the source object's members to prevent its destructor from freeing resources multiple times. [CoreGuidelines](#CoreGuidelines) [C.64](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-move-semantic)

If the type implementation is unknown, assume that move construction is not present, not cheap, and not used. [Meyers14](#Meyers14) §29


#### Move assignment operator

- **Since C++11:** The default move assignment operator performs member-wise moving of non-static data members. It is generated only if the class contains no user-declared copy operations, move operations, or destructor. Declaring one deletes the default copy operations.

For a [Base class](#BaseClasses):
- If it has virtual functions, don't make public, because that allows slicing. Make protected, or delete it if the class has no data and derived classes don't need to be moved. [CoreGuidelines](#CoreGuidelines) [C.67](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-virtual)
- Declaring the destructor, for example to make it virtual, suppresses the default move assignment operator. Declare it `default` to let derived classes move the base class part, and do the same with the copy operations to enable default copying. [Meyers14](#Meyers14) §17

For a [RAII class](#RAII):
- Check for self-assignment. [CoreGuidelines](#CoreGuidelines) [C.65](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-move-self)
- When there is no self-assignment, free any resources from the object itself and then implement moving the same as in the move constructor.
- Return `*this`.

Generation of a default move assignment operator is disabled for a class containing a const member or reference member.

If the type implementation is unknown, assume that move assignment is not present, not cheap, and not used. [Meyers14](#Meyers14) §29


<a name="swap"></a>
### swap

The `std::swap` function is typically implemented like this:

    // C++11 version
    namespace std {
        template <typename T>
        void swap(T& a, T& b) // noexcept if the move operations of T are
        {
            T temp(std::move(a));
            a = std::move(b);
            b = std::move(temp);
        }
    }
    
    // C++98 version
    namespace std {
        template <typename T>
        void swap(T& a, T& b)
        {
            T temp(a);
            a = b;
            b = temp;
        }
    }

- **Since C++11:** It utilizes the class's move constructor and move assignment operator, so for types with efficient versions of them the default implementation is usually sufficient.
- **Until C++11:** It utilizes the class's copy constructor and copy assignment operator, so it is as expensive as three copies.

For classes where this implementation is inefficient (for example classes consisting primarily of pointers to other types containing the real data), provide a No-fail `swap` function to efficiently and infallibly swap the contents of this object with another's. It has many potential uses (primarily in [Value classes](#ValueClasses)), e.g. to implement assignment easily while maintaining the [Strong Guarantee](#StrongGuarantee) for objects composed of other objects that provide it. [Meyers05](#Meyers05) §25, [Sutter99](#Sutter99) §12 [Sutter02](#Sutter02) §22 [Sutter05](#Sutter05) §56, [CoreGuidelines](#CoreGuidelines) [C.83](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-swap) [C.84](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-swap-fail)

If you offer a member `swap`, also offer a non-member `swap` that calls the member. Define it as a `friend` in the class, or in the same namespace as the class, so that argument-dependent lookup finds it. It's fine to totally specialize `std` class templates such as `std::hash` for user-defined types, unless the standard forbids it, as it does for `std::is_integral` and most other type traits. The specialization must meet the requirements of the original template. Never try to add something completely new to `std`. [Meyers05](#Meyers05) §25, [CoreGuidelines](#CoreGuidelines) [C.83](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-swap), [cppreference](#cppreference) [`std`](https://en.cppreference.com/cpp/language/extending_std)

- **Since C++20:** Don't specialize `std::swap`. Specializing function templates in `std` is no longer allowed. [CoreGuidelines](#CoreGuidelines) [T.144](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rt-specialize-function), [cppreference](#cppreference) [`std`](https://en.cppreference.com/cpp/language/extending_std)
- **Until C++20:** For classes (not class templates), also specialize `std::swap` if you want code that calls `std::swap` with namespace qualification to use your version. [Meyers05](#Meyers05) §25

**Example implementation:**

    class Derived : public Base {
    private:
        U member1_;
        int member2_;
    public:
        // Member swap (first swap bases, then members)
        // C++11 version
        void swap(Derived& rhs) noexcept
        {
            Base::swap(rhs);              // Swap base class members (user-defined)
            member1_.swap(rhs.member1_);  // User-defined, using member version
            std::swap(member2_, rhs.member2_); // Built-in std::swap
        }
    
        // C++98 version
        void swap(Derived& rhs)
        {
            Base::swap(rhs);              // Swap base class members (user-defined)
            member1_.swap(rhs.member1_);  // User-defined, using member version
            std::swap(member2_, rhs.member2_); // Built-in std::swap
        }
    
        // Non-member swap calling the member swap, found by argument-dependent lookup
        // C++11 version
        friend void swap(Derived& a, Derived& b) noexcept
        { a.swap(b); }
    
        // C++98 version
        friend void swap(Derived& a, Derived& b)
        { a.swap(b); }
    
        // Copy assignment operator utilizing swap (traditional)
        Derived& operator=(const Derived& rhs)
        {
            Derived temp(rhs);
            swap(temp);
            return *this;
        }
    };
    
    // Template example
    template <typename T>
    class C {
        ...
    public:
        // Member swap template
        // C++11 version
        void swap(C<T>& rhs) noexcept
        { ... }
    
        // C++98 version
        void swap(C<T>& rhs)
        { ... }
    };
    
    // Non-member swap template calling the member swap
    // C++11 version
    template <typename T>
    void swap(C<T>& a, C<T>& b) noexcept
    { a.swap(b); }
    
    // C++98 version
    template <typename T>
    void swap(C<T>& a, C<T>& b)
    { a.swap(b); }

The copy assignment operator above can be replaced by one utilizing the copy-and-swap idiom, which passes the argument by value. Don't combine it with `operator=(const Derived&)`, because calls become ambiguous.

- **Since C++11:** It also implements move assignment if the class has a move constructor. Don't combine it with a move assignment operator, for the same reason.
- **Until C++11:** It is the more elegant alternative.

**Example implementation:**

    // Provides the Strong Guarantee but can be very inefficient
    Derived& operator=(Derived temp)
    {
        swap(temp);
        return *this;
    }

For a class with many members, `swap` can be implemented like this:

    struct X {
        int a;
        int b;
        int c;
    };
    
    // C++11 version
    void swap(X& a, X& b) noexcept
    {
        auto a_members = std::tie(a.a, a.b, a.c);
        auto b_members = std::tie(b.a, b.b, b.c);
        std::swap(a_members, b_members);
    }
    
    // C++98 version
    void swap(X& a, X& b)
    {
        std::swap(a.a, b.a);
        std::swap(a.b, b.b);
        std::swap(a.c, b.c);
    }

When calling `swap` in a template function, make sure to find the specific implementation if it exists and the general function if not:

- **Since C++20:** Prefer `std::ranges::swap`, which obviates the need to consider the two-step lookup.
- **Until C++20:** Use `using std::swap` and call `swap` without namespace qualification. [Meyers05](#Meyers05) §25, [CoreGuidelines](#CoreGuidelines) [C.165](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ro-custom)

**Example:**

    // C++20 version
    template <typename T>
    void foo(T& x, T& y)
    {
        std::ranges::swap(x, y); // Finds a non-member swap in T's namespace by itself, otherwise swaps by moving (never calls a member T::swap)
    }
    
    // C++98 version
    template <typename T>
    void foo(T& x, T& y)
    {
        using std::swap; // Make std::swap available
        swap(x, y);      // Calls a non-member swap in T's namespace if it exists, otherwise std::swap (never calls a member T::swap)
    }


<a name="Operators"></a>
### Operators

By default, avoid providing implicit conversion operators of the form `operator Type()`. Instead, use named functions (like `std::string`'s `c_str` function). [Sutter05](#Sutter05) §40, [CoreGuidelines](#CoreGuidelines) [C.164](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ro-conversion)

When overloading operators, provide multiple versions with different argument types, when applicable, to prevent wasteful implicit type conversions (e.g. for string comparison) [Sutter05](#Sutter05) §29

- **Since C++17:** For strings, one version that takes `std::string_view` covers both `std::string` and character arrays without copying. [CoreGuidelines](#CoreGuidelines) [SL.str.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rstr-view)

When implementing an operator, use the [Member and friend functions vs. non-member, non-friend functions](#MemberVsNonMember) rules of thumb, as well as any specific advice for the operator detailed below, to decide how to implement it.


#### operator=

The assignment operator should make one object representationally equal to the other without modifying the other. [Stepanov09](#Stepanov09) §1.5

When implementing the assignment operator, make it non-virtual and with a specific signature, returning a reference to `*this`: [Meyers05](#Meyers05) §10, [Sutter05](#Sutter05) §55, [CoreGuidelines](#CoreGuidelines) [F.47](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-assignment-op)
- Classic version: `T& operator=(const T&);` [CoreGuidelines](#CoreGuidelines) [C.60](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-assignment)
- Optimizer-friendly: `T& operator=(T);`

Moving from the argument needs one more thing:

- **Since C++11:** Together with the classic version, also provide `T& operator=(T&&) noexcept;`. The optimizer-friendly version moves by itself if the class has a move constructor. [CoreGuidelines](#CoreGuidelines) [C.63](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-move-assignment) [C.66](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-move-noexcept)

Ensure that operator= is safe for self-assignment. [Meyers05](#Meyers05) §11, [Sutter05](#Sutter05) §55, [CoreGuidelines](#CoreGuidelines) [C.62](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-copy-self)

Explicitly invoke all base assignment operators and assign all data members. [Sutter05](#Sutter05) §55

Don't return const T&, because it prevents objects from being placed in std containers. [Sutter05](#Sutter05) §55, [CoreGuidelines](#CoreGuidelines) [F.47](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-assignment-op)


<a name="RelationalOperators"></a>
#### Relational operators

The relational operators are:
- `operator==`
- `operator!=`
- `operator<`
- `operator>`
- `operator<=`
- `operator>=`

C++ doesn't provide `operator==` automatically, but it can always be implemented as *representational* (bitwise) equality and as equality of all members. However, it should be implemented in a way that respects the abstract entities which the type models, assuming that it can be done efficiently. This is true *behavioral* equality. Otherwise, settle for the weaker representational equality. [Stepanov09](#Stepanov09) §1.2

`operator!=` must always mean the opposite of `operator==`. This is the only valid semantics for `operator!=` and other implementations should only be considered for performance reasons. [Stepanov09](#Stepanov09) §1.5

- **Since C++20:** Define only `operator==`, and the compiler uses it for `!=` too. If equality of all members is the right semantics, declare it `default`.
- **Until C++20:** Always define `operator!=` together with `operator==`. It is typically implemented in terms of `operator==`.

**Example implementation:**

    // C++20 version
    inline bool operator==(const X& lhs, const X& rhs) { /* do actual comparison */ }
    
    // C++98 version
    inline bool operator==(const X& lhs, const X& rhs) { /* do actual comparison */ }
    inline bool operator!=(const X& lhs, const X& rhs) {return !(lhs == rhs);}

Standard algorithms such as `std::sort` and containers such as `std::set` expect `operator<` to be defined, by default, for the user-provided types. The implementation must satisfy the *strict weak ordering* concept (if a is less than b then b is not less than a, if a is less than b and b is less than c then a is less than c, and so on). `operator<` should be provided when there is a natural total ordering of the type, and always together with the remaining three operators. When there is no natural total ordering, use `std::less` to define a default total ordering (to enable logarithmic searching etc.) [Stepanov09](#Stepanov09) §4.4

The four operators should always be consistent with each other:

- **Since C++20:** Define only `operator<=>`, and the compiler uses it for the four operators. Return `std::strong_ordering`, `std::weak_ordering` if objects that compare as equal can still be told apart, or `std::partial_ordering` if some objects can't be compared. Strings compared without regard to case are an example of `std::weak_ordering`, and their `operator==` must then ignore case too. [cmp.weakord](https://eel.is/c++draft/cmp.weakord) Templates that require `std::three_way_comparable` also need `operator==` (see [C++ concepts](concepts.md#ThreeWayComparable)).
- **Until C++20:** Typically, `operator<` is provided and the other relational operators are implemented in terms of `operator<`.

**Example implementation:**

    // C++20 version
    inline std::strong_ordering operator<=>(const X& lhs, const X& rhs) { /* do actual comparison */ }
    
    // C++98 version
    inline bool operator<(const X& lhs, const X& rhs) { /* do actual comparison */ }
    inline bool operator>=(const X& lhs, const X& rhs) {return !(lhs < rhs);}
    inline bool operator>(const X& lhs, const X& rhs) {return rhs < lhs;}
    inline bool operator<=(const X& lhs, const X& rhs) {return !(rhs < lhs);}

The missing operators don't have to be written for every type:

- **Since C++20:** The compiler derives them from `operator==` and `operator<=>`, as described above. The namespace `std::rel_ops` is deprecated for that reason, so don't use it. [cppreference](#cppreference) [`std::rel_ops`](https://en.cppreference.com/cpp/utility/rel_ops/operator_cmp)
- **Until C++20:** The `<utility>` namespace `std::rel_ops` defines template functions that derive their behavior from `operator==` and `operator<`. This avoids the necessity to declare all six relational operators for every complete type; By defining only `operator==` and `operator<`, and importing this namespace, all six operators will be defined for the type (they will not be selected by argument-dependent lookup when not importing it, though).
  Notice that using this namespace introduces these overloads for all types not defining their own. Still, because non-template functions take precedence over template functions, any of these operators may be defined with a different behavior for a specific type.

If the members should be compared one by one, in the order they are declared:

- **Since C++20:** Declare `operator<=>` as `default`, which generates all the relational operators.
- **Since C++11, until C++20:** Use `std::tie`, which makes it easy to implement `operator<` for a class with many members.
- **Until C++11:** Write out the comparisons in `operator<`.

**Example implementation:**

    // C++20 version
    #include <compare>
    
    struct X {
        int a = 0;
        int b = 0;
        int c = 0;
    
        auto operator<=>(const X&) const = default; // Compares a, then b, then c, and also provides operator==
    };
    
    // C++11 version
    #include <tuple>
    
    struct X {
        int a = 0;
        int b = 0;
        int c = 0;
    };
    
    // Correct and simple
    inline bool operator<(const X& lhs, const X& rhs)
    {
        return std::tie(lhs.a, lhs.b, lhs.c) < std::tie(rhs.a, rhs.b, rhs.c);
    }
    
    // C++98 version
    struct X {
        int a;
        int b;
        int c;
    
        X() : a(0), b(0), c(0) {}
    };
    
    // Correct but complicated
    inline bool operator<(const X& lhs, const X& rhs)
    {
        if (lhs.a == rhs.a) {
            if (lhs.b == rhs.b) {
               return lhs.c < rhs.c;
            }
            return lhs.b < rhs.b;
        }
        return lhs.a < rhs.a;
    }
    
    // Correct but repetitious
    inline bool operator<(const X& lhs, const X& rhs)
    {
        return lhs.a < rhs.a ||
            (!(rhs.a < lhs.a) && (lhs.b < rhs.b ||
            (!(rhs.b < lhs.b) && lhs.c < rhs.c)));
    }


#### Binary arithmetic and bitwise operators

The binary arithmetic and bitwise operators are:
- `operator+`
- `operator-`
- `operator*`
- `operator/`
- `operator%`
- `operator&`
- `operator|`
- `operator^`
- `operator<<`
- `operator>>`

If implementing one of these, implement its corresponding compound assignment operator as well, and implement it in terms of that (except if that modifies the left-hand side so significantly that it is more advantageous to do the reverse, e.g. in the case of multiplication of complex numbers). [Meyers96](#Meyers96) §22, [Sutter05](#Sutter05) §27

Binary operators are typically implemented as non-members to maintain symmetry (for example, when adding a complex number and an integer, if `operator+` is a member function of the complex type, then only complex+integer would compile, and not integer+complex). [CoreGuidelines](#CoreGuidelines) [C.161](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ro-symmetric)

Try to implement `operator+` only for binary operations that are both associative and commutative, and `operator*` for binary operations that are associative but not necessarily commutative. [Stepanov09](#Stepanov09) §5.1

    class T {
    public:
        T& operator+=(const T& rhs) // Compound assignment (does not need to be a member, but often is, to modify the private members)
        {
            /* Addition of rhs to *this takes place here */
            return *this; // Return the result by reference
        }
    
        // Friends defined inside class body are inline and are hidden from non-ADL lookup
        friend T operator+(T lhs, const T& rhs) // Passing first arg by value helps optimize chained a+b+c. alternatively, both parameters may be const references.
        {
            lhs += rhs; // Reuse compound assignment
            return lhs; // Return the result by value (moved since C++11, "return lhs += rhs;" would copy it)
        }
    };


#### Compound assignment operators

The compound assignment operators are:
- `operator+=`
- `operator-=`
- `operator*=`
- `operator/=`
- `operator%=`
- `operator&=`
- `operator|=`
- `operator^=`
- `operator<<=`
- `operator>>=`


#### Increment and decrement operators

The prefix versions (prefer to call these when possible):

    T& T::operator++()
    {
        // perform increment
        return *this;
    }
    
    T& T::operator--()
    {
        // perform decrement
        return *this;
    }

The postfix versions (implemented in terms of the prefix versions): [Meyers96](#Meyers96) §6, [Sutter99](#Sutter99) §20 [Sutter05](#Sutter05) §28

    T T::operator++(int)
    {
        T old(*this);
        ++*this;
        return old;
    }
    
    T T::operator--(int)
    {
        T old(*this);
        --*this;
        return old;
    }

The postfix versions look the same in every class:

- **Since C++23:** They can be written once, in a base class that isn't a template, because `self` is an object of the derived class (see [Deducing this](#DeducingThis)). The derived class needs `using` declarations, because its prefix versions hide the postfix versions in the base class. [P0847](https://wg21.link/p0847)
- **Until C++23:** Write them in each class, or in a base class that uses [CRTP](#CRTP), with the same `using` declarations.

**Example:**

    // C++23 version
    struct PostfixOperators {
        auto operator++(this auto& self, int)
        {
            auto old = self;
            ++self;
            return old;
        }
    
        auto operator--(this auto& self, int)
        {
            auto old = self;
            --self;
            return old;
        }
    };
    
    class Counter : public PostfixOperators {
    public:
        using PostfixOperators::operator++;
        using PostfixOperators::operator--;
    
        Counter& operator++() { ++count_; return *this; }
        Counter& operator--() { --count_; return *this; }
    private:
        int count_ = 0;
    };

Prefer use of the prefix versions since they do not require temporaries. [Meyers96](#Meyers96) §6

The return type of the postfix versions depends on the version of the standard:

- **Since C++11:** Don't return const, because this means you cannot take full advantage of rvalue references! [CoreGuidelines](#CoreGuidelines) [F.49](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-return-const)
- **Until C++11:** Return const, so that `i++++` doesn't compile. [Meyers96](#Meyers96) §6


#### Streaming operators

The streaming operators, `operator<<` and `operator>>` are always implemented as non-member functions. [Sutter05](#Sutter05) §57

    std::ostream& operator<<(std::ostream& os, const T& obj)
    {
        // write obj to stream
        return os;
    }
    
    std::istream& operator>>(std::istream& is, T& obj)
    {
        // read obj from stream
        if( /* T could not be constructed */ )
            is.setstate(std::ios::failbit);
        return is;
    }

Define streaming operators for user-defined types with values that have meaningful textual representations. [Stroustrup13](#Stroustrup13) §38.1 §38.4.1 §38.4.2


#### operator()

When a user-defined class overloads the function call operator, `operator()`, it becomes a function object type. Many standard algorithms, from `std::sort` to `std::accumulate` accept objects of such types to customize behavior. There are no particularly notable canonical forms of `operator()`, but to illustrate the usage:

    struct Sum {
        int sum;
        Sum() : sum(0) {}
        void operator()(int n) { sum += n; }
    };
    Sum s = std::for_each(v.begin(), v.end(), Sum());


<a name="IndexOperator"></a>
#### operator[]

The index operator `operator[]` is often used to provide array-like access syntax for user-defined classes. STL implements `operator[]` in the `std::string` and `std::map` classes. `std::string` simply returns a character reference as a result of `operator[]` whereas `std::map` returns a reference to the value given its key. In both cases, the returned reference can be directly read or written to.
The `std::string` and `std::map` classes have no knowledge of, or control over, whether the reference is used for reading or for modification. Sometimes, however, it is useful to detect how the value is being used. In this case, `operator[]` is often implemented to distinguish reads from writes by returning a proxy object. [Meyers96](#Meyers96) §30

User-defined classes that provide array-like access that allows both reading and writing need `operator[]` for both const and non-const objects:

- **Since C++23:** Define one function with an explicit object parameter (see [Deducing this](#DeducingThis)). `operator[]` can also take several arguments, as in `m[i, j]`, which is useful for matrices. [P0847](https://wg21.link/p0847) [P2128](https://wg21.link/p2128)
- **Until C++23:** Define two overloads; const and non-const variants. `operator[]` takes exactly one argument, so matrices typically use `operator()` instead, as in `m(i, j)`.

**Example implementation:**

    struct T {
        std::vector<value_t> mVector;
    
        // C++23 version
        auto& operator[](this auto&& self, std::size_t idx)
        {
            return self.mVector[idx]; // Returns const value_t& if self is const, because a const std::vector does
        }
    
        // C++98 version
        const value_t& operator[](std::size_t idx) const
        {
            return mVector[idx]; // Actual access
        }
    
        value_t& operator[](std::size_t idx)
        {
            // Either actual access, or reuse const overload, for example, as follows (safe because *this is not const here):
            return const_cast<value_t&>(static_cast<const T&>(*this)[idx]);
        }
    };


#### operator&&, operator||, operator,

Never overload these operators! [Meyers96](#Meyers96) §7, [Sutter05](#Sutter05) §30


#### operator new

Allocates memory for an object. A `new` expression, such as `new T`, calls `operator new` to get enough memory for the object and then calls a constructor to initialize it. `operator new` can be overloaded to change the way memory gets allocated. [Meyers96](#Meyers96) §8

There are many valid reasons for writing custom versions of new and delete, including improving performance, debugging heap usage errors, and collecting heap usage information. [Meyers05](#Meyers05) §50

If called like a function (`operator new(size)`), C++ will only allocate memory, not call the object constructor. [Meyers96](#Meyers96) §8

There are three basic forms of `operator new`: "plain new", "placement new" and "nothrow new". If a class has its own `operator new`, always provide all three, because it hides the global ones. [Meyers05](#Meyers05) §52, [Sutter05](#Sutter05) §46

- **Since C++17:** "Plain new" and "nothrow new" also have forms that take a `std::align_val_t`, which are used for types that need a larger alignment than `__STDCPP_DEFAULT_NEW_ALIGNMENT__`. Provide them too if you allocate such types. [cppreference](#cppreference) [`operator new`](https://en.cppreference.com/cpp/memory/new/operator_new)

Always implement together with `operator delete`, except for the special in-place form. [Sutter99](#Sutter99) §36 [Sutter05](#Sutter05) §45, [CoreGuidelines](#CoreGuidelines) [R.15](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-pair)

`operator new` should contain an infinite loop trying to allocate memory, should call the new-handler if it can't satisfy a memory request, and should handle requests for zero bytes. Class-specific versions should handle requests for larger blocks than expected. [Meyers05](#Meyers05) §51

Class-specific `operator new` and `operator delete` are always static member functions, whether declared `static` or not. Declare them `static` explicitly anyway, to make this clear. [Sutter99](#Sutter99) §36


##### plain new:

Should return a pointer to raw, uninitialized memory.

    void* operator new(std::size_t);


##### placement new:

Used when there is already allocated memory that should be assigned to the object.

When you write a placement version of operator new, be sure to write the corresponding placement version of `operator delete`. If you don't, your program may experience subtle, intermittent memory leaks. [Meyers05](#Meyers05) §52

The standard library already provides the global version below (in `<new>`), and a program can't replace it. A class with its own `operator new` can define a version that does the same:

    void* operator new(std::size_t, void* p)
    { return p; }

**Usage example:**

    class Widget {
    public:
        Widget(int widgetSize);
        ...
    };
    
    Widget* constructWidgetInBuffer(void *buffer, int widgetSize)
    {
        return new (buffer) Widget(widgetSize); // Using placement new constructor.
    }


##### nothrow new

Nothrow new is of limited utility, because it applies only to memory allocation; associated constructor calls may still throw exceptions. [Meyers05](#Meyers05) §49

    // C++11 version
    void* operator new(std::size_t, const std::nothrow_t&) noexcept;
    
    // C++98 version
    void* operator new(std::size_t, const std::nothrow_t&) throw();


#### operator delete

Always implement together with `operator new`. [Sutter05](#Sutter05) §45, [CoreGuidelines](#CoreGuidelines) [R.15](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-pair)

There are also forms with more parameters:

- **Since C++20:** A class can have a *destroying* form, which takes a `std::destroying_delete_t`. It is called instead of the destructor, and has to call the destructor itself. [cppreference](#cppreference) [`operator delete`](https://en.cppreference.com/cpp/memory/new/operator_delete)
- **Since C++17:** There are forms that take a `std::align_val_t`. Provide the ones that match your forms of `operator new`. [cppreference](#cppreference) [`operator delete`](https://en.cppreference.com/cpp/memory/new/operator_delete)
- **Since C++14:** There is a global form that takes the size of the object, `operator delete(void*, std::size_t)`. If you replace the global `operator delete(void*)`, also replace this one. [cppreference](#cppreference) [`operator delete`](https://en.cppreference.com/cpp/memory/new/operator_delete)

Never allow operator delete to fail. [Sutter05](#Sutter05) §51, [CoreGuidelines](#CoreGuidelines) [E.16](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#re-never-fail)

- **Since C++11:** `operator delete` is assumed to be noexcept by default, it's not necessary to use the `noexcept` keyword. [Meyers14](#Meyers14) §14

operator delete should do nothing if passed a pointer that is null. Class-specific versions should handle blocks that are larger than expected. [Meyers05](#Meyers05) §51


#### operator new[]

Always implement together with `operator delete[]`. [Sutter05](#Sutter05) §45, [CoreGuidelines](#CoreGuidelines) [R.15](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-pair)

If a class has its own `operator new[]`, always provide all three basic forms. [Sutter05](#Sutter05) §46

#### operator delete[]

Always implement together with `operator new[]`. [Sutter05](#Sutter05) §45, [CoreGuidelines](#CoreGuidelines) [R.15](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-pair)

Never allow `operator delete[]` to fail. [Sutter05](#Sutter05) §51, [CoreGuidelines](#CoreGuidelines) [E.16](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#re-never-fail)

- **Since C++11:** `operator delete[]` is assumed to be noexcept by default, it's not necessary to use the `noexcept` keyword. [Meyers14](#Meyers14) §14


#### Implicit type conversion operators

Operators that take the form `operator typename() const;`, where "typename" is the name of a type (e.g. `double`).

Usually this type of operator should be avoided, because it may lead to unexpected and unwanted uses, which are difficult to diagnose. [Meyers96](#Meyers96) §5, [CoreGuidelines](#CoreGuidelines) [C.164](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ro-conversion)

- **Since C++11:** If you need one, declare it `explicit`. It is then only used where the code asks for the conversion, as in `static_cast<double>(x)`. An `explicit operator bool() const;` is also used in conditions, such as `if (x)`.


<a name="CppIdioms"></a>
C++ idioms
----------

<a name="RAII"></a>
### RAII

Any class that allocates a resource that must be released after use (heap memory, file handle, thread, socket etc.) should be implemented using the RAII Idiom (Resource Acquisition Is Initialization): [Stroustrup13](#Stroustrup13) §3.2.1.2, [CoreGuidelines](#CoreGuidelines) [R.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-raii)
- Perform allocation/acquisition in the constructor (or lazily at the first member function call that needs it). [Meyers96](#Meyers96) §17
- Perform deallocation/release in the destructor.
- Either provide a copy constructor and copy assignment operator with valid resource copying semantics or disable both. [Meyers05](#Meyers05) §13 §14, [Sutter05](#Sutter05) §13
    - **Since C++11:** Do the same for the move operations. A resource that can't be copied can usually still be moved.

APIs often require access to raw resources, so RAII classes should provide some means of access to the raw resources they manage. [Meyers05](#Meyers05) §15

Use an existing RAII class if there is one, so that your own classes need no destructor, copy operations or move operations (the rule of zero). [CoreGuidelines](#CoreGuidelines) [C.20](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-zero)

- **Since C++23:** Use `std::unique_ptr` for resources that are represented by a pointer, with a deleter of your own if they aren't released by `delete`. Use `std::out_ptr` to pass it to C functions that return the resource through a parameter. [CoreGuidelines](#CoreGuidelines) [R.20](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-owner), [cppreference](#cppreference) [`std::out_ptr`](https://en.cppreference.com/cpp/memory/out_ptr_t/out_ptr)
- **Since C++11, until C++23:** Use `std::unique_ptr` for resources that are represented by a pointer, with a deleter of your own if they aren't released by `delete`. If a C function returns the resource through a parameter, use a raw pointer for the call and pass it to the `std::unique_ptr` immediately afterwards. [CoreGuidelines](#CoreGuidelines) [R.12](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-immediate-alloc) [R.20](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-owner)
- **Until C++11:** Use `std::auto_ptr` for heap memory that is only used in one scope. Copying it transfers the ownership, so never use it in a container. Write a class for other resources.

**Example with an existing class:**

    // C functions that acquire and release the resource
    int acquire_resource(RawResource** result);
    void release_resource(RawResource* raw);
    
    struct ResourceDeleter {
        void operator()(RawResource* raw) const { release_resource(raw); }
    };
    
    // C++23 version
    void use_resource()
    {
        std::unique_ptr<RawResource, ResourceDeleter> resource;
        if (acquire_resource(std::out_ptr(resource)) != 0) { return; }
        ... // Use resource.get(). It is released when leaving the scope.
    }
    
    // C++11 version
    void use_resource()
    {
        RawResource* raw = nullptr;
        if (acquire_resource(&raw) != 0) { return; }
        std::unique_ptr<RawResource, ResourceDeleter> resource(raw);
        ... // Use resource.get(). It is released when leaving the scope.
    }

**Example implementation of an RAII class:**

    // C++11 version
    class Resource {
    private:
        RawResource* resource_ = nullptr; // The managed resource
    public:
        Resource() = default; // No acquisition (noexcept and fast)
    
        explicit Resource(RawResource* raw)
            : resource_{raw} // Acquisition
        {}
    
        explicit Resource(const Arg& arg)
            : resource_{new RawResource{arg}} // Acquisition
        {}
    
        ~Resource()
        {
            delete resource_; // Release (may need an if test for some resource types)
        }
    
        Resource(const Resource& rhs)
            : // Steps necessary for copying a RawResource object
        { ... } // Extra steps
    
        Resource& operator=(const Resource& rhs)
        {
            Resource temp(rhs);
            swap(temp);
            return *this;
        }
    
        // C++14 version
        Resource(Resource&& rhs) noexcept
            : resource_{std::exchange(rhs.resource_, nullptr)}
        {}
    
        // C++11 version
        Resource(Resource&& rhs) noexcept
        {
            resource_ = rhs.resource_;
            rhs.resource_ = nullptr;
        }
    
        Resource& operator=(Resource&& rhs) noexcept
        {
            reset(rhs.release()); // If self-move, release() sets resource_ to nullptr, so reset() deletes nothing and sets it back
            return *this;
        }
    
        void swap(Resource& rhs) noexcept
        {
            std::swap(resource_, rhs.resource_);
        }
    
        RawResource* get() const noexcept // Access raw resource
        { return resource_; }
    
        void reset(RawResource* raw) noexcept // Release resource and set new one
        {
            if (raw != resource_) { // Keep the resource if it is already held
                delete resource_;
                resource_ = raw;
            }
        }
    
        RawResource* release() noexcept // Release raw resource to caller
        {
            RawResource* ret = resource_;
            resource_ = nullptr;
            return ret; 
        }
    
        friend void swap(Resource& a, Resource& b) noexcept // Non-member swap, found by argument-dependent lookup
        { a.swap(b); }
    };
    
    // C++98 version
    class Resource {
    private:
        RawResource* resource_; // The managed resource
    public:
        Resource() // No acquisition (can't fail and fast)
            : resource_(0)
        {}
    
        explicit Resource(RawResource* raw)
            : resource_(raw) // Acquisition
        {}
    
        explicit Resource(const Arg& arg)
            : resource_(new RawResource(arg)) // Acquisition
        {}
    
        ~Resource()
        {
            delete resource_; // Release (may need an if test for some resource types)
        }
    
        Resource(const Resource& rhs)
            : // Steps necessary for copying a RawResource object
        { ... } // Extra steps
    
        Resource& operator=(const Resource& rhs)
        {
            Resource temp(rhs);
            swap(temp);
            return *this;
        }
    
        void swap(Resource& rhs)
        {
            std::swap(resource_, rhs.resource_);
        }
    
        RawResource* get() const // Access raw resource
        { return resource_; }
    
        void reset(RawResource* raw) // Release resource and set new one
        {
            if (raw != resource_) { // Keep the resource if it is already held
                delete resource_;
                resource_ = raw;
            }
        }
    
        RawResource* release() // Release raw resource to caller
        {
            RawResource* ret = resource_;
            resource_ = 0;
            return ret;
        }
    
        friend void swap(Resource& a, Resource& b) // Non-member swap, found by argument-dependent lookup
        { a.swap(b); }
    };


<a name="Pimpl"></a>
### Pimpl

When it makes sense to completely hide internal implementation, the Pimpl (Pointer to implementation) idiom should be used. It minimizes compiler dependencies, separates interface from implementation and adds portability. The downside is that it adds complexity. [Sutter05](#Sutter05) §43 [Meyers14](#Meyers14) §22, [CoreGuidelines](#CoreGuidelines) [I.27](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ri-pimpl)

- **Since C++20:** Modules also reduce compiler dependencies, because code that imports a class doesn't have to compile the headers that its implementation needs. Consider them first if compile time is the only reason to use Pimpl. Changing the private data members still changes the layout of the class, which Pimpl avoids.

Pimpl is useful to suppress class member constructor exceptions when the class' own constructor should never be allowed to throw. [Sutter02](#Sutter02) §18

The type of the pointer depends on the version:

- **Since C++26:** Use `std::indirect` if copies of the class should have their own copies of the implementation. It copies the implementation together with the class, and const member functions can only call const functions of the implementation. Use `std::unique_ptr` if the class shouldn't be copied. For both, follow the advice below about special member functions. [P3019](https://wg21.link/p3019)
- **Since C++11, until C++26:** Use `std::unique_ptr`. For `unique_ptr` Pimpl pointers, declare special member functions in the class header, but implement them in the implementation file. Do this even if the default function implementations are acceptable. This does not apply for `shared_ptr`. [Meyers14](#Meyers14) §22
- **Until C++11:** Use a raw pointer. Delete it in the destructor, and implement or disable the copy operations.

**Example implementation:**

    // Foo.hpp:
    // C++11 version
    class Foo {
    public:
        Foo();
        ~Foo();
        Foo(Foo&& rhs) noexcept;
        Foo& operator=(Foo&& rhs) noexcept;
    
        void bar();
    private:
        struct FooImpl;
        std::unique_ptr<FooImpl> pimpl_;
    };
    
    // C++98 version
    class Foo {
    public:
        Foo();
        ~Foo();
    
        void bar();
    private:
        // Copy operations not implemented to disable copying
        Foo(const Foo&);
        Foo& operator=(const Foo&);
    
        struct FooImpl;
        FooImpl* pimpl_;
    };
    
    // Foo.cpp:
    struct Foo::FooImpl {
        void bar()
        { ... } // Do something, the actual implementation
    };
    
    Foo::Foo()
        : pimpl_(new FooImpl())
    {}
    
    void Foo::bar()
    { pimpl_->bar(); } // Calling the implementation
    
    // C++11 version
    Foo::~Foo() = default; // Must be defined where FooImpl is a complete type, like the move operations
    Foo::Foo(Foo&& rhs) noexcept = default;
    Foo& Foo::operator=(Foo&& rhs) noexcept = default;
    
    // C++98 version
    Foo::~Foo()
    { delete pimpl_; }


<a name="CRTP"></a>
### Curiously Recurring Template Pattern

The Curiously Recurring Template Pattern (CRTP) is useful to extract out type-independent but type-customizable functionality in a base class and to mix in that interface/property/behavior into a derived class, customized for the derived class.

This is achieved by creating classes inheriting from a base class template, specializing it on their own type.

- **Since C++23:** A base class that only calls functions of the derived object doesn't have to be a template. Use an explicit object parameter instead (see [Deducing this](#DeducingThis)). CRTP is still needed for static functions, for types and data that each derived class should have its own version of, and if functions are called through a reference to the base class. [P0847](https://wg21.link/p0847)
- **Until C++23:** Use CRTP for all of these.

**Example implementation:**

    // C++23 version, without static_interface(), which still needs the C++98 version
    struct Base {
        void interface(this auto&& self)
        {
            /* ... */
            self.implementation();
            /* ... */
        }
    
        // The default implementation, used by derived classes that don't have their own
        void implementation();
    };
    
    struct Derived1 : Base {
        // This class uses Base's variant of implementation()
    };
    
    struct Derived2 : Base {
        // This class has its own implementation()
        void implementation();
    };
    
    // C++98 version
    template <typename Derived>
    struct Base {
        void interface()
        {
            /* ... */
            static_cast<Derived*>(this)->implementation();
            /* ... */
        }
    
        static void static_interface()
        {
            /* ... */
            Derived::static_implementation();
            /* ... */
        }
    
        // The default implementation may be (if exists) or should be (otherwise) overridden by inheriting in derived classes (see below)
        void implementation();
        static void static_implementation();
    };
    
    // The Curiously Recurring Template Pattern (CRTP)
    struct Derived1 : Base<Derived1> {
        // This class uses Base's variant of implementation()
        //void implementation();
    
        // ... and overrides static_implementation()
        static void static_implementation();
    };
    
    struct Derived2 : Base<Derived2> {
        // This class overrides implementation()
        void implementation();
    
        // ... and uses Base's variant of static_implementation()
        //static void static_implementation();
    };


<a name="Visitor"></a>
### Visitor Pattern

The Visitor Pattern allows adding functionality to a set of classes without "polluting" them with a lot of extra responsibilities, and without having to perform type checking to call the right function for every type. The code for a specific functionality will also be localized to one place. [Stroustrup13](#Stroustrup13) §22.3.2

Every new type requires changes in all visitors. Use ordinary virtual functions if you add types more often than functionality.

- **Since C++17:** If all the types are known in advance, use `std::variant` and `std::visit` (since C++26 also a member function, `object.visit(...)`). The types then need neither a common base class nor an `accept` function. Use the class hierarchy below if you already have one. [cppreference](#cppreference) [`std::visit`](https://en.cppreference.com/cpp/utility/variant/visit2) [`std::variant::visit`](https://en.cppreference.com/cpp/utility/variant/visit)
- **Until C++17:** Use the class hierarchy below.

**Example implementation with `std::variant`:**

    // C++17 version
    class Foo { ... };
    class Bar { ... };
    class Baz { ... };
    
    using FooBarBaz = std::variant<Foo, Bar, Baz>;
    
    struct LogVisitor {
        void operator()(const Foo& foo) const
        { std::cout << "Logging" << foo.fooFunction(); }
    
        void operator()(const Bar& bar) const
        { std::cout << "Logging" << bar.barFunction(); }
    
        void operator()(const Baz& baz) const
        { std::cout << "Logging" << baz.bazFunction(); }
    }; // The compiler reports an error if a type is missing
    
    void doLogging(const FooBarBaz& object)
    { std::visit(LogVisitor{}, object); }

**Example implementation with a class hierarchy:**

    // A simple class hierarchy:
    
    class Base {};
    
    class Foo : public Base {};
    
    class Bar : public Base {};
    
    class Baz : public Base {};

Now, to add a `log` functionality to all derived classes, first create a `Visitor` [Base class](#BaseClasses) with a pure virtual `visit` member function for each `Base` type:

    class Foo;
    class Bar;
    class Baz;
    
    class Visitor {
    public:
        virtual ~Visitor() {}
    
        virtual void visit(Foo* b) = 0;
        virtual void visit(Bar* b) = 0;
        virtual void visit(Baz* b) = 0;
    };

Next, add an `accept(Visitor&)` function to the hierarchy:

    class Base {
    public:
        virtual ~Base() {}
    
        virtual void accept(Visitor& v) = 0;
    };
    
    // C++11 version
    class Foo : public Base {
    public:
        void accept(Visitor& v) override { v.visit(this); }
    };
    
    // C++98 version
    class Foo : public Base {
    public:
        virtual void accept(Visitor& v) { v.visit(this); }
    };
    
    // C++11 version
    class Bar : public Base {
    public:
        void accept(Visitor& v) override { v.visit(this); }
    };
    
    // C++98 version
    class Bar : public Base {
    public:
        virtual void accept(Visitor& v) { v.visit(this); }
    };
    
    // C++11 version
    class Baz : public Base {
    public:
        void accept(Visitor& v) override { v.visit(this); }
    };
    
    // C++98 version
    class Baz : public Base {
    public:
        virtual void accept(Visitor& v) { v.visit(this); }
    };

Finally, create a `LogVisitor` derived class for each derived class with the implementation (we could add more Visitors like this when we need other new functions):

    // C++11 version
    class LogVisitor : public Visitor {
    public:
        void visit(Foo* b) override
        { std::cout << "Logging" << b->fooFunction(); }
    
        void visit(Bar* b) override
        { std::cout << "Logging" << b->barFunction(); }
    
        void visit(Baz* b) override
        { std::cout << "Logging" << b->bazFunction(); }
    };
    
    // C++98 version
    class LogVisitor : public Visitor {
    public:
        virtual void visit(Foo* b)
        { std::cout << "Logging" << b->fooFunction(); }
    
        virtual void visit(Bar* b)
        { std::cout << "Logging" << b->barFunction(); }
    
        virtual void visit(Baz* b)
        { std::cout << "Logging" << b->bazFunction(); }
    };

Usage example:

    void doLogging(Base* b)
    {
        LogVisitor v; // The Visitor we use for logging
        b->accept(v); // Do the logging on whatever derived type object we got
    }


<a name="NVI"></a>
### NVI

Classes designed using the NVI pattern (Non-Virtual Interface) can be useful for performing pre-post operations on code fragments, such as invariant checking, locks etc.

- **Since C++26:** (Provisional) Contracts can replace `assert`: preconditions (`pre`) and postconditions (`post`) in the function declaration, and `contract_assert` in the function body. `pre` and `post` can't be used on virtual functions in C++26, so the non-virtual function is the right place for them. They are planned for virtual functions in C++29. [P2900](https://wg21.link/p2900) [P3097](https://wg21.link/p3097)
- **Until C++26:** Use `assert` in the body of the non-virtual function, as in the example below.

**Example implementation:**

    // C++17 version
    using Mutex = std::shared_mutex;
    using ReadLock = std::shared_lock<Mutex>; // Several threads can read at the same time.
    using WriteLock = std::lock_guard<Mutex>;
    
    // C++14 version
    using Mutex = std::shared_timed_mutex;
    using ReadLock = std::shared_lock<Mutex>; // Several threads can read at the same time.
    using WriteLock = std::lock_guard<Mutex>;
    
    // C++11 version
    using Mutex = std::mutex;
    using ReadLock = std::lock_guard<Mutex>;
    using WriteLock = std::lock_guard<Mutex>;
    
    // C++98 version
    typedef ReaderWriterLock Mutex; // User-defined or from a library, there is no standard mutex.
    class WriteLock {
    private:
        Mutex& mutex_;
        WriteLock(const WriteLock&); // Not implemented to disable copying.
        WriteLock& operator=(const WriteLock&); // Not implemented to disable copying.
    public:
        explicit WriteLock(Mutex& mutex) : mutex_(mutex) { mutex_.acquire(); }
        ~WriteLock() { mutex_.release(); }
    };
    typedef WriteLock ReadLock;
    
    class Base {
    private:
        mutable Mutex mutex_; // Mutable because write_to() is const but must lock it.
        SomeComplexDataType data_;
    public:
        void read_from(std::istream& in) // Note: non-virtual
        {
            WriteLock lock(mutex_); // Modifies data_. Unlocks when leaving the scope, even if an exception is thrown.
            assert(data_.check_invariants() == true); // must be true
            read_from_impl(in, data_);
            assert(data_.check_invariants() == true); // must be true
        }
    
        void write_to(std::ostream& out) const // Note: non-virtual
        {
            ReadLock lock(mutex_); // Only reads data_.
            write_to_impl(out, data_);
        }
    
        virtual ~Base() {} // Virtual because Base is a polymorphic base class.
    private:
        // Called while mutex_ is locked, so they must not call read_from() or write_to().
        virtual void read_from_impl(std::istream& in, SomeComplexDataType& data) = 0;
        virtual void write_to_impl(std::ostream& out, const SomeComplexDataType& data) const = 0;
    };
    
    // C++11 version
    class XMLReaderWriter : public Base {
    private:
        virtual void read_from_impl(std::istream& in, SomeComplexDataType& data) override // Note: Not part of the client interface!
        { ... } // Read XML.
    
        virtual void write_to_impl(std::ostream& out, const SomeComplexDataType& data) const override // Note: Not part of the client interface!
        { ... } // Write XML.
    };
    
    // C++98 version
    class XMLReaderWriter : public Base {
    private:
        virtual void read_from_impl(std::istream& in, SomeComplexDataType& data) // Note: Not part of the client interface!
        { ... } // Read XML.
    
        virtual void write_to_impl(std::ostream& out, const SomeComplexDataType& data) const // Note: Not part of the client interface!
        { ... } // Write XML.
    };
    
    // C++11 version
    class TextReaderWriter : public Base {
    private:
        virtual void read_from_impl(std::istream& in, SomeComplexDataType& data) override { ... }
        virtual void write_to_impl(std::ostream& out, const SomeComplexDataType& data) const override { ... }
    };
    
    // C++98 version
    class TextReaderWriter : public Base {
    private:
        virtual void read_from_impl(std::istream& in, SomeComplexDataType& data) { ... }
        virtual void write_to_impl(std::ostream& out, const SomeComplexDataType& data) const { ... }
    };


<a name="TypeErasure"></a>
### Type Erasure

Type Erasure, or the Runtime-concept Idiom, is a technique providing polymorphism for arbitrary classes, without making virtual functions or templates part of their interface, and without burdening the client with inheritance, factories, class registration, and memory management. A wrapping class provides value semantics and a common interface.

- **Since C++11:** Don't write your own wrapper for callable objects. The standard library has several, such as `std::function` (see [Functor classes](#FunctorClasses)).

**Example implementation:**

    // Free function required to type-erase std::string objects. Must be declared before the wrapper.
    void show(const std::string& obj)
    { std::cout << "Type is std::string" << std::endl; }
    
    // Free function required to type-erase objects of a user-defined class.
    void show(const UserDefined& obj)
    { std::cout << "Type is user-defined" << std::endl; }
    
    // Using shared_ptr to const, elides copies
    // C++11 version
    class TypeErasure {
    public:
        // Templated constructor to allow arbitrary types.
        template <typename T>
        TypeErasure(T obj) : self_(std::make_shared<Model<T>>(std::move(obj))) {}
    
        // "Polymorphic" function. Must not be called for a moved-from object.
        friend void show(const TypeErasure& obj) { obj.self_->show_(); }
    
    private:
        // Abstract base class corresponding to the internal interface being enforced.
        struct Concept {
            virtual ~Concept() = default;
    
            virtual void show_() const = 0;
        };
    
        // Derived class that adapts the interface and holds the actual data.
        template <typename T>
        struct Model : Concept {
            explicit Model(T obj) : data_(std::move(obj)) {}
    
            // Forwarding function
            void show_() const override { show(data_); }
    
            T data_;
        };
    
        std::shared_ptr<const Concept> self_;
    };
    
    // Making a deep copy, enables mutating functions
    // C++11 version
    class TypeErasure {
    public:
        // Templated constructor to allow arbitrary types.
        template <typename T>
        TypeErasure(T obj) : self_{new Model<T>(std::move(obj))} {}
    
        TypeErasure(const TypeErasure& x) : self_{x.self_->copy_()} {}
    
        // Assign to a moved-from object before copying it or calling show().
        TypeErasure(TypeErasure&&) noexcept = default;
    
        TypeErasure& operator=(const TypeErasure& x)
        {
            return *this = TypeErasure{x};
        }
    
        TypeErasure& operator=(TypeErasure&&) noexcept = default;
    
        // "Polymorphic" function.
        friend void show(const TypeErasure& obj) { obj.self_->show_(); }
    
    private:
        // Abstract base class corresponding to the internal interface being enforced.
        struct Concept {
            virtual ~Concept() = default;
    
            virtual std::unique_ptr<Concept> copy_() const = 0;
    
            virtual void show_() const = 0;
        };
    
        // Derived class that adapts the interface and holds the actual data.
        template <typename T>
        struct Model : Concept {
            Model(T obj) : data_(std::move(obj)) {}
    
            std::unique_ptr<Concept> copy_() const override
            { return std::unique_ptr<Concept>(new Model(*this)); }
    
            // Forwarding function
            void show_() const override { show(data_); }
    
            T data_;
        };
    
        std::unique_ptr<Concept> self_;
    };
    
    // C++98 version
    class TypeErasure {
    public:
        // Templated constructor to allow arbitrary types.
        template <typename T>
        TypeErasure(T obj) : self_(new Model<T>(obj)) {}
    
        TypeErasure(const TypeErasure& x) : self_(x.self_->copy_()) {}
    
        TypeErasure& operator=(const TypeErasure& x)
        {
            TypeErasure temp(x);
            std::swap(self_, temp.self_);
            return *this;
        }
    
        ~TypeErasure() { delete self_; }
    
        // "Polymorphic" function.
        friend void show(const TypeErasure& obj) { obj.self_->show_(); }
    
    private:
        // Abstract base class corresponding to the internal interface being enforced.
        struct Concept {
            virtual ~Concept() {}
    
            virtual Concept* copy_() const = 0;
    
            virtual void show_() const = 0;
        };
    
        // Derived class that adapts the interface and holds the actual data.
        template <typename T>
        struct Model : Concept {
            explicit Model(const T& obj) : data_(obj) {}
    
            virtual Concept* copy_() const { return new Model(*this); }
    
            // Forwarding function
            virtual void show_() const { show(data_); }
    
            T data_;
        };
    
        Concept* self_;
    };


<a name="EBO"></a>
### Empty Base Optimization

In order to ensure object identity, empty classes in C++ don't take 0 bytes of memory, but C++ allows compilers to optimize memory usage when inheriting from them to ensure that they don't take any extra space.

- **Since C++20:** Prefer to declare the member `[[no_unique_address]]`, which has the same effect without inheritance. MSVC ignores this attribute and needs `[[msvc::no_unique_address]]` instead.
- **Until C++20:** Use the Empty Base Optimization to save space, or a class that uses it, such as `boost::compressed_pair`. If there are several empty base classes, MSVC only optimizes all of them if the class is declared `__declspec(empty_bases)`.

**Example implementation:**

    class E1 {};
    class E2 {};
    
    // without EBCO
    class Foo {
        E1 e1;
        E2 e2;
        int data;
    }; // sizeof(Foo) = 8
    
    // C++20 version
    class Bar {
        [[no_unique_address]] E1 e1;
        [[no_unique_address]] E2 e2;
        int data;
    }; // sizeof(Bar) = 4
    
    // C++98 version
    class Bar : private E1, private E2 { // Uses the Empty Base Optimization
        int data;
    }; // sizeof(Bar) = 4


References
----------

<a name="Meyers05"></a>
[Meyers05]
"Effective C++", ISBN 0-321-33487-6

<a name="Meyers96"></a>
[Meyers96]
"More Effective C++", ISBN 0-201-63371-X

<a name="Meyers01"></a>
[Meyers01]
"Effective STL", ISBN 0-201-74962-9

<a name="Meyers14"></a>
[Meyers14]
"Effective Modern C++", ISBN 978-1-491-90399-5

<a name="Stepanov09"></a>
[Stepanov09]
"Elements of Programming", ISBN 0-321-63537-X

<a name="Sutter99"></a>
[Sutter99]
"Exceptional C++", ISBN 0-201-61562-2

<a name="Stroustrup13"></a>
[Stroustrup13]
"The C++ Programming Language, 4th Edition", ISBN 978-0-321-56384-2

<a name="CoreGuidelines"></a>
[CoreGuidelines]
"C++ Core Guidelines"
https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines

<a name="Sutter02"></a>
[Sutter02]
"More Exceptional C++", ISBN 0-201-70434-X

<a name="Sutter05"></a>
[Sutter05]
"C++ coding standards - 101 Rules, Guidelines, and Best Practices", ISBN 0-321-11358-6

<a name="cppreference"></a>
[cppreference]
"C++ reference"
https://en.cppreference.com/

[Generic Programming in C++](https://web.archive.org/web/20131205005110/http://www.generic-programming.org/languages/cpp/) (archived in 2013, the site no longer exists)

[More C++ Idioms](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms)
