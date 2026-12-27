C++ STL quick reference
=======================

This document is a collection of design guidelines when using the C++ Standard Template Library.
For brevity and simplicity of use, it does not discuss at length the *whys* of the guidelines, but instead presents references to further reading about the subject.

The guidelines cover C++98 to C++23, with notes on what C++26 changes. C++26 isn't published yet, so those notes are provisional.

Where advice depends on the version of the standard, notes that start with "Since" or "Until" give it for each version, newest first. "Since C++20" includes C++20, and "until C++20" means any version before C++20.


STL overview
------------

STL is mainly based on three fundamental concepts: [Meyers96](#Meyers96) §35

1.  [Containers](#Containers):
    Classes for holding collections of objects.

2.  [Iterators](#Iterators):
    A mechanism for traversing containers and accessing held objects in them.

3.  [Algorithms](#Algorithms):
    Functionality for performing operations on objects in containers, using iterators to traverse them.

- **Since C++20:** [Ranges and views](#Ranges) build on these. They let algorithms take whole containers instead of iterators, and combine operations without storing the results in between.


<a name="Containers"></a>
Containers
----------

The STL containers can be subdivided into two categories:

1.  [Sequence containers](#SequenceContainers):
    Containers oriented towards sequential access of objects.
    The standard sequence containers are `vector`, `deque` and `list`.
    - **Since C++26:** Also `inplace_vector`. [cppreference](#cppreference) [`inplace_vector`](https://en.cppreference.com/cpp/container/inplace_vector)
    - **Since C++11:** Also `array` and `forward_list`.
2.  [Associative containers](#AssociativeContainers):
    Containers oriented towards random access of objects.
    The standard associative containers are `set`, `multiset`, `map` and `multimap`.
    - **Since C++11:** Also `unordered_set`, `unordered_multiset`, `unordered_map` and `unordered_multimap`.

Other types that provide much of what is required by standard containers include `bitset`, `string` and `valarray`.

Additionally, there are [Container adaptors](#ContainerAdaptors) providing specialized interfaces to other containers: `priority_queue`, `queue` and `stack`.

- **Since C++23:** Also `flat_set`, `flat_multiset`, `flat_map` and `flat_multimap`, which look like associative containers but keep their elements sorted in sequence containers. See [flat_set and flat_map](#FlatContainers).

Code should never be written with the goal to generalize the use of a specific container, so that it can be replaced without touching any code that uses it.
Instead, find the container that best matches the required use cases, and use typedefs to clarify syntax and make container replacement easier in the event that it needs to be done. [Meyers01](#Meyers01) §2

Containers should never contain base classes, as this causes slicing (only the base part of derived classes being inserted) which is almost always an error. [CoreGuidelines](#CoreGuidelines) [ES.63](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#res-slice)
To implement containers holding objects of different types, there are these options:

- **Since C++26:** Use `polymorphic<Base>` as the element type. It owns an object of any class derived from `Base`, and copying the container copies the objects. [P3019](https://wg21.link/p3019)
- **Since C++17:** Use `variant<A, B, C>` as the element type if all the types are known in advance. They don't need a common base class, and the objects are stored directly in the container.
- **Since C++11:** Use `unique_ptr<Base>` as the element type, or `shared_ptr<Base>` if the objects have several owners. [CoreGuidelines](#CoreGuidelines) [R.20](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-owner)
- **Until C++11:** Make containers of base class pointers. Containers of `new`:ed raw pointers are prone to leak memory. The best way to avoid this problem is to use smart pointers from a library (but never `auto_ptr`!) [Meyers01](#Meyers01) §3 §7 §8

If objects are deleted through a pointer to `Base`, as `unique_ptr<Base>` does, `Base` must have a virtual destructor. See [Base classes](classes.md#BaseClasses).

`vector` is usually the right container to use by default when it is not obvious that another one should be used, it offers a lot of useful properties that other containers don't provide. [Stroustrup13](#Stroustrup13) §4.4.1 §31.2 §31.4, [Sutter05](#Sutter05) §76, [CoreGuidelines](#CoreGuidelines) [SL.con.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rsl-vector)

A [Sequence container](#SequenceContainers) is the right option when element position matters, especially for insertion. Otherwise, an [Associative container](#AssociativeContainers) is a viable option. [Meyers01](#Meyers01) §1.

It is also useful to categorize containers in terms of memory layout: [Meyers01](#Meyers01) §1

1.  *Contiguous memory containers:*
    Containers that store multiple elements in chunks of contiguous memory.
    These containers are very efficient for ordered access of elements, but can be inefficient when it comes to insertion and deletion of elements.
    The contiguous memory containers are `vector`, `string` and `deque`. A `deque` uses several chunks, so its elements are only contiguous within each chunk.
    - **Since C++26:** Also `inplace_vector`. [cppreference](#cppreference) [`inplace_vector`](https://en.cppreference.com/cpp/container/inplace_vector)
    - **Since C++11:** Also `array`.

2.  *Node-based containers:*
    Containers that store individual elements per chunk of memory.
    These containers are very efficient at insertion and deletion, but can be inefficient when it comes to access.
    The node-based containers are `list`, `forward_list` and all [Associative containers](#AssociativeContainers).

If it is important to avoid movement of existing container elements when inserting or erasing elements, A *Node-based container* is the only option. [Meyers01](#Meyers01) §1

If it is necessary to have the option to reliably revert insertions and erasures, a *Node-based container* is the only option. For multiple-element insertions, the only option is `list`. [Meyers01](#Meyers01) §1

- **Since C++11:** `forward_list` is also an option for multiple-element insertions. [cppreference](#cppreference) [`forward_list::insert_after`](https://en.cppreference.com/cpp/container/forward_list/insert_after)

If iterator, pointer and reference invalidation is a big concern, *Node-based containers* are the only ones that never invalidate them (other than ones pointing to the elements being erased). [Meyers01](#Meyers01) §1

- **Since C++11:** There is one exception. An insertion into an unordered container can cause a rehash, which invalidates all its iterators, but not pointers and references to the elements. [cppreference](#cppreference) [`unordered_set`](https://en.cppreference.com/cpp/container/unordered_set)

STL containers do no locking of their own.

- **Since C++11:** The standard guarantees that multiple threads can read the same container at the same time (by calling `const` member functions, or functions like `begin()` and `find()`), and that multiple threads can write to different containers. They can also modify different elements of the same container, except in a `vector<bool>`. All other access needs synchronization if at least one of the threads writes. [cppreference](#cppreference) [Containers library](https://en.cppreference.com/cpp/container#Thread_safety)
- **Until C++11:** The standard doesn't mention threads. The most you can hope for is that having multiple readers into the same container and having multiple writers to different containers are thread-safe, but not all implementations respect even these guarantees. [Meyers01](#Meyers01) §12

The standard containers implement the Strong Guarantee for these operations: [Sutter99](#Sutter99) §18, [container.reqmts](https://eel.is/c++draft/container.reqmts)

1. Inserting a single element into a node-based container. Erasing by iterator never throws.
    - **Since C++11:** Inserting into an unordered container also requires a hash function that doesn't throw. [unord.req.except](https://eel.is/c++draft/unord.req.except)
2. Multi-element inserts ("iterator range" inserts) into a `list` or `forward_list`.
3. Inserting a single element into a `vector<T>` or `deque<T>`, and erasing from it, under some conditions:
    - **Since C++11:** `T`'s copy and move operations must not throw. Inserting at either end of a `deque` is always strongly exception-safe, and so is inserting at the end of a `vector` if `T` can be copied or has a move constructor that doesn't throw. Declare move operations `noexcept` whenever possible. [vector.modifiers](https://eel.is/c++draft/vector.modifiers) [deque.modifiers](https://eel.is/c++draft/deque.modifiers)
    - **Until C++11:** `T`'s copy constructor and assignment operator must not throw. `push_back()`, and `push_front()` for a `deque`, are always strongly exception-safe.

Don't expect it from other operations, such as multi-element inserts into other containers, `list::sort()`, or `erase_if()` (since C++20). [list.ops](https://eel.is/c++draft/list.ops) [set.erasure](https://eel.is/c++draft/set.erasure)

- **Since C++23:** The flat containers may lose all their elements if one of their functions throws. [P0429](https://wg21.link/p0429) [P1222](https://wg21.link/p1222)

To get the Strong Guarantee for other operations, change a copy of the container, then `swap()` it with the original. The allocators must be equal or be swapped too (`propagate_on_container_swap`), and swapping the functors of an associative container must not throw. [container.reqmts](https://eel.is/c++draft/container.reqmts) [associative.reqmts.except](https://eel.is/c++draft/associative.reqmts.except)

- **Since C++17:** When copying a `pmr` container, pass its allocator to the copy constructor: `pmr::vector<int> temp(v, v.get_allocator());`. Otherwise the copy uses the default memory resource. [mem.poly.allocator.mem](https://eel.is/c++draft/mem.poly.allocator.mem)


<a name="SequenceContainers"></a>
### Sequence containers

These are the sequence containers to consider first. See [Containers](#Containers) for all of them.


#### vector

`vector` has a C-compatible layout (same as an array) and is therefore the container to use when interfacing with a C library.

- **Since C++11:** `array` and `string` have the same layout and can also be used. [cppreference](#cppreference) [`basic_string`](https://en.cppreference.com/cpp/string/basic_string)
- **Until C++11:** `vector` is the only standard container that is guaranteed to have this layout.

`vector` should always be preferred to a dynamically allocated array. To pass a `vector` safely to a C API that expects an array, do it like this: [Meyers01](#Meyers01) §13 §16, [CoreGuidelines](#CoreGuidelines) [SL.con.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rsl-arrays)

    void cApiFunction(const int* ints, size_t numInts);
    
    // C++11 version
    cApiFunction(v.data(), v.size());
    
    // C++98 version
    if (!v.empty()) // &v[0] undefined if vector is empty
        cApiFunction(&v[0], v.size());

For functions of your own that work on a contiguous sequence:

- **Since C++20:** Take a `span<int>`, or a `span<const int>` if the elements are only read. See [span](#Span).
- **Until C++20:** Take a reference to the container, or a pair of iterators.

A `vector` only deals with properly initialized objects. This is not a requirement on `array` and built-in arrays. [Stroustrup13](#Stroustrup13) §31.4.1.3

Never use `vector<bool>` as a container, instead use `deque<bool>`, or `bitset` if the size is known at compile time. [Stroustrup13](#Stroustrup13) §34.2.3, [Meyers01](#Meyers01) §18 [Sutter02](#Sutter02) §6


#### deque

While `vector` should be the default sequence container of choice, `deque` should be used when most insertions and deletions take place at the beginning or at the end of the sequence.
It offers constant-time `insert()` and `erase()` operations at both ends, uses memory in an operating system-friendly way (large `deque`s can be split in multiple blocks of memory of a suitable size), is somewhat easier to use and inherently more efficient for growth. [Sutter02](#Sutter02) §7


#### list

A `list` is implemented as a doubly-linked list and allows inserting and deleting elements without moving existing elements.

A `list` usually has a four-word-per-element memory overhead, and traversal of elements is significantly slower than in a `vector`. [Stroustrup13](#Stroustrup13) §31.4.2


<a name="AssociativeContainers"></a>
### Associative containers

The ordered associative containers (`set`, `multiset`, `map` and `multimap`) store their elements sorted, typically using some kind of balanced binary tree. The unordered versions use hash tables with linked overflow. [Stroustrup13](#Stroustrup13) §31.4.3

The hash table based versions store objects unsorted and can provide constant-time complexity on average instead of logarithmic, but it is linear in the worst case.

- **Since C++11:** Use `unordered_set`, `unordered_multiset`, `unordered_map` and `unordered_multimap` when the order of the elements doesn't matter. [cppreference](#cppreference) [`unordered_set`](https://en.cppreference.com/cpp/container/unordered_set) [`unordered_map`](https://en.cppreference.com/cpp/container/unordered_map)
- **Until C++11:** The standard has no hash table based containers, but there are several libraries that provide them. [Meyers01](#Meyers01) §25

Once a key has been inserted into an associative container, that key must never change in a way that affects how the container orders, hashes or compares it. [Sutter02](#Sutter02) §8

The standard associative containers are optimized for a mixed combination of inserts, erasures, and lookups. But many usage scenarios look more like this: [Meyers01](#Meyers01) §23

1. *Setup phase*, consisting mainly of many inserts (and possibly erasures)
2. *Lookup phase*, consisting mainly of lookups (bulk of the time spent here!)
3. *Reorganize phase*, modifying/replacing data, then returning to lookup again (if needed at all)

In this type of scenario, replacing the container with a sorted `vector` is likely to improve both memory usage and speed considerably (due to caching), assuming that the lookup phase contains only lookups.

- **Since C++23:** Use `flat_set` or `flat_map`, which do this behind the interface of an associative container. See [flat_set and flat_map](#FlatContainers).
- **Until C++23:** Sort a `vector` and search it with the binary search algorithms, as in the example below.

**Example (vector used as a set):**

    vector<Widget> vw;
    
    // Insertion phase
    sort(vw.begin(), vw.end());
    Widget w; // Object to look up
    
    // Lookup using lower_bound
    vector<Widget>::iterator i = lower_bound(vw.begin(), vw.end(), w);
    if (i != vw.end() && !(w < *i)) {
        ...
    }
    
    // Lookup using equal_range
    pair<vector<Widget>::iterator, vector<Widget>::iterator> range =
    equal_range(vw.begin(), vw.end(), w);
    if (range.first != range.second) {
        ...
    }

Object comparison in the ordered associative containers is not done using equality (i.e. `operator==` for the contained type), but equivalence, as defined by a user-defined functor (defaulting to `less()`) that can be designed to sort objects in custom ways. [Meyers01](#Meyers01) §19 §20 §21

- **Since C++11:** The unordered containers use one functor for equality (defaulting to `equal_to`) and one for hashing (defaulting to `hash`). Objects that are equal must have the same hash value. [unord.req](https://eel.is/c++draft/unord.req)


#### set

Avoid in-place key modifications in `set`s, it may break element ordering (if the change affects the equivalence predicate). Instead, change a copy of the element. If no other element in the `set` is equivalent to the copy, replace the original:

- **Since C++17:** Take the original out of the `set` with `extract()`, move the copy into it, and insert it again. This doesn't allocate a new node. [cppreference](#cppreference) [`set::extract`](https://en.cppreference.com/cpp/container/set/extract)
- **Until C++17:** Insert the copy and erase the original. If they are equivalent, erase the original first. [Meyers01](#Meyers01) §22

If another element is equivalent to the copy, decide what to do. The example below leaves the `set` unchanged.

**Example:**

    set<Elem> s;
    Elem elementToChange;
    set<Elem>::iterator i = s.find(elementToChange); // Find element to change
    
    // C++17 version
    if (i != s.end()) {
        Elem e(*i);                         // Copy element
        e.changeSomething();                // Change the copy
        set<Elem>::iterator j = s.find(e);  // Look for an equivalent element
        if (j == s.end() || j == i) {       // No other element is equivalent
            auto node = s.extract(i++);     // Take the original out of the set
            node.value() = std::move(e);    // Replace its value
            s.insert(i, std::move(node));   // Put it back, hint at position if likely to be the same as the original
        }
    }
    
    // C++98 version
    if (i != s.end()) {
        Elem e(*i);                         // Copy element
        e.changeSomething();                // Change the copy
        set<Elem>::iterator j = s.find(e);  // Look for an equivalent element
        if (j == s.end()) {                 // No element is equivalent
            s.insert(i, e);                 // Insert the copy, hint at position if likely to be the same as the original
            s.erase(i);                     // Erase the original
        } else if (j == i) {                // Only the original is equivalent
            s.erase(i++);                   // Erase the original first, it is lost if the insertion throws
            s.insert(i, e);                 // Insert the copy
        }
    }


#### multiset

Avoid in-place key modifications in `multiset`s (see `set`). Equivalent elements are allowed, so there is no need to look for them.


#### map

To add or update elements in a `map`:

- **Since C++17:** Use `insert_or_assign()` if an existing value should be replaced, and `try_emplace()` if it should be kept. `try_emplace()` creates the new value only if it is needed. Unlike `operator[]`, neither function needs the value type to have a default constructor. [cppreference](#cppreference) [`map::insert_or_assign`](https://en.cppreference.com/cpp/container/map/insert_or_assign) [`map::try_emplace`](https://en.cppreference.com/cpp/container/map/try_emplace)
- **Until C++17:** Using `operator[]` is the most efficient method for updating existing elements, while using `insert()` is more efficient for adding new elements. [Meyers01](#Meyers01) §24


<a name="OtherContainers"></a>
### Other containers


#### string

`string` should always be preferred to a dynamically allocated char array. [Meyers01](#Meyers01) §13, [CoreGuidelines](#CoreGuidelines) [SL.str.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rstr-string)

`string` can be implemented in many different ways, so inferring something about its memory use and performance compared to char arrays without consulting the specific implementation's documentation is a bad idea. [Meyers01](#Meyers01) §15

Copies of a `string` may share their characters, depending on the version:

- **Since C++11:** Every `string` has its own characters. Reference counting is no longer allowed. [N2534](https://wg21.link/n2534)
- **Until C++11:** Many `string` implementations use reference counting. If this is a problem, a `vector<char>` can be used instead. [Meyers01](#Meyers01) §13

Using `swap()` on `string`s invalidates iterators, pointers and references to them. [Meyers01](#Meyers01) §1

To pass a `string` to a C API that expects a char array:

- **Since C++11:** Use `c_str()` or `data()`. Both return a null-terminated array. [cppreference](#cppreference) [`basic_string::data`](https://en.cppreference.com/cpp/string/basic_string/data)
- **Until C++11:** Using `c_str()` is the only safe and correct way. The array returned by `data()` doesn't have to be null-terminated. [Meyers01](#Meyers01) §16

Directly or indirectly, use `substr()` to read substrings and `replace()` to write substrings. [Stroustrup13](#Stroustrup13) §36.3.8

For function parameters and substrings that are only read:

- **Since C++17:** Use `string_view`, which refers to existing characters instead of copying them. Make sure that the characters outlive it: never return a `string_view` to a local `string` or store one that refers to a temporary. It isn't necessarily null-terminated, so don't pass its `data()` to a C API that expects that. [CoreGuidelines](#CoreGuidelines) [SL.str.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rstr-view)
- **Until C++17:** Use `const string&` for parameters. `substr()` always copies the characters.


#### forward_list

- **Since C++11:** A `forward_list` is implemented as a singly-linked list and is ideal for empty and very short sequences that are typically traversed from the beginning. [Stroustrup13](#Stroustrup13) §31.4.2


<a name="ContainerAdaptors"></a>
### Container adaptors

The STL container adaptors provide a different interface to an underlying container. They do not offer direct access to it and don't offer iterators or subscripting. [Stroustrup13](#Stroustrup13) §31.5

- **Since C++23:** The flat containers are exceptions. They all have iterators, and `flat_map` also has subscripting.


#### stack

The `stack` adaptor eliminates the non-stack operations on its container from the interface. [Stroustrup13](#Stroustrup13) §31.5.1


#### queue

The `queue` adaptor is an interface to a container that allows the insertion of elements at the `back()` and the extraction of elements at the `front()`. [Stroustrup13](#Stroustrup13) §31.5.2


#### priority_queue

The `priority_queue` adaptor is a queue in which each element is given a priority that controls the order in which the elements get to the `top()`. [Stroustrup13](#Stroustrup13) §31.5.3


<a name="FlatContainers"></a>
#### flat_set and flat_map

- **Since C++23:** `flat_set`, `flat_multiset`, `flat_map` and `flat_multimap` have almost the same interface as the ordered [Associative containers](#AssociativeContainers), but keep their elements sorted in a `vector`, or in another sequence container with random access. [cppreference](#cppreference) [`flat_set`](https://en.cppreference.com/cpp/container/flat_set) [`flat_map`](https://en.cppreference.com/cpp/container/flat_map)
- **Until C++23:** Use a sorted `vector`, as in the example under [Associative containers](#AssociativeContainers).

Use them when the elements are inserted once, or rarely, and are often looked up or traversed. Don't use them if:

- Elements are often inserted or erased one at a time. Every insertion or erasure takes linear time.
- Iterators, pointers or references to the elements must stay valid. Any insertion or erasure can invalidate them.

To use them well:

- Insert all the elements in one operation, with the constructor or `insert_range()`, so that they are only sorted once.
- If the elements already are sorted and there are no duplicates, use `insert(sorted_unique, begin, end)`, which doesn't sort them again. The behavior is undefined if that isn't true. The `multi` versions use `sorted_equivalent`, which allows duplicates.
- Write `auto&& [key, value]` or `auto [key, value]` in loops that change the values. `flat_map` keeps keys and values in two containers, so its elements are pairs of references that are created when they are needed, and `auto&` doesn't compile.
- `flat_map<int, bool>` isn't allowed, since it would keep the values in a `vector<bool>`. Choose another container for them: `flat_map<int, bool, less<int>, vector<int>, deque<bool>>`.
- To change many elements, take out the underlying containers with `std::move(m).extract()` and put them back with `replace()`. They must then be sorted, and only the `multi` versions allow duplicates. This `extract()` is not the one that `set` and `map` have, which takes out a single element. [cppreference](#cppreference) [`flat_map::extract`](https://en.cppreference.com/cpp/container/flat_map/extract) [`flat_map::replace`](https://en.cppreference.com/cpp/container/flat_map/replace)

**Example:**

    // C++23 version
    flat_map<string, int> scores;
    scores.insert_range(results); // Sorts once, however many results there are
    
    for (auto&& [name, score] : scores)
        score += 10;


Container functions
-------------------

The standard containers provide a compatible set of functions.


#### empty()

Tells if the container is empty in constant time.


#### size()

Gives the size of the container (number of elements). Should never be used to compare with 0 to check if empty, use `empty()` instead.

- **Since C++11:** `size()` takes constant time in all containers that have it (`forward_list` doesn't), but `empty()` states the intent more clearly. [cppreference](#cppreference) [`list::size`](https://en.cppreference.com/cpp/container/list/size)
- **Until C++11:** `size()` may take linear time in a `list`, while `empty()` always takes constant time. [Meyers01](#Meyers01) §4


#### capacity()

Gives the current number of elements the container has allocated space for (usually more than `size()` for performance reasons).


#### reserve()

Should be used to avoid unnecessary reallocations when the size of the container can be anticipated.
Usually reserves more than the given number for performance reasons. `vector` does nothing if the given size is smaller than the current one. [Meyers01](#Meyers01) §14

For `string`, giving a smaller size than the current one has a different effect depending on the version:

- **Since C++26:** It does nothing. `reserve()` can no longer be called without an argument, use `shrink_to_fit()` instead. [cppreference](#cppreference) [`basic_string::reserve`](https://en.cppreference.com/cpp/string/basic_string/reserve)
- **Since C++20, until C++26:** It does nothing. Calling `reserve()` without an argument is deprecated, use `shrink_to_fit()` instead. [cppreference](#cppreference) [`basic_string::reserve`](https://en.cppreference.com/cpp/string/basic_string/reserve)
- **Until C++20:** It may shrink the allocated memory. [Meyers01](#Meyers01) §14


#### swap()

Swaps the contents of two containers of the same type.

To trim excess capacity in `vector` and `string` containers:

- **Since C++11:** Call `shrink_to_fit()`. It is only a request, so the implementation may ignore it. [cppreference](#cppreference) [`vector::shrink_to_fit`](https://en.cppreference.com/cpp/container/vector/shrink_to_fit)
- **Until C++11:** Use `swap()` with a temporary copy (the "shrink-to-fit" idiom). [Meyers01](#Meyers01) §17

**Example:**

    // C++11 version
    v.shrink_to_fit();
    s.shrink_to_fit();
    
    // C++98 version
    vector<int>(v.begin(), v.end()).swap(v);
    string(s.begin(), s.end()).swap(s);

`swap()` can also be used to both clear a container and to reduce its capacity to the minimum possible at the same time:

    vector<int>().swap(v);
    string().swap(s);


### Range-based functions

The range-based functions take two iterators, defining a range into a container. They should be preferred to their single-element counterparts because they are easier to write, express their intent more clearly, and exhibit better performance. [Meyers01](#Meyers01) §5

- **Since C++23:** Prefer the versions that take a whole range instead of two iterators, for example another container or a [view](#Views). They are described under [Range-based constructor](#RangeBasedConstructor) and [Range-based insert()](#RangeBasedInsert).

All containers offer a [Range-based constructor](#RangeBasedConstructor) and [Range-based erase()](#RangeBasedErase). All [Sequence containers](#SequenceContainers) offer a [Range-based insert()](#RangeBasedInsert) and [Range-based assign()](#RangeBasedAssign).

- **Since C++11:** There are two exceptions. An `array` has a fixed size and offers none of these functions, and a `forward_list` offers `insert_after()` and `erase_after()` instead of `insert()` and `erase()`.


<a name="RangeBasedConstructor"></a>
#### Range-based constructor

    container::container(InputIterator begin, inputIterator end);

When using iterator-based constructors, it is best to not use anonymous iterators but to declare them explicitly. This avoids invoking C++'s "most vexing parse" by accident: [Meyers01](#Meyers01) §6

- **Since C++23:** Create the container from a whole range, with `ranges::to<list>()` or the constructor `list<int> data(from_range, r)`. [P1206](https://wg21.link/p1206)
- **Since C++11:** Braces also avoid it, because they can't be part of a function declaration. Don't use them if the elements can be created from the iterators themselves, since the braces then form a list of two elements.
- **Until C++11:** Declaring the iterators explicitly is the clearest way.

**Example:**

    // Incorrect!
    list<int> data(istream_iterator<int>(file), istream_iterator<int>());
    
    // Correct, but unclear
    list<int> data((istream_iterator<int>(file)), istream_iterator<int>());
    
    // Correct and clear
    
    // C++23 version
    auto data = views::istream<int>(file) | ranges::to<list>();
    
    // C++11 version
    list<int> data{istream_iterator<int>(file), istream_iterator<int>()};
    
    // C++98 version
    istream_iterator<int> dataBegin(file);
    istream_iterator<int> dataEnd;
    list<int> data(dataBegin, dataEnd);


<a name="RangeBasedInsert"></a>
#### Range-based insert()

    // For Sequence containers
    
    // C++11 version
    iterator container::insert(  // Returns the position of the first inserted element
        const_iterator position, // Where to insert
        InputIterator begin,     // Start of range to insert
        InputIterator end        // End of range to insert
    );
    
    // C++98 version
    void container::insert(
        iterator position,   // Where to insert
        InputIterator begin, // Start of range to insert
        InputIterator end    // End of range to insert
    );
    
    // For Associative containers
    void container::insert(InputIterator begin, InputIterator end);

Loops using `push_front()` or `push_back()`, and `copy()` being passed `front_inserter` or `back_inserter` should typically be replaced with range-based insertion. [Meyers01](#Meyers01) §5
Note that `push_front()` and `front_inserter` reverse the order of the elements, and range-based insertion doesn't. Pass reverse iterators to get the same result.

- **Since C++23:** `insert_range()`, `append_range()`, `prepend_range()` and `assign_range()` take a whole range, such as another container, instead of two iterators. [P1206](https://wg21.link/p1206)


<a name="RangeBasedErase"></a>
#### Range-based erase()

    // For Sequence containers
    
    // C++11 version
    iterator container::erase(const_iterator begin, const_iterator end);
    
    // C++98 version
    iterator container::erase(iterator begin, iterator end);
    
    // For Associative containers
    
    // C++11 version
    iterator container::erase(const_iterator begin, const_iterator end);
    
    // C++98 version
    void container::erase(iterator begin, iterator end);

See [Erasing](#Erasing) about how to use range-based `erase()`.


<a name="RangeBasedRemove"></a>
#### Range-based remove()

This is a standard algorithm, not a member function of the containers:

    ForwardIterator remove(ForwardIterator begin, ForwardIterator end, const T& value);

It assigns to the elements, so it can be used on [Sequence containers](#SequenceContainers) but not on [Associative containers](#AssociativeContainers). The `.remove()` member function of `list` and `forward_list` takes a value instead of a range, and also erases the elements.

See [Erasing](#Erasing) about how to use range-based `remove()`.


<a name="RangeBasedAssign"></a>
#### Range-based assign()

    void container::assign(InputIterator begin, InputIterator end);


<a name="Iterators"></a>
Iterators
---------

Iterators can be classified into five categories depending on the functionality they implement:

1.  *Input iterators:*
    Read-only, single-pass container traversal.

2.  *Output iterators:*
    Write-only, single-pass container traversal.

3.  *Forward iterators:*
    Input+(Output) functionality, multi-pass forward traversal.

4.  *Bidirectional iterators:*
    Forward iterator functionality + backwards traversal.

5.  *Random access iterators:*
    Bidirectional iterator functionality + non-sequential access (classic pointers are of this category).
    Only supported by `vector`, `string`, `array` and `deque`.

- **Since C++20:** There is a sixth category, *contiguous iterators*: random access iterators to elements that are adjacent in memory. Pointers and the iterators of `vector` (except `vector<bool>`), `string` and `array` are of this category.

All STL [Containers](#Containers) offer four types of iterators:  `iterator`, `const_iterator`, `reverse_iterator` and `const_reverse_iterator`.

- **Since C++11:** The unordered containers and `forward_list` don't offer the two reverse types.

All STL [Containers](#Containers) offer the `begin()` and `end()` functions returning iterators for that container.

- **Since C++11:** `cbegin()` and `cend()` always return `const_iterator`s.

An `iterator` can be implicitly converted into a `const_iterator`, and a `reverse_iterator` into a `const_reverse_iterator`. Converting an `iterator` into a `reverse_iterator` must be done explicitly, for example `Container::reverse_iterator ri(i);`.
The `.base()` function of the reverse variants returns their corresponding forward variant. [Stroustrup13](#Stroustrup13) §33.2.1

`iterator_traits` can be used to obtain information about an iterator, such as the underlying value type, even if the iterator is of a simple pointer type. [Stroustrup13](#Stroustrup13) §33.1.3

To find an optimal algorithm based on an iterator's category:

- **Since C++20:** Constrain the overloads with the iterator concepts, such as `forward_iterator` and `random_access_iterator`.
- **Until C++20:** Use the type of the `iterator_category` member of `iterator_traits` (an "iterator tag" type containing no data) to select an overload. [Stroustrup13](#Stroustrup13) §33.1.3

To choose between a container's iterator types:

- **Since C++11:** Prefer `const_iterator` whenever the element isn't modified through the iterator. The insertion and erasure functions accept it. [Meyers14](#Meyers14) §13
- **Until C++11:** For container insertion or erasure, typically prefer using the normal iterator even when other options are available. [Meyers01](#Meyers01) §26

To convert from the const variants of a container's iterators into the non-const variants:

- **Since C++11:** Erase an empty range, which changes nothing and returns a normal iterator. Use the older method for `array` and `forward_list`, which have no `erase()`, and for elements that can't be assigned. [cppreference](#cppreference) [`vector::erase`](https://en.cppreference.com/cpp/container/vector/erase)
- **Until C++11:** Use `distance()` and `advance()`. [Meyers01](#Meyers01) §27

**Example:**

    Container c;
    Container::const_iterator ci = c.begin(); // Must refer to a position in c
    
    // C++11 version
    Container::iterator i = c.erase(ci, ci);
    
    // C++98 version
    Container::iterator i(c.begin());
    advance(i, distance<Container::const_iterator>(i, ci));

To emulate insertion at a position specified by a `reverse_iterator` `ri`, insert at the position `ri.base()`. [Meyers01](#Meyers01) §28

To erase at a position specified by a `reverse_iterator` `ri`, erase at the element preceding `ri.base()`: [Meyers01](#Meyers01) §28

    container.erase((++ri).base());

To read characters from a stream efficiently, use `istreambuf_iterator`s: [Meyers01](#Meyers01) §29

    ifstream inputFile("data.txt");
    
    // C++11 version
    string fileData{istreambuf_iterator<char>(inputFile), istreambuf_iterator<char>()}; // With parentheses, this would declare a function
    
    // C++98 version
    istreambuf_iterator<char> dataBegin(inputFile);
    istreambuf_iterator<char> dataEnd;
    string fileData(dataBegin, dataEnd);


### User-defined iterators

User-defined container classes that implement the `iterator` and `const_iterator` types as well as the `begin()` and `end()` functions can be used with [standard algorithms](#Algorithms).

- **Since C++23:** `begin()` and `end()` can each be written once for const and non-const containers, with an explicit object parameter (see [Deducing this](classes.md#DeducingThis)). [P0847](https://wg21.link/p0847)
- **Until C++23:** Write a const and a non-const version of each.

The `iterator_traits` template defines a set of member types, which are used by some algorithms when determining certain properties of the iterators passed to them. Its default definition obtains these types from the iterator itself, and there are specializations for pointers.
The easiest way to provide the required types is as nested typedefs in the user-defined iterator class: `iterator_category`, `value_type`, `difference_type`, `pointer` and `reference`.
It is also possible to specialize `iterator_traits` to provide custom typedefs.

- **Since C++20:** Write the typedefs yourself, and check the class with the concept for its category, for example `static_assert(forward_iterator<MyIterator>);`. The base class `iterator` is deprecated. [CoreGuidelines](#CoreGuidelines) [T.150](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rt-check-class), [cppreference](#cppreference) [`iterator`](https://en.cppreference.com/cpp/iterator/iterator)
- **Since C++17, until C++20:** Write the typedefs yourself. The base class `iterator` is deprecated. [cppreference](#cppreference) [`iterator`](https://en.cppreference.com/cpp/iterator/iterator)
- **Until C++17:** Write the typedefs yourself, or inherit them from the base class `iterator`, for example `iterator<forward_iterator_tag, T>`.


#### Iterators from nested containers

For containers with a nested internal container, the user-defined iterators simply need to delegate types and methods to the underlying container.

**Example:**

    class UserDefined
    {
    private:
        vector<int> internal;
    public:
        typedef vector<int>::iterator iterator;
        typedef vector<int>::const_iterator const_iterator;
    
        // C++23 version
        auto begin(this auto&& self) { return self.internal.begin(); } // Returns a const_iterator if self is const
        auto end(this auto&& self) { return self.internal.end(); }
    
        // C++98 version
        iterator begin() { return internal.begin(); }
        iterator end() { return internal.end(); }
        const_iterator begin() const { return internal.begin(); }
        const_iterator end() const { return internal.end(); }
    };


#### Iterators from pointers

Since C pointers are legal iterators, delegation can also be made from C arrays.

**Example:**

    class UserDefined
    {
    private:
        int internal[100];
    public:
        typedef int* iterator;
        typedef const int* const_iterator;
    
        // C++23 version
        auto begin(this auto&& self) { return &self.internal[0]; } // Returns a const_iterator if self is const
        auto end(this auto&& self) { return self.internal + 100; }
    
        // C++98 version
        iterator begin() { return &internal[0]; }
        iterator end() { return internal + 100; }
        const_iterator begin() const { return &internal[0]; }
        const_iterator end() const { return internal + 100; }
    };


#### Iterators for new containers

The typical way of defining containers and their iterators is as follows:

1.  Forward declare the iterator class.
2.  Define the container.
3.  In the container, make the iterator a friend class.
4.  Define the iterator.

An iterator for a new container type must define all the operators needed to support the required operations associated with its category.

For *Input iterators*, the required operators are `operator++` for advancing the iterator, `operator*` to dereference it, and `operator==` and `operator!=` for comparison.

- **Since C++20:** `operator==` is enough for comparison, since the compiler uses it for `!=` too. For the range algorithms and views, the iterator doesn't have to be copyable, and only has to be comparable with a *sentinel*, which can have another type. [iterator.concept.input](https://eel.is/c++draft/iterator.concept.input)
- **Since C++11:** Iterators must also be swappable. `std::swap()` works for them without any extra code.

For *Output iterators*, the iterator must be dereferencable as an lvalue.

For *Forward iterators*, input functionality is required, and multi-pass forward traversal must be possible. They must also have a default constructor. Output functionality is optional. A `const_iterator` doesn't have it. [forward.iterators](https://eel.is/c++draft/forward.iterators)

- **Since C++20:** They must be copyable for the range algorithms and views too. [iterator.concept.forward](https://eel.is/c++draft/iterator.concept.forward)

For *Bidirectional iterators*, `operator--` for advancing in the reverse direction must be added.

For *Random access iterators*, arithmetic operators, comparison operators, compound assignment operators and the index operator are also required.

- **Since C++20:** `operator<=>` is enough for `<`, `>`, `<=` and `>=`.


<a name="Algorithms"></a>
Algorithms
----------

Prefer the use of algorithms to hand-written loops whenever possible. There are many advantages: [Meyers01](#Meyers01) §43, [CoreGuidelines](#CoreGuidelines) [ES.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#res-lib)
- Efficiency: Algorithms are often more efficient than the loops programmers produce.
- Correctness: Writing loops is more subject to errors than is calling algorithms.
- Maintainability: Algorithm calls often yield code that is clearer and more straightforward than the corresponding explicit loops.

How to call them depends on the version:

- **Since C++20:** Prefer the versions in the namespace `ranges`, which take a whole container: `ranges::sort(v)`. See [Range algorithms](#RangeAlgorithms). For loops that select or transform elements, see [Views](#Views).
- **Until C++20:** Pass two iterators: `sort(v.begin(), v.end())`.

Algorithm functions like `count()`, `find()`, `lower_bound()`, `upper_bound()` and `equal_range()` often come as container member functions in addition to a non-member version.
When there are container member functions with the same names as non-member algorithm functions, prefer the member function; it is likely to be optimized for use with the specific container type and works consistently with the container's other member functions. [Meyers01](#Meyers01) §44

When using algorithms to expand containers, make sure the destination range is big enough. [CoreGuidelines](#CoreGuidelines) [SL.con.3](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rsl-bounds)
A common mistake is to use the container's `.end()` iterator as the destination. This is wrong, as it points outside of the container.
The correct solution is often to use `back_inserter()`, `front_inserter()` or `inserter()`, depending on the use case and which of these are available.
Using `.reserve()` in advance, for `vector`s and `string`s, can reduce the number of reallocations.
When overwriting an entire container, the inserters are not necessary, but then use `.resize()` to ensure that for instance a `vector` can hold the new range of values. [Meyers01](#Meyers01) §30

- **Since C++23:** `append_range()` makes room by itself, so it needs no inserter. Pass it a [view](#Views) if the elements should be selected or transformed: `v.append_range(numbers | views::filter(isEven))`. [P1206](https://wg21.link/p1206)

Functors typically make better algorithm parameters than functions, enabling optimization through inlining which often outperforms corresponding algorithm functions in C. [Meyers01](#Meyers01) §46, [CoreGuidelines](#CoreGuidelines) [T.40](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rt-fo)

- **Since C++20:** A functor that only picks out a member to compare isn't needed. Pass the member as a projection instead (see [Range algorithms](#RangeAlgorithms)).
- **Since C++11:** Use lambda expressions, which are functors that can be written directly in the algorithm call. [CoreGuidelines](#CoreGuidelines) [F.11](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-lambda)
- **Until C++11:** Write a functor class. It is also more portable than a function, as different implementations of STL may have problems compiling code that uses algorithms used together with functions. [Meyers01](#Meyers01) §46

Algorithms cannot change the number of elements in a container, because they don't know what container they are operating on (accessing it only through iterators.)

Using STL algorithms to solve complex problems in one go can lead to "write-only code" that is very difficult to read and understand.
Use good judgment and split up the problem or use alternative ways to solve the problem when it leads to clearer code. [Meyers01](#Meyers01) §47


<a name="Searching"></a>
### Searching

There are many STL algorithms that can be used for searching. The options can be summarized as follows: [Meyers01](#Meyers01) §45

If you just want to know if a specific value exists:
- In an unsorted range:
    - **Since C++23:** `ranges::contains()` [cppreference](#cppreference) [`ranges::contains`](https://en.cppreference.com/cpp/algorithm/ranges/contains)
    - **Until C++23:** `find()`
- In a sorted range: `binary_search()`
- In a `set`, `map`, `multiset` or `multimap`:
    - **Since C++20:** `.contains()` [cppreference](#cppreference) [`set::contains`](https://en.cppreference.com/cpp/container/set/contains)
    - **Until C++20:** `.count()` in a `set` or `map`, `.find()` in a `multiset` or `multimap`

If you want to know if a specific value exists and also where it is:
- In an unsorted range: `find()`
- In a sorted range: `equal_range()`
- In a `set` or `map`: `.find()`
- In a `multiset` or `multimap`: `.find()` or `.lower_bound()` (depending on if you need only one element or specifically the first one)

If you want to find the first object with a value not preceding a specific value:
- In an unsorted range: `find_if()`
- In a sorted range: `lower_bound()`
- In a `set` or `map`: `.lower_bound()`
- In a `multiset` or `multimap`: `.lower_bound()`

If you want to find the first object with a value succeeding a specific value:
- In an unsorted range: `find_if()`
- In a sorted range: `upper_bound()`
- In a `set` or `map`: `.upper_bound()`
- In a `multiset` or `multimap`: `.upper_bound()`

If you want to count how many objects have a specific value:
- In an unsorted range: `count()`
- In a sorted range: `equal_range()`, then `distance()`
- In a `set` or `map`: `.count()`
- In a `multiset` or `multimap`: `.count()`

If you want to find all objects that have a specific value:
- In an unsorted range: `find()` (iteratively)
- In a sorted range: `equal_range()`
- In a `set` or `map`: `.equal_range()`
- In a `multiset` or `multimap`: `.equal_range()`


<a name="Sorting"></a>
### Sorting

There are many sorting algorithms offered by STL, and they solve different problems. Use the right one to solve the problem in the most efficient way: [Meyers01](#Meyers01) §31
- To fully sort a `vector`, `string`, `deque` or `array`, use `sort()` or `stable_sort()`.
- To put the top n elements of a `vector`, `string`, `deque` or `array` in front, use `partial_sort()`.
- To identify the element at position n, or to put the top n elements in front without sorting them, use `nth_element()`. It does move elements.
- To separate the elements of a standard [Sequence container](#SequenceContainers) or array into those that do and those that don't satisfy some criterion, use `partition()` or `stable_partition()`.
- To (stably) sort a `list`, use its `.sort()` member function. Performing partial sorts etc. on `list`s has to be done indirectly.

`sort()`, `partial_sort()` and `nth_element()` sort elements with equivalent values any way they want to. `stable_sort()` is the only option that preserves the order of equivalent elements.

`nth_element()` can be used not only to find the top n elements of a range, it can also be used to find the median value at a particular percentile.

`partition()` reorders elements in a range so that all elements satisfying a particular criterion are at the beginning of the range.

The ordered [Associative containers](#AssociativeContainers) cannot be sorted (they already are).

`partition()` requires only forward iterators and `stable_partition()` only bidirectional iterators, so they can be used on all [Sequence container](#SequenceContainers) types.

- **Since C++11:** There is one exception. `forward_list` has only forward iterators, so `stable_partition()` can't be used on it.

The sorting algorithms do different jobs. Choose one that doesn't do more than you need: [alg.sorting](https://eel.is/c++draft/alg.sorting), [alg.partitions](https://eel.is/c++draft/alg.partitions)
- `partition()`: Linear.
- `stable_partition()`: Linear with enough extra memory, otherwise N log N.
- `nth_element()`: Linear on average.
- `partial_sort()`: N log M to sort the first M elements.
- `sort()`: N log N.
- `stable_sort()`: N log N with enough extra memory, otherwise N log² N.

Many algorithms require containers to be sorted: [Meyers01](#Meyers01) §34
- `binary_search()`
- `lower_bound()`
- `upper_bound()`
- `equal_range()`
- `set_union()`
- `set_intersection()`
- `set_difference()`
- `set_symmetric_difference()`
- `merge()`
- `inplace_merge()` (sorted in two parts, one after the other)
- `includes()`
- `unique()` (not required but customary)
- `unique_copy()` (not required but customary)

The first four only require that the elements are partitioned with respect to the searched value, which they always are in a sorted range. [alg.binary.search.general](https://eel.is/c++draft/alg.binary.search.general)

By default, binary_search assumes that a range is sorted by `less()`, so when this is not the case it must be passed the same comparison function that the container was sorted with.


<a name="Erasing"></a>
### Erasing

To erase objects with a specific value from an [Associative container](#AssociativeContainers), use `c.erase(value);`. For [Sequence containers](#SequenceContainers) and `string`:

- **Since C++20:** Use `erase(c, value);`, which works for all of them except `array`. [cppreference](#cppreference) [`erase`](https://en.cppreference.com/cpp/container/vector/erase2)
- **Until C++20:** Different methods should be used depending on the type of container: [Meyers01](#Meyers01) §9 §32
    - For the `list` container, the best method is: `c.remove(value);`
    - For `vector`, `string`, and `deque`, the best method is the "erase-remove-idiom": `c.erase(remove(c.begin(), c.end(), value), c.end());`

For predicate-based erasing:

- **Since C++20:** Use `erase_if(c, predicate);`, which works for both kinds of containers. [cppreference](#cppreference) [`erase_if`](https://en.cppreference.com/cpp/container/vector/erase2)
- **Until C++20:** In [Sequence containers](#SequenceContainers), simply use `remove_if()` instead of `remove()`. For the [Associative containers](#AssociativeContainers), there are two approaches, both shown in the C++98 version below. [Meyers01](#Meyers01) §9

**Example:**

    Container<int> c;
    
    // C++20 version
    erase_if(c, badValueFunction);
    
    // C++98 version
    
    // Easier but less efficient:
    Container<int> goodValues; // Temporary containing values to keep
    remove_copy_if(c.begin(), c.end(), inserter(goodValues, goodValues.end()), badValueFunction);
    c.swap(goodValues);
    
    // Harder but more efficient:
    for (Container<int>::iterator i = c.begin(); i != c.end(); /*nothing*/) {
        if (badValueFunction(*i))
            c.erase(i++); // Postfix increment!
        else
            ++i;
    }

To do something in addition to erasing with each element (like logging):

- **Since C++11:** Use the return value of `erase()`, as in the loop below. This works for both kinds of containers.
- **Until C++11:** For [Associative containers](#AssociativeContainers), `erase()` doesn't return an iterator, but the second approach above just needs to be extended. For [Sequence containers](#SequenceContainers) the return value of `erase()` must be used, as in the loop below.

**Example:**

    for (Container<int>::iterator i = c.begin(); i != c.end(); ) {
        if (badValueFunction(*i)) {
            // Do something extra
            i = c.erase(i);
        } else
            ++i;
    }

Despite its name, `remove()` doesn't actually remove elements from containers. It just moves elements that are not to be removed up to the front of the container, overwriting as it goes, and returning the iterator to the new logical end of the range.
Feeding this into the range-based version of `erase()` will erase what's left at the end of the container. The same goes for `remove_if()` and `unique()`. For lists, the `.unique()` member function does full erasing, just like `.remove()`. [Meyers01](#Meyers01) §32 [Sutter02](#Sutter02) §2

Erasing in a container of pointers can easily lead to resource leaks.

- **Since C++11:** Store smart pointers such as `unique_ptr` in the container. Erasing one also deletes its object. [CoreGuidelines](#CoreGuidelines) [R.20](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-owner)
- **Until C++11:** One solution is to iterate over the container, deleting and setting pointers to null, then using the "erase-remove idiom" to eliminate the null pointers in the container (assuming no null pointers should be kept). [Meyers01](#Meyers01) §33


<a name="Summarizing"></a>
### Summarizing

To perform custom summarizing of elements in some range:

- **Since C++23:** Use `ranges::fold_left()` with a start value and a binary functor. The result has the type that the functor returns, so summing the values 0.5 and 0.5 from the start value `0` gives 1.0. [cppreference](#cppreference) [`ranges::fold_left`](https://en.cppreference.com/cpp/algorithm/ranges/fold_left)
- **Until C++23:** Use `accumulate()` together with a stateless binary functor returning objects of the type the container holds, or `for_each()` together with a unary functor storing the sum and a function to retrieve the final result afterwards. [Meyers01](#Meyers01) §37 The result of `accumulate()` has the type of the start value, so summing the values 0.5 and 0.5 from the start value `0` gives 0. Start from `0.0` instead.

If the elements can be combined in any order:

- **Since C++17:** `reduce()` can do the work in parallel. The functor must be associative and commutative, otherwise the result can differ between runs. [cppreference](#cppreference) [`reduce`](https://en.cppreference.com/cpp/algorithm/reduce)


<a name="Ranges"></a>
Ranges and views
----------------

A range is anything with a beginning and an end, such as a container. A view is a range that is cheap to pass around. It normally refers to elements that are stored somewhere else, or computes them when they are needed.

- **Since C++20:** The algorithms have versions that take ranges, and there are views to combine them with. [P0896](https://wg21.link/p0896), [cppreference](#cppreference) [Ranges library](https://en.cppreference.com/cpp/ranges)
- **Until C++20:** Use [Algorithms](#Algorithms) with iterators, or a library such as [range-v3](https://github.com/ericniebler/range-v3).


<a name="RangeAlgorithms"></a>
### Range algorithms

- **Since C++20:** Prefer `ranges::sort(v)` to `sort(v.begin(), v.end())`. The iterators can't belong to different containers by mistake, and the arguments are checked against concepts, so errors are reported at the call. [cppreference](#cppreference) [Constrained algorithms](https://en.cppreference.com/cpp/algorithm/ranges)
- **Until C++20:** Pass two iterators.

There are some differences from the versions that take iterators:

- They accept a *projection*, which picks out what to compare. It replaces many small functors, as in the example below.
- By default, those that sort elements or need them to be sorted, such as `ranges::sort()` and `ranges::lower_bound()`, require all the comparison operators, not just `<`. If the type only has `operator<`, pass `less<>()`: `ranges::sort(v, less<>())`.
- If the argument is a temporary container, the result is a `ranges::dangling` object instead of an iterator, so using it as an iterator doesn't compile. [cppreference](#cppreference) [`ranges::dangling`](https://en.cppreference.com/cpp/ranges/dangling)
- Some of them return more. `ranges::remove()` returns the whole range of elements to erase, not only where it begins. [cppreference](#cppreference) [`ranges::remove`](https://en.cppreference.com/cpp/algorithm/ranges/remove)

To run an algorithm in parallel:

- **Since C++26:** Pass an execution policy, `ranges::sort(execution::par, v)`. The range must have random access and a known size. [P3179](https://wg21.link/p3179)
- **Since C++17, until C++26:** Use the version that takes iterators, `sort(execution::par, v.begin(), v.end())`.
- **Until C++17:** The standard has no parallel algorithms.

**Example:**

    // C++20 version
    ranges::sort(employees, {}, &Employee::name); // {} is the default comparison
    
    // C++11 version
    sort(employees.begin(), employees.end(),
        [](const Employee& lhs, const Employee& rhs) { return lhs.name < rhs.name; });
    
    // C++98 version
    struct LessName
    {
        bool operator()(const Employee& lhs, const Employee& rhs) const
        { return lhs.name < rhs.name; }
    };
    
    sort(employees.begin(), employees.end(), LessName());


<a name="Views"></a>
### Views

- **Since C++20:** Combine views with `|` to select and transform elements. Nothing is computed until the elements are read, and no containers are needed for the steps in between.
- **Until C++20:** Write a loop.

To store the result in a container:

- **Since C++23:** End with `ranges::to<vector>()`. [cppreference](#cppreference) [`ranges::to`](https://en.cppreference.com/cpp/ranges/to)
- **Since C++20, until C++23:** Use the container's constructor. It needs two iterators of the same type, which some views only have after `views::common`. [cppreference](#cppreference) [`views::common`](https://en.cppreference.com/cpp/ranges/common_view)

**Example:**

    // The squares of the even numbers
    
    // C++23 version
    auto squares = numbers | views::filter(isEven) | views::transform(square) | ranges::to<vector>();
    
    // C++20 version
    auto view = numbers | views::filter(isEven) | views::transform(square) | views::common;
    vector<int> squares(view.begin(), view.end());
    
    // C++11 version
    vector<int> squares;
    for (int n : numbers)
        if (isEven(n))
            squares.push_back(square(n));
    
    // C++98 version
    vector<int> squares;
    for (vector<int>::const_iterator i = numbers.begin(); i != numbers.end(); ++i)
        if (isEven(*i))
            squares.push_back(square(*i));

A view of a named container doesn't own the elements, so the container must exist for as long as the view is used:

- Never return a view of a local container. [CoreGuidelines](#CoreGuidelines) [F.43](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-dangle)
- A view of a temporary container is safe. It takes over the container, as in `return getNumbers() | views::filter(isEven);`. [P2415](https://wg21.link/p2415)

The same problem exists in a loop over something that belongs to a temporary object, such as `for (Item& item : getOrder().items())`, if `items()` returns a reference or a view:

- **Since C++23:** It's safe. The temporary object exists until the loop ends. [P2718](https://wg21.link/p2718)
- **Until C++23:** The temporary object is destroyed before the first iteration. Store it in a variable before the loop.

For a forward range, `views::filter` remembers the first matching position when `begin()` is called, which has some consequences:

- Create it just before you use it, and don't change the container in between.
- Take views as `auto&&` in generic code. Don't assume that they can be read through a `const auto&`. That usually doesn't work for `filter`, `drop_while`, `split` and `chunk_by`, and not always for `drop`.
- Don't change an element so that it no longer matches the filter. The behavior can be undefined. [range.filter.iterator](https://eel.is/c++draft/range.filter.iterator)

A `filter` after a `transform` computes every element that matches twice: once to check it and once to read it. Filter first if you can.

- **Since C++26:** If you can't, put `views::cache_latest` between them. [P3138](https://wg21.link/p3138)

These views replace common loops:

- **Since C++26:**
    - `concat`: Several ranges, one after the other. [P2542](https://wg21.link/p2542)
    - `indices`: The indices from 0 up to a size, `views::indices(v.size())`. [P3060](https://wg21.link/p3060)
    - `as_input`: Elements that are only read once, in order. A `filter` after it remembers nothing, and its elements can be changed freely. [range.filter.view](https://eel.is/c++draft/range.filter.view), [cppreference](#cppreference) [`views::as_input`](https://en.cppreference.com/cpp/ranges/as_input_view)
- **Since C++23:** [cppreference](#cppreference) [Range adaptors](https://en.cppreference.com/cpp/ranges)
    - `enumerate`: The elements together with their indices, `for (auto [i, x] : views::enumerate(v))`. Here `x` refers to the element, even without `&`.
    - `zip`: Several ranges in parallel, up to the end of the shortest.
    - `adjacent`, `slide`: Every element together with the ones after it. The number is a template argument for `adjacent<2>` and a function argument for `slide(2)`.
    - `chunk`, `chunk_by`: Groups of a given size, or groups that end where a predicate is false for two neighbors.
    - `stride`: Every nth element.
    - `cartesian_product`: All combinations of elements from several ranges, instead of nested loops.
- **Since C++20:**
    - `filter`, `transform`: The elements that match a predicate, or the results of a function.
    - `take`, `drop`: Only the first n elements, or all but those.
    - `reverse`: The elements in reverse order.
    - `iota`: Consecutive values, `views::iota(1, 10)` for 1 to 9.
    - `keys`, `values`: Only the keys or only the values of a `map`.
    - `split`, `join`: The parts between delimiters, or the elements of all the containers in a container.

To write a view of your own, inherit from `ranges::view_interface<MyView>`. It provides functions such as `empty()`, `front()`, `size()` and `operator[]`, if `begin()` and `end()` make them possible. Check your own ranges with, for example, `static_assert(ranges::forward_range<MyRange>)`. Otherwise a mistake isn't noticed until an algorithm rejects the type. [cppreference](#cppreference) [`ranges::view_interface`](https://en.cppreference.com/cpp/ranges/view_interface)


<a name="Span"></a>
### span

A `span` refers to contiguous elements that are stored somewhere else, and knows how many there are. It can be created from a `vector`, an `array` or a built-in array.

- **Since C++20:** Use it for function parameters instead of a pointer and a size. It's small, so pass it by value. [CoreGuidelines](#CoreGuidelines) [F.24](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-range) [I.13](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#ri-array) [R.14](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-ap), [cppreference](#cppreference) [`span`](https://en.cppreference.com/cpp/container/span)
- **Until C++20:** Use `gsl::span` from the [Guidelines Support Library](https://github.com/microsoft/GSL), or two iterators.

What to know about it:

- `span<const int>` only reads the elements. `const span<int>` can still change them, just like `int* const`.
- Like a `string_view`, it must not be used after the elements are gone. For a `vector`, that includes when it reallocates, for example in `push_back()`.
- Use `first(n)`, `last(n)` and `subspan(position, n)` to refer to some of the elements, instead of pointer arithmetic.
- If the size is known at compile time, make it part of the type: `span<int, 3>`. An `array` of another size then doesn't compile. A `vector` has to be converted explicitly, and must have the right size.
- It doesn't accept a `deque`, `list` or `vector<bool>`, because their elements aren't contiguous. Use `string_view` for text.
- It has no `operator==`. Compare the elements with `ranges::equal()`.

`s[i]` is undefined if there is no such element: [CoreGuidelines](#CoreGuidelines) [SL.con.3](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rsl-bounds)

- **Since C++26:** `s.at(i)` throws `out_of_range` instead, and a hardened standard library also checks `s[i]`. [P2821](https://wg21.link/p2821) [P3471](https://wg21.link/p3471)
- **Until C++26:** Use a range-based `for` loop or an algorithm when you can. Otherwise, compare `i` with `s.size()`.


<a name="Mdspan"></a>
### mdspan

An `mdspan` lets you use contiguous elements as a matrix, or as an array with more dimensions.

- **Since C++23:** For a matrix, prefer one `vector` and an `mdspan` to a `vector` of `vector`s, which allocates every row separately and allows rows of different sizes. [P0009](https://wg21.link/p0009), [cppreference](#cppreference) [`mdspan`](https://en.cppreference.com/cpp/container/mdspan)
- **Until C++23:** Write a class that contains one `vector` and has an `operator()` for the indices, since `operator[]` can only take one.

**Example:**

    // C++23 version
    vector<double> elements(rows * cols);
    mdspan m(elements.data(), rows, cols);
    m[1, 2] = 0.5;
    
    for (size_t i = 0; i != m.extent(0); ++i)
        for (size_t j = 0; j != m.extent(1); ++j)
            sum += m[i, j];
    
    // C++98 version
    class Matrix
    {
    public:
        Matrix(size_t rows, size_t cols) : cols_(cols), elements_(rows * cols) {}
    
        double& operator()(size_t i, size_t j) { return elements_[i * cols_ + j]; }
        double operator()(size_t i, size_t j) const { return elements_[i * cols_ + j]; }
    private:
        size_t cols_;
        vector<double> elements_;
    };
    
    Matrix m(rows, cols);
    m(1, 2) = 0.5;

What to know about `mdspan`:

- It doesn't own the elements, so the same lifetime rules apply as for [span](#Span).
- It isn't a range, so algorithms and range-based `for` loops don't accept it. Loop over the indices, as in the example.
- By default (`layout_right`), the elements of a row are next to each other, as in C. The loop over the last index should then be the innermost. With `layout_left`, the elements of a column are next to each other, as in Fortran.
- Sizes that are known at compile time can be part of the type: `mdspan<double, extents<size_t, 3, 3>>`. If both sizes are only known at run time, the type is `mdspan<double, dextents<size_t, 2>>`.
    - **Since C++26:** `mdspan<double, dims<2>>` is a shorter way to write the last one. [P2389](https://wg21.link/p2389)

To check indices and take out parts:

- **Since C++26:** `m.at(i, j)` throws `out_of_range` if there is no such element, and `submdspan(m, i, full_extent)` is row `i`. [P3383](https://wg21.link/p3383) [P2630](https://wg21.link/p2630)
- **Until C++26:** Compare the indices with `m.extent(n)`. A row is `span(&m[i, 0], m.extent(1))` in the default layout.


Smart pointers
--------------

Smart pointers simplify memory management. They are preferable to raw pointers in many contexts because they simplify client code.

- **Since C++11:** Use the standard smart pointers `unique_ptr`, `shared_ptr` and `weak_ptr`. [CoreGuidelines](#CoreGuidelines) [R.20](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-owner)
- **Until C++11:** The only standard smart pointer is `auto_ptr`, which is best avoided. Use smart pointers from a library such as Boost.


### unique_ptr

`unique_ptr` is a small, fast, move-only smart pointer for managing resources with exclusive ownership semantics. By default it uses `delete` for destruction, but custom deleters can be specified. Stateful deleters and function pointers increase the size of `unique_ptr` objects. [Stroustrup13](#Stroustrup13) §34.3.1, [Meyers14](#Meyers14) §18

`unique_ptr` should generally be the first choice of smart pointer type. Converting a `unique_ptr` to a `shared_ptr` is easy. [Stroustrup13](#Stroustrup13) §34.3, [Meyers14](#Meyers14) §18, [CoreGuidelines](#CoreGuidelines) [R.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-unique)

To create `unique_ptr` objects:

- **Since C++14:** Prefer `make_unique` to `new`, whenever possible. [Meyers14](#Meyers14) §21, [CoreGuidelines](#CoreGuidelines) [R.23](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-make_unique)
- **Since C++11, until C++14:** There is no standard `make_unique`, but a basic version is easy to write. [Meyers14](#Meyers14) §21


### shared_ptr

`shared_ptr` offers convenience approaching that of garbage collection for the shared lifetime management of arbitrary resources. `shared_ptr` objects are typically twice as big as `unique_ptr` objects, incur overhead for control blocks, and require atomic reference count manipulations. By default it uses `delete` for destruction, but custom deleters can be specified. The type of the deleter has no effect on the type of `shared_ptr` objects. [Stroustrup13](#Stroustrup13) §34.3.2, [Meyers14](#Meyers14) §19

Avoid creating `shared_ptr` objects directly from variables of raw pointer type (including `this` within classes), as having more than one `shared_ptr` from a single raw pointer leads to undefined behavior. Instead, use `make_shared` (if custom deleters are not needed). Alternatively, pass the result of `new` directly to the `shared_ptr` constructor. [Meyers14](#Meyers14) §19

Prefer `make_shared` or `allocate_shared` to `new` when creating `shared_ptr` objects, whenever possible. Exceptions include classes with custom memory management and systems with memory concerns, very large objects and `weak_ptr`s that outlive the corresponding `shared_ptr`s. [Meyers14](#Meyers14) §21, [CoreGuidelines](#CoreGuidelines) [R.22](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-make_shared)


### weak_ptr

`weak_ptr` acts like a `shared_ptr` but allows pointing to an object that no longer exists. It can be used to construct `shared_ptr` objects, and can be useful for the implementation of caches, observer lists, and the prevention of `shared_ptr` cycles. [Stroustrup13](#Stroustrup13) §34.3.3, [Meyers14](#Meyers14) §20, [CoreGuidelines](#CoreGuidelines) [R.24](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rr-weak_ptr)


### auto_ptr

- **Since C++17:** `auto_ptr` is gone. Use `unique_ptr`. [cppreference](#cppreference) [`auto_ptr`](https://en.cppreference.com/cpp/memory/auto_ptr)
- **Since C++11, until C++17:** `auto_ptr` is deprecated. Use `unique_ptr`. [cppreference](#cppreference) [`auto_ptr`](https://en.cppreference.com/cpp/memory/auto_ptr)
- **Until C++11:** `auto_ptr` is best avoided. Copying it moves the ownership and sets the original to null, so never store it in a container. [Meyers01](#Meyers01) §8


Error messages
--------------

STL error messages can be very hard to decipher. The following are some useful hints: [Meyers01](#Meyers01) §49

For `vector` and `string`, iterators are sometimes pointers, so compiler diagnostics may refer to pointer types if you've made a mistake with an iterator.
For example, if your source code refers to `vector<double>::iterator`s, compiler messages will sometimes mention `double*` pointers.

Messages mentioning `back_insert_iterator`, `front_insert_iterator`, or `insert_iterator` almost always mean you've made a mistake calling `back_inserter()`, `front_inserter()`, or `inserter()`, respectively. (`back_inserter()` returns an object of type `back_insert_iterator`, etc.)
If you didn't call these functions, some function you called (directly or indirectly) did.

Similarly, some messages come from `bind1st()` and `bind2nd()`:

- **Since C++17:** `bind1st()` and `bind2nd()` are gone. Use lambda expressions. [cppreference](#cppreference) [`bind1st`](https://en.cppreference.com/cpp/utility/functional/bind12)
- **Since C++11, until C++17:** `bind1st()` and `bind2nd()` are deprecated. Use lambda expressions. In code that still has them, the advice for older versions below applies. [cppreference](#cppreference) [`bind1st`](https://en.cppreference.com/cpp/utility/functional/bind12)
- **Until C++11:** If you get a message mentioning `binder1st` or `binder2nd`, you've probably made a mistake using `bind1st()` or `bind2nd()`. (`bind1st()` returns an object of type `binder1st` etc.)

Output iterators (e.g. `ostream_iterator`s, `ostreambuf_iterator`s, and the iterators returned from `back_inserter()`, `front_inserter()` and `inserter`) do their outputting or inserting work inside assignment operators, so if you've made a mistake with one of these iterator types, you're likely to get a message complaining about something inside an assignment operator you've never heard of.

If you get an error message originating from inside the implementation of an STL algorithm (i.e. the source code giving rise to the error is in `<algorithm>`), there's probably something wrong with the types you're trying to use with that algorithm. For example, you may be passing iterators of the wrong category.

If you're using a common STL component like `vector`, `string`, or the `for_each()` algorithm, and a compiler says it has no idea what you're talking about, you've probably failed to `#include` a required header file.


Nonstandard components
----------------------

Hashed associative containers: `hash_set`, `hash_multiset`, `hash_map`, and `hash_multimap`.

- **Since C++11:** Use the standard containers `unordered_set`, `unordered_multiset`, `unordered_map`, and `unordered_multimap` instead. [cppreference](#cppreference) [`unordered_set`](https://en.cppreference.com/cpp/container/unordered_set) [`unordered_map`](https://en.cppreference.com/cpp/container/unordered_map)

Singly linked lists: `slist`

- **Since C++11:** Use the standard container `forward_list` instead. [cppreference](#cppreference) [`forward_list`](https://en.cppreference.com/cpp/container/forward_list)

Container for very large strings: `rope`

Nonstandard functors and adapters: `select1st()`, `select2nd()` (very useful for `map`s and `multimap`s), `identity()`, `project1st()`, `project2nd()`, `compose1()`, `compose2()`, etc.

- **Since C++20:** `identity` is standard, and `views::keys` and `views::values` give the keys and values of a `map` or `multimap`.
- **Since C++11:** Use lambda expressions instead of the others.


References
----------

<a name="Stroustrup13"></a>
[Stroustrup13]
"The C++ Programming Language, 4th Edition", ISBN 978-0-321-56384-2

<a name="Meyers96"></a>
[Meyers96]
"More Effective C++", ISBN 0-201-63371-X

<a name="Meyers01"></a>
[Meyers01]
"Effective STL", ISBN 0-201-74962-9

<a name="Meyers14"></a>
[Meyers14]
"Effective Modern C++", ISBN 978-1-491-90399-5

<a name="Sutter99"></a>
[Sutter99]
"Exceptional C++", ISBN 0-201-61562-2

<a name="Sutter02"></a>
[Sutter02]
"More Exceptional C++", ISBN 0-201-70434-X

<a name="Sutter05"></a>
[Sutter05]
"C++ coding standards - 101 Rules, Guidelines, and Best Practices", ISBN 0-321-11358-6

<a name="CoreGuidelines"></a>
[CoreGuidelines]
"C++ Core Guidelines"
https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines

<a name="cppreference"></a>
[cppreference]
"C++ reference"
https://en.cppreference.com/

[The SGI STL documentation](https://stl.boost.org/) (copy hosted by Boost, the SGI site no longer exists)

[The STLport project](https://sourceforge.net/projects/stlport/)

[The Boost site](https://www.boost.org/)
