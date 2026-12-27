C++ concurrency quick reference
===============================

This document is a collection of design guidelines for C++ concurrency, using the concurrency and multithreading facilities in the C++ standard.
For brevity and simplicity of use, it does not discuss at length the *whys* of the guidelines, but instead presents references to further reading about the subject.

The guidelines cover C++11 to C++23, with notes on what C++26 changes. C++26 isn't published yet, so those notes are provisional.

Where advice depends on the version of the standard, notes that start with "Since" or "Until" give it for each version, newest first. "Since C++20" includes C++20, and "until C++20" means any version before C++20.


Concurrency overview
--------------------

There are two main reasons to use concurrency: [Williams19](#Williams19) §1.2
- Separation of concerns
- Performance

There are two ways to use concurrency for performance:
- Dividing a single task into parts and running each in parallel (task parallelism, data parallelism).
- Using the available parallelism to solve multiple tasks at once.

The C++ concurrency features refer to an activity potentially executed concurrently with other activities as a *task*. The implementation of a task is a normal function or function object.
A *thread* is the system-level representation of the computer's facility for executing a task. Threads may share the same address space, and may therefore access the same memory locations.


Tasks
-----

The task-based model of concurrency in C++ provides a high-level view that focuses on producing results concurrently, without requiring code that directly shares data between threads. Think in terms of tasks that can be executed concurrently, rather than directly in terms of threads, and prefer task-based programming to thread-based. [Meyers14](#Meyers14) §35 [Stroustrup13](#Stroustrup13) §42.4, [CoreGuidelines](#CoreGuidelines) [CP.4](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-task)

Situations when a thread-based rather than task-based approach may be appropriate include: [Meyers14](#Meyers14) §35
- When there is a need to access to the API of the underlying threading implementation.
- When there is a need and possibility to optimize thread usage for the application.
- When there is a need to implement threading technology beyond the C++ concurrency API.

Futures, promises, and packaged tasks are described below. They are enough for simple cases in every version, but they can only be combined by blocking a thread:

- **Since C++26:** Consider `std::execution` for work that consists of several dependent steps. It describes the work as *senders*, which can be combined before they are started and run on a chosen scheduler. Coroutines can use `std::execution::task` as their return type. [P2300](https://wg21.link/p2300) [P3552](https://wg21.link/p3552)
- **Since C++20, until C++26:** Consider coroutines for tasks that spend most of their time waiting. They can be suspended without blocking a thread, but the standard library has no task type for them, so use a library that provides one.
- **Until C++20:** Use futures, promises, and packaged tasks, or a library.


### Futures

If a thread needs to wait for a specific one-off event, use a `std::future<>`, or a `std::shared_future<>` to represent this event. The template parameter is for the type of the associated data, with the `void` specialization representing situations when there is no associated data. [Williams19](#Williams19) §4.2

For simple asynchronous tasks, instead of launching a `std::thread` (which doesn't have a direct way of returning a calculated result), use `std::async()`. It immediately returns a `std::future<>` object, which will eventually hold the returned value of the called function. To get the value, call the `.get()` member function of the future, which will block until the result can be returned. [CoreGuidelines](#CoreGuidelines) [CP.60](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-future) [CP.61](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-async)

**Example:**

    int expensive_calculation_1(int argument);
    int expensive_calculation_2(int argument);
    
    int sum_of_expensive_calculations(int argument_1, int argument_2) {
        std::future<int> answer_1 = std::async(expensive_calculation_1, argument_1); // Immediately returns.
        int answer_2 = expensive_calculation_2(argument_2);
        return answer_1.get() + answer_2; // Blocks until the result is ready.
    }

By default, the implementation may decide not to actually invoke a task asynchronously. Use the optional `std::async()` launch policy parameter `std::launch::async` to force the task to run asynchronously on a different thread, or `std::launch::deferred` to run it synchronously when a call to `.get()` or `.wait()` on an associated `std::future<>` or `std::shared_future<>` is invoked. `std::launch::async | std::launch::deferred` is the default. Switching policies can be helpful in debugging concurrent code. [Meyers14](#Meyers14) §36 [Stroustrup13](#Stroustrup13) §42.4.6

If the following conditions are fulfilled, the default launch policy for a task is fine: [Meyers14](#Meyers14) §36
- The task need not run concurrently with the thread calling `.get()` or `.wait()`.
- It doesn't matter which thread's `thread_local` variables are read or written.
- Either there's a guarantee that `.get()` or `.wait()` will be called on the `std::future<>` returned by `std::async()` or it's acceptable that the task may never execute.
- Code using `.wait_for()` or `.wait_until()` takes the possibility of deferred status into account. 

A `std::future<>` object needs to be protected via a mutex or some other synchronization mechanism if multiple threads have access to it. The same is true for `std::shared_future<>`, but copies of a `std::shared_future<>` referring to the same result can be used without synchronization. This is by design; a `std::future<>` models unique ownership of the asynchronous result, where only one call to `.get()` should be made, but with a `std::shared_future<>` multiple threads can wait for the same result through their own local copy. Copies can be obtained from the `.share()` member function. [Williams19](#Williams19) §4.2.5

The final `std::future<>` or `std::shared_future<>` referring to a shared state for a non-deferred task launched via `std::async()` blocks until the task completes. [Meyers14](#Meyers14) §38


### Promises

A `std::promise<>` is a handle to a shared state. It is where a task can deposit its result to be retrieved through a `std::future<>`, acquired through its `.get_future()` member function. The member functions `.set_value()` and `.set_exception()` set the result (which can be an exception).

Don't `.set_value()` or `.set_exception()` to a `std::promise<>` twice, it will throw a `std::future_error` exception. [Stroustrup13](#Stroustrup13) §42.4.2

**Example:**

    void fulfill_promise(std::promise<int> prom) {
        prom.set_value(10); // Fulfill promise (synchronizes with getting the future).
    }
    
    int main() {
        std::promise<int> prom;
        auto fut = prom.get_future();
        std::thread thr(fulfill_promise, std::move(prom)); // Send promise to new thread.
        int x = fut.get(); // Retrieves 10 once the promise is fulfilled.
        thr.join();
        return 0;
    }


#### Packaged tasks

Instead of invoking `std::async()` directly, an asynchronous task can be prepared for later invocation by wrapping it in a `std::packaged_task<>` object. A `std::packaged_task<>` holds a task and a `std::future<>` / `std::promise<>` pair. The template parameter is a function signature for the asynchronous function to call (the function's parameters and return types can differ as long as they are convertible to the given types). 
`std::packaged_task<>` is a callable type. Invoking it runs the task on the calling thread and sets its internal `std::future<>`, which can be extracted with the `.get_future()` member function later to retrieve the result of the task. If the task returns a value, it causes a `.set_value()` on its internal `std::promise<>`. Similarly, if it throws an exception, it causes a `.set_exception()`. [Williams19](#Williams19) §4.2.2

**Example:**

    int task(int i) {
        if (i) {
            return i;
        }
        throw std::runtime_error("task(0)");
    }
    
    void run_tasks() {
        std::packaged_task<int(int)> pt1 {task};
        std::packaged_task<int(int)> pt2 {task};
    
        pt1(1); // Runs task(1) on this thread and stores the result in the future.
        pt2(0); // Runs task(0) on this thread and stores the exception in the future.
    
        auto future1 = pt1.get_future(); // Will contain 1.
        auto future2 = pt2.get_future(); // Will contain exception.
    
        try {
            std::cout << future1.get() << "\n"; // Will print.
            std::cout << future2.get() << "\n"; // Will throw.
        } catch (const std::exception& ex) {
            std::cout << "Exception: " << ex.what() << "\n";
        }
    }

`std::packaged_task<>`s can be used as a building block for thread pools or other task management schemes, such as running each task on its own thread, or running them all sequentially on a particular background thread. To run a task on another thread, get its future first and then move the `std::packaged_task<>` to that thread, for example `std::thread t(std::move(pt1), 1);`.


Threads
-------

A `std::thread` is an abstraction of the computer hardware's notion of a computation. All threads work in the same address space. For hardware protection against data races, use some notion of a process.
Stacks are not shared between threads, so local variables are not subject to data races, unless they are accessed through pointers. For this reason, watch out for by-reference context bindings of local variables or capturing members of an object through `[this]` in lambdas used as tasks. If in doubt, copy the values that the task needs by capturing them explicitly, for example `[count]`. [Stroustrup13](#Stroustrup13) §42.2 §42.4.6, [CoreGuidelines](#CoreGuidelines) [F.53](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-value-capture)

Don't use `[=]` in a lambda that uses members of an object. It looks as if it copies them, but it only captures the `this` pointer, so the lambda still accesses the members of the original object. [CoreGuidelines](#CoreGuidelines) [F.54](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-this-capture)

- **Since C++20:** The implicit capture of `this` through `[=]` is deprecated. [cppreference](#cppreference) [`lambda`](https://en.cppreference.com/cpp/language/lambda)
- **Since C++17:** To copy the whole object, capture `[*this]`. [CoreGuidelines](#CoreGuidelines) [F.54](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rf-this-capture)
- **Since C++14:** To copy one member, use an init-capture such as `[count = count_]`. To copy the whole object, use `[self = *this]` and access its members through `self`. [cppreference](#cppreference) [`lambda`](https://en.cppreference.com/cpp/language/lambda)
- **Until C++14:** To copy a member or the whole object, copy it to a local variable and capture that variable by value.

Thread-based programming calls for manual management of thread exhaustion, oversubscription, load balancing, and adaptation to a new platform. [Meyers14](#Meyers14) §35


### Launching threads

A new thread is started by constructing a `std::thread` object, passing a function or function object as the first argument. A `std::thread` is intended to map one-to-one with the operating system's software threads, and is movable but not copyable. If a new software thread cannot be created, a `std::system_error` exception is thrown. [Stroustrup13](#Stroustrup13) §42.2 [Williams19](#Williams19) §2.1.1

- **Since C++20:** Use `std::jthread` instead, which is started in the same way. See [Waiting for threads to complete](#WaitingForThreadsToComplete).

**Example:**

    void thread_function() {
        // In the first thread.
    }
    
    struct thread_function_object {
        void operator()() const {
            // In the second thread.
        }
    };
    
    struct thread_class {
        void thread_member_function() {
            // In the third thread.
        }
    };
    
    // C++20 version
    void start_four_threads() {
        thread_class obj; // Must outlive the third thread.
        std::jthread first_thread(thread_function);
        std::jthread second_thread {thread_function_object()};
        std::jthread third_thread(&thread_class::thread_member_function, &obj);
        std::jthread fourth_thread([]{
            /* In the fourth thread. */
        });
    } // Joins all threads that were started, even if an exception is thrown.
    
    // C++11 version
    void start_four_threads() {
        thread_class obj; // Must outlive the third thread.
        std::thread first_thread(thread_function);
        thread_guard first_guard(first_thread); // Joins the thread in its destructor, see the implementation below.
        std::thread second_thread {thread_function_object()};
        thread_guard second_guard(second_thread);
        std::thread third_thread(&thread_class::thread_member_function, &obj);
        thread_guard third_guard(third_thread);
        std::thread fourth_thread([]{
            /* In the fourth thread. */
        });
        thread_guard fourth_guard(fourth_thread);
    } // Joins all threads that were started, even if an exception is thrown.

Because `std::thread` objects may start running a function immediately after they are initialized, declare them last in a class. That guarantees that at the time they are constructed, all the data members that precede them have already been initialized and can therefore safely be accessed by the asynchronously running thread that corresponds to the `std::thread` data member. [Meyers14](#Meyers14) §37


<a name="WaitingForThreadsToComplete"></a>
### Waiting for threads to complete

Once a thread is started, explicitly decide to wait for it to finish by calling `.join()`, or leave it to run on its own by calling `.detach()`. If none of these options are chosen, the thread's destructor will terminate the program, to prevent a system thread from accidentally outliving its `std::thread` object. Avoid destroying a running thread like this by making `std::thread`s unjoinable on all paths. [Meyers14](#Meyers14) §37 [Stroustrup13](#Stroustrup13) §42.2.3

Calling `.join()` can only be done once for a given thread and once it's called, the `std::thread` object is no longer associated with the now finished thread. Its member function `.joinable()` will return false to indicate this. [Stroustrup13](#Stroustrup13) §42.2 [Williams19](#Williams19) §2.1.2

To avoid program termination if an exception occurs, make sure that the thread is joined in both the normal and the exceptional case. This can be ensured using the RAII idiom:

- **Since C++20:** Use `std::jthread`. Its destructor asks the thread to stop and then joins it. The request doesn't force the thread to stop. It only works if the thread reacts to it, usually by checking a `std::stop_token` that the thread function takes as its first parameter. [CoreGuidelines](#CoreGuidelines) [CP.25](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-joining_thread), [cppreference](#cppreference) [`std::jthread`](https://en.cppreference.com/cpp/thread/jthread)
- **Until C++20:** Write a guard class that joins the thread in its destructor. [Stroustrup13](#Stroustrup13) §42.2.4 [Williams19](#Williams19) §2.1.3

**Example implementation:**

    // C++20 version
    void thread_function(std::stop_token token) {
        while (!token.stop_requested()) {
            // Do some work.
        }
    }
    
    void func() {
        std::jthread thr(thread_function); // The stop token is passed automatically.
        do_something_that_might_throw();
    } // Asks the thread to stop and joins it.
    
    // C++11 version
    class thread_guard {
        std::thread& thr_;
    public:
        explicit thread_guard(std::thread& thr) : thr_(thr) {}
        thread_guard(const thread_guard&) = delete;
        thread_guard& operator=(const thread_guard&) = delete;
        ~thread_guard() {
            if (thr_.joinable()) {
                thr_.join();
            }
        }
    };
    
    void thread_function() {
        // Do some work.
    }
    
    void func() {
        std::thread thr(thread_function);
        thread_guard guard(thr);
        do_something_that_might_throw();
    }


### Detaching threads

Calling `.detach()` on a `std::thread` object leaves the thread to run in the background, with no means to wait for it to complete. Such threads are often called *daemon threads*. A thread for which `.joinable()` returns false cannot be detached. [Stroustrup13](#Stroustrup13) §42.2.5 [Williams19](#Williams19) §2.1.4

If a thread is detached, ensure that the data accessed by the thread outlives it. One common way to ensure this is to copy the data into the thread rather than sharing it. [CoreGuidelines](#CoreGuidelines) [CP.24](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-detach) [CP.31](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-data-by-value)

An often better alternative to detaching threads is to move them into a "main module" of a program, access them through `std::unique_ptr<>`s or `std::shared_ptr<>`s, or place them in a `std::vector<std::thread>` (since C++20 a `std::vector<std::jthread>`) to avoid losing track of them. [Stroustrup13](#Stroustrup13) §42.2.5, [CoreGuidelines](#CoreGuidelines) [CP.25](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-joining_thread) [CP.26](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-detached_thread)


### Passing arguments to threads

Arguments to the thread function can be passed as additional arguments to the `std::thread` constructor. By default the arguments are copied, even if the arguments to the thread function itself are expecting references. This may lead to problems if passing pointers to local variables or temporaries, or when you actually want to pass a reference. [Williams19](#Williams19) §2.2

**Example:**

    void dont_update_str(const std::string& str) {
        std::cout << str << std::endl;
    }
    
    void oops1() {
        char buffer[] = "Hello";
        std::thread t1(dont_update_str, buffer);              // Bad, references the local buffer!
        t1.detach();                                          // t1 may still use buffer after oops1() has returned!
        std::thread t2(dont_update_str, std::string(buffer)); // Good, copies buffer!
        t2.detach();
    }
    
    void update_str(std::string& str) {
        str += " World";
    }
    
    void oops2() {
        std::string str("Hello");
        // std::thread t1(update_str, str); // Bad, does not compile because the thread's copy of str can't be passed as a non-const reference!
        std::thread t2(update_str, std::ref(str)); // Good, updates the local string!
        t2.join(); // Wait before starting t3, otherwise both threads would update str at the same time.
        std::thread t3([&str]{ update_str(str); }); // Also good, the lambda captures a reference and updates the local string!
        t3.join();
    }

Objects supporting move semantics can also be moved into `std::thread`s to transfer ownership.

**Example:**

    void process_big_object(std::unique_ptr<big_object> obj) {
        // Do some work on obj.
    }
    
    void fire_and_forget() {
        std::unique_ptr<big_object> obj(new big_object);
        std::thread t(process_big_object, std::move(obj));
        t.detach();
    }


### Transferring ownership of threads

`std::thread` objects are not copyable but they are movable, so it is possible to write functions that create threads and return them, or to pass created threads to other functions that wait for them to complete. Note that moving into `std::thread` objects already associated with a (non-joined, non-detached) thread will terminate the program. [Williams19](#Williams19) §2.3

**Example:**

    void thread_function() {
        // Do some work.
    }
    
    std::thread make_thread() {
        return std::thread(thread_function);
    }
    
    void accept_thread(std::thread thr);
    
    void start_thread() {
        accept_thread(std::thread(thread_function)); // Moves rvalue thread.
        std::thread thr(thread_function);
        accept_thread(std::move(thr)); // Moves lvalue thread.
    }

To ensure that threads are joined before a scope is exited:

- **Since C++20:** Use `std::jthread`, which is movable like `std::thread` and joins in its destructor. [CoreGuidelines](#CoreGuidelines) [CP.25](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-joining_thread)
- **Until C++20:** Transfer ownership of the `std::thread` to a class that joins it in its destructor.

**Example:**

    void thread_function() {
        // Do some work
    }
    
    // C++20 version
    void func() {
        std::jthread thr(thread_function); // Joins in its destructor, no wrapper class needed.
        do_something_that_might_throw();
    }
    
    // C++11 version
    class scoped_thread {
        std::thread thr_;
    public:
        explicit scoped_thread(std::thread thr) : thr_(std::move(thr)) {
            if (!thr_.joinable()) {
                throw std::logic_error("No thread");
            }
        }
        scoped_thread(const scoped_thread&) = delete;
        scoped_thread& operator=(const scoped_thread&) = delete;
        ~scoped_thread() {
            thr_.join();
        }
    };
    
    void func() {
        scoped_thread st{std::thread(thread_function)}; // Use braces, parentheses would declare a function here!
        do_something_that_might_throw();
    }

`std::thread` objects can be stored in move-aware containers.

**Example:**

    // C++20 version
    void func() {
        std::vector<std::jthread> threads; // Can't be initialized with a list of threads, because that would copy them.
        threads.emplace_back(thread_function); // Spawn two threads.
        threads.emplace_back(thread_function);
    } // Waits for each thread to finish, in turn.
    
    // C++11 version
    class threads_guard {
        std::vector<std::thread>& threads_;
    public:
        explicit threads_guard(std::vector<std::thread>& threads) : threads_(threads) {}
        threads_guard(const threads_guard&) = delete;
        threads_guard& operator=(const threads_guard&) = delete;
        ~threads_guard() {
            for (auto& thr : threads_) {
                if (thr.joinable()) {
                    thr.join();
                }
            }
        }
    };
    
    void func() {
        std::vector<std::thread> threads; // Can't be initialized with a list of threads, because that would copy them.
        threads_guard guard(threads); // Declare it before spawning any threads.
        threads.emplace_back(thread_function); // Spawn two threads.
        threads.emplace_back(thread_function);
    } // Waits for each thread to finish, in turn.


### Choosing the number of threads at runtime

Use the `std::thread::hardware_concurrency()` function to get a hint of how many threads that can truly run concurrently for a given execution of a program. It may return 0 if this information is not available. [Williams19](#Williams19) §2.4


### Identifying threads

Thread identities are of the type `std::thread::id` and can be retrieved in two ways: [Williams19](#Williams19) §2.5
- By calling the `.get_id()` member function of a `std::thread` object (returns a default-constructed instance if this object has no associated thread).
- By calling the `std::this_thread::get_id()` function from within a thread.

`std::thread::id` objects are copyable, comparable, hashable and totally ordered, and can be written to an output stream, making them useful in many contexts.


### Sharing data between threads


#### Mutexes

Mutexes are the most general of the data-protection mechanisms available in C++. They are represented by the `std::mutex`, `std::recursive_mutex`, `std::timed_mutex` and `std::recursive_timed_mutex` classes. Only one thread can own such a mutex at once.
Mutexes are locked with the `.lock()` member function and unlocked with `.unlock()`. View mutexes as a resource; it is usually not recommended to use them directly, but indirectly through the RAII classes `std::lock_guard<>` or `std::unique_lock<>`. [Stroustrup13](#Stroustrup13) §42.3.1.4 [Williams19](#Williams19) §3.2.1, [CoreGuidelines](#CoreGuidelines) [CP.20](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-raii)

If data is read often but changed rarely, a *shared mutex* lets several threads read at once. Lock it with `std::shared_lock<>` to read and with `std::unique_lock<>` or `std::lock_guard<>` to write:

- **Since C++17:** Use `std::shared_mutex`, or `std::shared_timed_mutex` if locking must be able to time out.
- **Since C++14, until C++17:** Use `std::shared_timed_mutex`.
- **Until C++14:** The standard library has no shared mutex. Use `std::mutex` for reading too.

When possible, lock a mutex only while actually accessing the shared data. Try to do any processing of the data outside the lock. In particular, don't do any really time-consuming activities like file I/O while holding a lock. In general, a lock should be held for only the minimum possible time needed to perform the required operation. [Williams19](#Williams19) §3.2.8, [CoreGuidelines](#CoreGuidelines) [CP.43](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-time)

**Example:**

    class threadsafe_list {
        std::list<int> list_;    
        std::mutex mut_;
    public: 
        void push_back(int new_value) {
            std::lock_guard<std::mutex> guard(mut_);
            list_.push_back(new_value);
        }
        bool contains(int value) {
            std::lock_guard<std::mutex> guard(mut_);
            return std::find(list_.begin(), list_.end(), value) != list_.end();
        }
        ...
    };


#### Avoiding race conditions

The best way to avoid data races is not to share data: [Stroustrup13](#Stroustrup13) §42.3, [CoreGuidelines](#CoreGuidelines) [CP.3](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-data)
- Keep interesting data in local variables, in free store not shared with other threads, or in `thread_local` memory.
- Do not pass pointers to such data to other `std::thread`s.
- When such data needs to be processed by another `std::thread`, pass pointers to a specific section of the data and make sure not to touch that section of the data until after termination of the task.
- When none of these options are possible, protect the data with a `std::mutex`. Add a `std::condition_variable` if a thread needs to wait for the data to change.

A variable declared `thread_local` is owned by and lives as long as a `std::thread`, and is not accessible from other `std::thread`s. Unless accessed through a pointer, it is therefore not subject to data races between threads, as each `std::thread` has its own copy of all `thread_local` variables.
On some systems the amount of stack storage for a `std::thread` is very limited, so global `thread_local` variables can be used as a mechanism to store large amounts of non-shared data, but since they share the logical problems of normal global variables they are usually best avoided. [Stroustrup13](#Stroustrup13) §42.2.8

Beware of (non-const) `static` class members, as they are subject to data races and are often not easily spotted. Making them `thread_local` fixes the data races but changes the semantics of the class in a way that may not be desired. [Stroustrup13](#Stroustrup13) §42.2.8

It is possible to get race conditions even for objects protected by a mutex if the interface is not carefully designed. [Williams19](#Williams19) §3.2.3

**Example:**

    template <typename T>    
    class not_threadsafe_stack {
        std::stack<T> st_;
        std::mutex mut_;
        ... // Interface like std::stack
    };
    
    void thread_function(not_threadsafe_stack<int>& s) { // s is shared with other threads.
        if (!s.empty()) {
            int value = s.top(); // Bad, another thread may have emptied the stack by now!
            s.pop(); // Bad, another thread may have read the same value from the top of the stack as this thread, causing either this thread or the other thread to pop the next value without either thread having called do_something() with it!
            do_something(value);
        }
    }

Don't pass pointers or references to protected data outside the scope of the lock, whether by returning them from a function, storing them in externally visible memory, or passing them as arguments to user-supplied functions. [Williams19](#Williams19) §3.2.2

**Example:**

    class not_threadsafe_data {
        data data_;    
        std::mutex mut_;
    public: 
        data& get() {
            return data_; // Bad, caller may modify data_ through the returned reference without locking!
        }
        template <typename Function>
        void process(Function func) {
            std::lock_guard<std::mutex> guard(mut_);
            func(data_); // Bad, func may modify data_ through an internal pointer or reference later without locking!
        }
    };


#### Avoiding deadlocks

Never lock a `std::mutex` that the thread already owns, for example in a function that calls itself recursively. The behavior is undefined. Lock it once and call a helper function that doesn't lock it, or use a `std::recursive_mutex`, which can be locked repeatedly within the same thread. [Stroustrup13](#Stroustrup13) §42.3.1.1, [thread.mutex.requirements.mutex.general](https://eel.is/c++draft/thread.mutex.requirements.mutex.general)

When two threads need access to two or more mutexes at once, they must always be locked in the same order to avoid the possibility of a deadlock. Let the standard library ensure this instead of doing it manually:

- **Since C++17:** Use `std::scoped_lock`, an RAII class that locks all the mutexes passed to it without the possibility of deadlock. [CoreGuidelines](#CoreGuidelines) [CP.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-lock)
- **Until C++17:** Use the `std::lock()` function. It takes two or more `std::mutex` or `std::unique_lock<std::mutex>` objects and locks all mutexes at once without the possibility of deadlock. [Stroustrup13](#Stroustrup13) §42.3.2 [Williams19](#Williams19) §3.2.4 §3.2.6, [CoreGuidelines](#CoreGuidelines) [CP.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-lock)

To try to lock them without waiting, use `std::try_lock()` and check the result. It returns -1 if it locked all the mutexes. Otherwise it has locked none of them. [thread.lock.algorithm](https://eel.is/c++draft/thread.lock.algorithm)

A `std::unique_lock<>` object offers more flexibility by allowing deferred locking or early unlocking, which can be important for performance. It can also be used to allow a function to lock a mutex and then return it to transfer ownership to the caller so it can perform additional actions under the protection of the same lock. [Williams19](#Williams19) §3.2.6 §3.2.7

**Example:**

    class threadsafe_data {
        data data_;
        std::mutex mut_;
    public:
        ...
        // C++17 version
        friend void swap_1(threadsafe_data& lhs, threadsafe_data& rhs) { // Preferred approach when sufficient.
            if (&lhs != &rhs) {
                std::scoped_lock lock(lhs.mut_, rhs.mut_); // Locks both mutexes without the possibility of deadlock.
                using std::swap;
                swap(lhs.data_, rhs.data_);
            }
        }
    
        // C++11 version
        friend void swap_1(threadsafe_data& lhs, threadsafe_data& rhs) { // Preferred approach when sufficient.
            if (&lhs != &rhs) {
                std::lock(lhs.mut_, rhs.mut_); // Lock both mutexes (and release all if one fails).
                std::lock_guard<std::mutex> lock_a(lhs.mut_, std::adopt_lock); // std::adopt_lock indicates that the mutex is already locked.
                std::lock_guard<std::mutex> lock_b(rhs.mut_, std::adopt_lock);
                using std::swap;
                swap(lhs.data_, rhs.data_);
            }
        }
    
        friend void swap_2(threadsafe_data& lhs, threadsafe_data& rhs) { // Later locking, but slightly slower and takes more memory.
            if (&lhs != &rhs) {
                std::unique_lock<std::mutex> lock_a(lhs.mut_, std::defer_lock); // std::defer_lock indicates that the mutex is not yet locked and will be locked later.
                std::unique_lock<std::mutex> lock_b(rhs.mut_, std::defer_lock);
                std::lock(lock_a, lock_b); // Both mutexes are locked here.
                using std::swap;
                swap(lhs.data_, rhs.data_);
            }
        }
    };

Deadlock can also occur if two or more threads call `.join()` on each other's `std::thread` object, causing them to wait for each other to finish. To avoid this possibility, use the following guidelines: [Williams19](#Williams19) §3.2.5
- Avoid nested locks. If you already hold a lock, never acquire a second one as a separate action. Acquire all locks at once, as described above.
- Avoid calling user-supplied code when holding a lock. That code may acquire another lock as a separate action. [CoreGuidelines](#CoreGuidelines) [CP.22](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-unknown)
- If avoiding separate locking actions is unavoidable, define a fixed order of locking that's always consistent between threads.
- Consider establishing a lock hierarchy, preventing a thread from locking a mutex if it already holds a lock from a lower-level mutex.
- Avoid waiting for a thread while holding a lock. The other thread may need to acquire the lock in order to proceed.
- Prefer to join threads in the same function that started them.


#### Protecting shared data during initialization

Prefer a `static` local variable for lazy initialization of expensive resources. Only one thread initializes it, the first time its declaration is reached, even if several threads get there at the same time. If the initialization throws an exception, it is tried again the next time, so it must be safe to repeat. [CoreGuidelines](#CoreGuidelines) [CP.110](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-double)

**Example:**

    resource& get_resource() {
        static resource res; // Initialized the first time get_resource() is called.
        return res;
    }

If the resource can't be a `static` local variable, for example because it belongs to an object, use `std::call_once()` together with a `std::once_flag` object instead of a mutex. [Stroustrup13](#Stroustrup13) §42.3.3 [Williams19](#Williams19) §3.3.1, [CoreGuidelines](#CoreGuidelines) [CP.110](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-double)

**Example:**

    std::shared_ptr<resource> resource_ptr;
    std::once_flag resource_flag; // Keeps track of if the resource has been initialized.
    
    void init_resource() {
        resource_ptr.reset(new resource);
    }
    
    void use_resource() {
        std::call_once(resource_flag, init_resource); // Calls init_resource() unless an earlier call has succeeded.
        resource_ptr->do_something();
    }


### Waiting for threads

There are several ways to wait for something that another thread does:

- **Since C++20:** Use the simplest tool that fits, and a condition variable for everything else:
  - `std::latch` to wait once until a number of operations are done, and `std::barrier` to do so repeatedly.
  - `std::counting_semaphore<>` to limit how many threads use a resource at once, and `std::binary_semaphore` to signal another thread.
  - The `.wait()`, `.notify_one()`, and `.notify_all()` member functions of `std::atomic<>` to wait for a single value to change.
  - `std::condition_variable_any` with a `std::stop_token` if a `std::jthread` must be able to stop while it is waiting.
- **Until C++20:** Use a future for a one-off event and a condition variable for everything else.


#### Condition variables

Use a `std::condition_variable` to manage communication among threads. [Stroustrup13](#Stroustrup13) §42.3.4

A *condition variable* is associated with some event or other condition, and one or more threads can wait for that condition to be satisfied. When some thread has determined that the condition is satisfied, it can then notify one or more of the threads waiting on the condition variable, in order to wake them up and allow them to continue working.
When a condition variable is destroyed, no thread may be waiting for it or start to wait for it. Join those threads first. [thread.condition.condvar](https://eel.is/c++draft/thread.condition.condvar)

There are two types of condition variables: `std::condition_variable`, which only works together with a `std::mutex`, and `std::condition_variable_any`, which works together with anything that meets some minimal criteria for being mutex-like. Prefer `std::condition_variable` unless extra flexibility is required. [Williams19](#Williams19) §4.1.1

**Example:**

    std::mutex mut;
    std::queue<data_chunk> data_queue;
    bool closed = false; // Protected by mut, like data_queue.
    std::condition_variable data_cond;
    
    void data_preparation_thread() {
        while (more_data_to_prepare()) {
            const data_chunk data = prepare_data();
            std::lock_guard<std::mutex> lk(mut);
            data_queue.push(data);
            data_cond.notify_one(); // Notify any waiting thread that new data is in the queue.
        }
        std::lock_guard<std::mutex> lk(mut);
        closed = true;
        data_cond.notify_all(); // Notify all waiting threads that there is no more data to wait for.
    }
    
    void data_processing_thread() {
        while (true) {
            std::unique_lock<std::mutex> lk(mut);
            data_cond.wait(lk, []{ return closed || !data_queue.empty(); }); // Wait for the lambda to return true (i.e. when there is data in the queue or no more to wait for).
            if (data_queue.empty()) {
                break;
            }
            auto data = data_queue.front();
            data_queue.pop();
            lk.unlock();
            process(data);
        }
    }

The `.wait()` member function call above requires a `std::unique_lock` because it will unlock the associated mutex if the lambda returns false, put the current thread in a waiting state and re-lock it to check again once the `.notify_one()` or `.notify_all()` member function has been called by the other thread.

A "plain" `.wait()` is a `.wait()` without the predicate argument. This is a low-level operation that should always be used in a loop, as it allows the current thread to wake up "spuriously" without a notification from another thread. [Williams19](#Williams19) §4.1.1, [CoreGuidelines](#CoreGuidelines) [CP.42](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-wait)

With `notify_one()`, only one waiting thread will be notified to check its condition again. Use the `.notify_all()` member function if multiple threads should be notified to check their conditions again all at once.

Don't use a function with side-effects to check together with `.wait()`, as it may be called an indeterminate number of times. [Williams19](#Williams19) §4.1.1

Consider `void` futures instead of condition variables for one-shot event communication. [Meyers14](#Meyers14) §39


#### Waiting with a time limit

The `std::condition_variable` and `std::future<>` variants have `.wait_for()` and `.wait_until()` member functions. Those of the condition variables just wait until signaled or until the timeout has expired, or check a supplied predicate when woken and return only when the predicate is true or when the timeout has expired. Those of the futures don't take a predicate. They wait until the result is ready or until the timeout has expired, but return at once if the task is deferred. All of them work with the `std::chrono` `time_point` and `duration` types.


### Putting the current thread to sleep

The `this_thread::sleep_until()` and `this_thread::sleep_for()` functions can be used to put the current thread to sleep. The `this_thread::yield()` function is used to give another `std::thread` a chance to proceed, without explicitly blocking the current thread. Usually, it is better to use `this_thread::sleep_for()` as this provides the scheduler with a duration, which can be used to make better choices about which threads to run when. Consider `this_thread::yield()` a feature for optimization in very rare and specialized cases. [Stroustrup13](#Stroustrup13) §42.2.6 [Williams19](#Williams19) §4.3.4

If the system clock is reset, `this_thread::sleep_until()` is affected if the time point comes from `std::chrono::system_clock`, but not if it comes from `std::chrono::steady_clock`. `this_thread::sleep_for()` is normally not affected, since the standard recommends that it uses a steady clock. [cppreference](#cppreference) [`sleep_until`](https://en.cppreference.com/cpp/thread/sleep_until) [`sleep_for`](https://en.cppreference.com/cpp/thread/sleep_for)


### Avoiding thread starvation

The C++ standard does not guarantee a fair scheduling of threads, but in reality schedulers are "reasonably fair", making it extremely unlikely that a thread starves forever. [Stroustrup13](#Stroustrup13) §42.3.1


Lock-free programming
---------------------

Primitive operations that do not suffer data races, often called *atomic operations*, can be used in the implementation of higher-level concurrency mechanisms, such as locks, threads, and lock-free data structures. With the notable exception of simple atomic counters, lock-free programming is for specialists. [Stroustrup13](#Stroustrup13) §41.3, [CoreGuidelines](#CoreGuidelines) [CP.100](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-lockfree)

`volatile` is *not* a synchronization mechanism, it is for special memory where reads and writes should not be optimized away because it may be accessed by something external to the thread of control. [Meyers14](#Meyers14) §40 [Stroustrup13](#Stroustrup13) §41.4, [CoreGuidelines](#CoreGuidelines) [CP.8](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-volatile) [CP.200](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-volatile2)


### Atomics

A synchronization operation on one or more memory locations is an *acquire operation*, a *release operation*, or both.
- A *release operation* makes the effects of all preceding operations in its thread visible to a thread that acquires the value it wrote.
- An *acquire operation* sees those effects if it reads from a release operation on the same atomic object, or from its *release sequence*. Reading an older value gives no such guarantee. [atomics.order](https://eel.is/c++draft/atomics.order)

Use acquire operations instead of consume operations:

- **Since C++26:** `std::memory_order_consume` is deprecated and has the same meaning as `std::memory_order_acquire`. [P3475](https://wg21.link/p3475) [depr.atomics.order](https://eel.is/c++draft/depr.atomics.order)
- **Until C++26:** A *consume operation* is a weaker form of an acquire operation. Only subsequent operations that depend on the value it reads are guaranteed to see those effects. Compilers generally treat them the same, so there is nothing to gain from the weaker form.


#### `std::atomic_flag`

`std::atomic_flag` is the simplest atomic type, which represents a Boolean flag (one bit). It is guaranteed to be statically initialized and lock-free for every implementation. It is intended as a basic building block that can be used to implement other atomic types. [Stroustrup13](#Stroustrup13) §41.3.2.1 [Williams19](#Williams19) §5.2.2

- **Since C++20:** The default constructor clears the flag, so `ATOMIC_FLAG_INIT` isn't needed. The flag can be used as a general Boolean flag, because `.test()` reads it without changing it. It can also be waited for with `.wait()`, `.notify_one()`, and `.notify_all()`. [cppreference](#cppreference) [`std::atomic_flag`](https://en.cppreference.com/cpp/atomic/atomic_flag) [`std::atomic_flag::atomic_flag`](https://en.cppreference.com/cpp/atomic/atomic_flag/atomic_flag)
- **Until C++20:** The default constructor leaves the flag in an unspecified state. Initialize it with the macro `ATOMIC_FLAG_INIT`, using `=` as in the example below. Other forms, such as `flag(ATOMIC_FLAG_INIT)`, aren't guaranteed to work. The flag cannot be used as a general Boolean flag, because it can only be read by setting it. [Stroustrup13](#Stroustrup13) §41.3.2.1 [Williams19](#Williams19) §5.2.2

**Example:**

    class spinlock_mutex {
        std::atomic_flag flag = ATOMIC_FLAG_INIT;
    public:
        void lock() {
            while (flag.test_and_set(std::memory_order_acquire));
        }
        void unlock() {
            flag.clear(std::memory_order_release);
        }
    };


#### `std::atomic<bool>`

`std::atomic<bool>` is the simplest of the atomic integral types.


#### `std::atomic<T*>`

`std::atomic<T*>` is the atomic form of a pointer to some type `T`.

The C++ standard library also provides ways of accessing instances of `std::shared_ptr<>` in an atomic fashion. The atomic operations available are *load*, *store*, *exchange*, and *compare/exchange*:

- **Since C++20:** Use `std::atomic<std::shared_ptr<T>>`, which makes every access atomic. The free functions below are deprecated, and C++26 removes them. [cppreference](#cppreference) [`std::atomic<std::shared_ptr>`](https://en.cppreference.com/cpp/memory/shared_ptr/atomic2) [`std::atomic_load`](https://en.cppreference.com/cpp/memory/shared_ptr/atomic)
- **Until C++20:** Use free functions such as `std::atomic_load()` and `std::atomic_store()`, taking a `std::shared_ptr<>*` as the first argument. Use them for every access if any thread can change the pointer.


#### `std::atomic<int>`

A simple `std::atomic<int>` variable is close to ideal for a shared counter, such as a use count for a shared data structure. [Stroustrup13](#Stroustrup13) §41.3.1

**Example:**

    template <typename T>
    class shared_ptr {
        T* ptr_;
        std::atomic<int>* use_count_; // Null if there is no object to own.
    public:
        ... // Constructors and assignment operators, where copying increments the use count.
        ~shared_ptr() {
            if (use_count_ && --*use_count_ == 0) { // This was the last owner.
                delete ptr_;
                delete use_count_;
            }
        }
    };


#### `std::atomic<T>`

To use a user-defined type with the `std::atomic<T>` primary class template it must be trivially copyable (copying could be done using `memcpy()`, and no virtual functions or virtual base classes are allowed). [Williams19](#Williams19) §5.2.6

The *compare/exchange* operations compare the bits of two objects and never call their `operator==`:

- **Since C++20:** Padding bits are ignored. Values that are equal but have different bits, such as `0.0` and `-0.0`, still compare as different. [cppreference](#cppreference) [`std::atomic::compare_exchange_strong`](https://en.cppreference.com/cpp/atomic/atomic/compare_exchange)
- **Until C++20:** Padding bits are included. `T` must be bitwise equality comparable (instances are comparable with `memcmp()`), otherwise equal values can compare as different. [Williams19](#Williams19) §5.2.6


### Fences

The standard fences `std::atomic_thread_fence` and `std::atomic_signal_fence` act as memory barriers, restricting operation reordering across the fence according to some specified memory ordering. Fences are used in combination with atomics to enforce memory-order constraints between operations. Use `std::atomic_thread_fence` between threads. `std::atomic_signal_fence` only works between a thread and a signal handler executed in the same thread. [Stroustrup13](#Stroustrup13) §41.3.2.2 [Williams19](#Williams19) §5.3.5, [atomics.fences](https://eel.is/c++draft/atomics.fences)

**Example:**

    std::atomic_bool x, y;
    
    void write_x_then_y() {
        x.store(true, std::memory_order_relaxed); // Must happen before the load from x.
        std::atomic_thread_fence(std::memory_order_release); // Synchronizes with acquire fence.
        y.store(true, std::memory_order_relaxed);
    }
    
    void read_y_then_x() {
        while (!y.load(std::memory_order_relaxed)); // The fences only synchronize once this has read true.
        std::atomic_thread_fence(std::memory_order_acquire); // Synchronizes with release fence.
        if (x.load(std::memory_order_relaxed)) { // Must happen after the store to x.
            ...
        }
    }


Designing concurrent data structures
------------------------------------

Data structures that use mutexes, condition variables, and futures to synchronize data are called *blocking*. The application calls library functions that will suspend the execution of a thread until another thread performs an action.

Data structures that don't use blocking library functions are said to be *non-blocking*. Not all such data structures are *lock-free*.

For a data structure to qualify as *lock-free*, more than one thread must be able to access the data concurrently, but they don't have to be able to do the same operations concurrently. Some thread must always be able to make progress, even if others are suspended in the middle of an operation.

A *wait-free* data structure is a *lock-free* data structure with the additional property that every thread accessing the data structure can complete its operation within a bounded number of steps, regardless of the behavior of other threads. Writing *wait-free* data structures correctly is extremely hard.

Guidelines for designing concurrent data structures: [Williams19](#Williams19) §6.1
- Ensure that no thread can see a state where the invariants of the data structure have been broken by the actions of another thread.
- Take care to avoid race conditions inherent in the interface to the data structure by providing functions for complete operations rather than for operation steps.
- Pay attention to how the data structure behaves in the presence of exceptions to ensure that the invariants are not broken.
- Minimize the opportunities for deadlock when using the data structure by restricting the scope of locks and avoiding nested locks where possible.

Questions to ask yourself as the data structure designer: [Williams19](#Williams19) §6.1
- Can the scope of locks be restricted to allow some parts of an operation to be performed outside the lock?
- Can different parts of the data structure be protected with different mutexes?
- Do all operations require the same level of protection?
- Can a simple change to the data structure improve the opportunities for concurrency without affecting the operational semantics?


### Lock-free concurrent data structures

Advantages of *lock-free* data structures: [Williams19](#Williams19) §7.1
- Enables maximum concurrency.
- Robustness. If a thread dies while holding a lock, that data structure is broken forever.
- Deadlocks are impossible (but there is still a possibility for live locks).

Disadvantages of *lock-free* data structures: [Williams19](#Williams19) §7.1
- Complexity. Considerably harder to achieve correctness.
- Overall performance may decrease, because atomic operations can be much slower than their corresponding non-atomic operations, and there is likely to be more of them in a lock-free data structure.
- Hardware has to synchronize data between threads, which can be a significant performance drain.

Guidelines for designing lock-free data structures: [Williams19](#Williams19) §7.3
- Use `std::memory_order_seq_cst` for prototyping, and relax the memory ordering constraints to optimize only once the basic operations are working.
- Use a lock-free memory reclamation scheme, e.g. waiting until no threads are accessing the data structure and deleting all objects that are pending deletion, using *hazard pointers* to identify that a thread is accessing a particular object, or reference counting the objects so that they aren't deleted until there are no outstanding references.
  - **Since C++26:** Use the hazard pointers in `<hazard_pointer>` or the read-copy-update (RCU) facilities in `<rcu>`. [cppreference](#cppreference) [`<hazard_pointer>`](https://en.cppreference.com/cpp/header/hazard_pointer) [`<rcu>`](https://en.cppreference.com/cpp/header/rcu)
  - **Until C++26:** Use a library, or implement one of these schemes yourself.
- Watch out for the *ABA problem*. It is particularly prevalent in algorithms that use free lists or otherwise recycle nodes rather than returning them to the allocator.
- Identify busy-wait loops and help the other thread.


Designing parallel algorithms
-----------------------------

Check first if a standard algorithm already does the work:

- **Since C++17:** Most standard algorithms can run in parallel if the first argument is an execution policy, such as `std::execution::par`. The caller must still make sure that the function objects passed to them don't cause data races. If one of them throws an exception under a standard policy, the program is terminated. Use `std::reduce()` instead of `std::accumulate()`, which has no parallel version, but only if the elements can be combined in any order.
- **Until C++17:** The standard library has no parallel algorithms. Use a library, or follow the guidelines below to write one.

Data access pattern guidelines for concurrency: [Williams19](#Williams19) §8.3.2
- Try to adjust the data distribution between threads so that data that's close together is worked on by the same thread.
- Try to minimize the data required by any given thread.
- Try to ensure that data accessed by separate threads is sufficiently far apart to avoid false sharing.
  - **Since C++17:** Align the data to `std::hardware_destructive_interference_size`, from the `<new>` header.
  - **Until C++17:** Align the data to the size of a cache line on the target hardware, which is often 64 bytes.

Parallel algorithms often require more care with regards to exceptions than normal sequential algorithms. [Williams19](#Williams19) §8.4.1

Before choosing the technique for dividing work between threads, it's important to identify which aspects of scalability are important; reducing the time it takes to perform an action, and/or increasing the amount of data that can be processed. [Williams19](#Williams19) §8.4.2


References
----------

<a name="Stroustrup13"></a>
[Stroustrup13]
"The C++ Programming Language, 4th Edition", ISBN 978-0-321-56384-2

<a name="Williams19"></a>
[Williams19]
"C++ Concurrency in Action, Second Edition", ISBN 978-1-61729-469-3

<a name="Meyers14"></a>
[Meyers14]
"Effective Modern C++", ISBN 978-1-491-90399-5

<a name="CoreGuidelines"></a>
[CoreGuidelines]
"C++ Core Guidelines"
https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines

<a name="cppreference"></a>
[cppreference]
"C++ reference"
https://en.cppreference.com/
