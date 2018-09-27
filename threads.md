### The Linux Implementation of Threads
* Threads are a popular modern programming abstraction.
* Threads enable _concurrent programming_ and, on multiple
processor systems, true _parallelism_
* _Linux has a unique implementation of threads_. **To the Linux kernel, there is no concept
of a thread** :punch::rose:
* **Linux implements all threads as standard processes**:rose::cherry_blossom:. The Linux kernel does not provide any special scheduling semantics or data structures to represent threads.
* _**Instead, a thread is merely a process that shares certain resources with other processes.**_:revolving_hearts::sparkling_heart::heartpulse:
* _Each thread has a unique **`task_struct`** and appears to the kernel as a normal process_—
_threads just happen to share resources, such as an address space, with other processes._

> This approach to threads contrasts greatly with operating systems such as Microsoft
Windows or Sun Solaris, which have explicit kernel support for threads (and sometimes
call threads lightweight processes).

* To Linux, **threads are simply a manner of sharing resources between processes** (which are
already quite lightweight).
- [x] For example, assume you have a process that consists of four
threads. In Linux, there are simply four processes and thus four
normal `task_struct` structures. The four processes are set up to share certain resources.
* A single process can contain multiple threads, as illustrated
in Figure below. All of these threads are independently executing the same
program, and **they all share the same global memory, including the initialized data,
uninitialized data, and heap segments**
![pointer](images/threads.PNG)
* **Processes has the following limitations:**
  - It is difficult to share information between processes. Since the parent and
child don’t share memory (_other than the read-only text segment_), we must use
some form of **interprocess communication** (IPC) in order to exchange information
between processes.
  - **Process creation with `fork()` is relatively expensive.** Even with the **copy-on-write**
technique described in Section 24.2.2, the need to duplicate various process
attributes such as **page tables** and **file descriptor tables** means that a `fork()` call is
still **time-consuming.**
* **Threads address both of these problems**:
  - _Sharing information between threads is easy and fast_. It is just a matter of copying
data into **shared (global or heap) variables**. However, in order to avoid the
problems that can occur when multiple threads try to update the same information,
we must employ the **_synchronization_** techniques
  - **Thread creation is faster than process creation—typically**, ten times faster or
better. (On Linux, threads are implemented using the `clone()` system call)
Thread creation is faster because many of the attributes that must be duplicated
in a child created by `fork()` are instead shared between threads. In particular,
copy-on-write duplication of pages of memory is not required, nor is duplication
of page tables
* Besides **global memory**, **threads also share a number of other attributes**:rose: (_i.e., these
attributes are global to a process, rather than specific to a thread_). These attributes
include the following:
  - [x] process ID and parent process ID;
process group ID and session ID;
  - [x] controlling terminal;
  - [x] process credentials (user and group IDs);
  - [x] open file descriptors;
  - [x] record locks created using fcntl();
  - [x] signal dispositions;
  - [x] file system–related information: umask, current working directory, and root
directory;
  - [x] interval timers (setitimer()) and POSIX timers (timer_create());
  - [x] System V semaphore undo (semadj) values (Section 47.8);
  - [x] resource limits;
  - [x] CPU time consumed (as returned by times());
  - [x] resources consumed (as returned by getrusage()); and
  - [x] nice value (set by setpriority() and nice()).

* **Among the attributes that are distinct for each thread are the following:**
  - [x] thread ID (Section 29.5);
  - [ ] signal mask;
  - [ ] thread-specific data (Section 31.3);
  - [ ] alternate signal stack (sigaltstack());
  - [ ] the errno variable;
  - [ ] floating-point environment (see fenv(3));
  - [ ] realtime scheduling policy and priority (Sections 35.2 and 35.3);
  - [ ] CPU affinity (Linux-specific, described in Section 35.4);
  - [ ] capabilities (Linux-specific, described in Chapter 39); and
  - [ ] stack (local variables and function call linkage information).

* **Note for the above fig that  per-thread stacks reside within the
same virtual address space**. This means that, given a suitable pointer, **it is possible
for threads to share data on each other’s stacks**. _This is occasionally useful, but
it requires careful programming to handle the dependency that results from
the fact that a local variable remains valid only for the lifetime of the stack
frame in which it resides._

### Pthreads data types
* The Pthreads API defines a number of data types, some of which are listed below. We describe most of these data types in the following pages.
* ![pointer](images/pthread-data-types.PNG)
* _A program
should avoid any reliance on knowledge of the structure or contents of a variable of
one of these types._ **In particular, we can’t compare variables of these types using
the C `==` operator**:punch::punch:

### Threads and errno
* In the traditional UNIX API, `errno` is a **global integer variable**. However, _this
doesn’t suffice for threaded programs_
* **If a thread made a function call that
returned an error in a global `errno` variable, then this would confuse other threads
that might also be making function calls and checking `errno`**:thumbsup:. _In other words, race
conditions would result_
* **Therefore, in threaded programs, each thread has its own
`errno` value** :rose::revolving_hearts::two_hearts:
* _On Linux, a thread-specific `errno` is achieved in a similar manner to
most other UNIX implementations:_ _**errno is defined as a macro that expands into a
function call returning a modifiable lvalue that is distinct for each thread**_.
* _Since the lvalue is modifiable, it is still possible to write assignment statements of the
form `errno = value` in threaded programs_


### Return value from Pthreads functions
* The traditional method of returning status from system calls and some library functions
is to return 0 on success and –1 on error, with `errno` being set to indicate the
error.
* _The functions in the Pthreads API do things differently_. **All Pthreads functions
return 0 on success or a positive value on failure**:punch::punch:. The failure value is one of
the same values that can be placed in `errno` by traditional UNIX system calls
* Because each reference to `errno` in a threaded program carries the overhead of
a function call, our example programs don’t directly assign the return value of a
Pthreads function to `errno`. Instead, we use an intermediate variable and employ
our `errExitEN()` diagnostic function (Section 3.5.2), like so
```c
pthread_t *thread;
int s;

s = pthread_create(&thread, NULL, func, &arg);
if (s != 0)
  errExitEN(s, "pthread_create");
```
### Compiling Pthreads programs
* **On Linux, programs that use the Pthreads API must be compiled with the `cc –pthread`
option.**:punch::fire::punch: The effects of this option include the following:
  - The `_REENTRANT` preprocessor macro is defined. This causes the declarations of a
few reentrant functions to be exposed.
  - The program is linked with the `libpthread` library (the equivalent of `–lpthread`):four_leaf_clover::herb:

### Thread Creation
* When a program is started, the resulting process consists of a single thread, called
the **initial or main thread**.
* Now we look at how to create additional threads.
* **The `pthread_create()` function creates a new thread.**:punch::punch:
```c
#include <pthread.h>
int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*start)(void *), void *arg);

//Returns 0 on success, or a positive error number on error
```
* **The new thread commences execution by calling the function identified by `start`
with the argument `arg` (i.e., `start(arg)`).**
* The thread that calls `pthread_create()` **continues execution with the next statement that follows the call**.
* The `arg` argument is declared as `void *`, meaning that we can pass a pointer to
any type of object to the start function. Typically, `arg` points to a global or heap variable,
but it can also be specified as `NULL`
* _If we need to pass multiple arguments to start_, then `arg` can be specified as **a pointer to a structure  containing the arguments as separate fields**
* The return value of start is likewise of type `void *`, and it can be employed in the
same way as the `arg` argument.

* The `thread` argument points to a buffer of type `pthread_t` into which the unique
identifier for this thread is copied before `pthread_create()` returns. This identifier
can be used in later Pthreads calls to refer to the thread.:rose::cupid:
* The `attr` argument is a pointer to a `pthread_attr_t` object that specifies various
attributes for the new thread.
* **If `attr` is specified as `NULL`, then the thread is created with various default attributes**,
and this is what we’ll do in most of the example programs in this book.
* After a call to `pthread_create()`, a program has no guarantees about which thread
will next be scheduled to use the CPU( on a multiprocessor system, both threads
may simultaneously execute on different CPUs)
* Programs that implicitly rely on a particular order of scheduling **are open to the same sorts of race conditions** that we
described in Section 24.4. **If we need to enforce a particular order of execution, we
must use one of the synchronization techniques** described in Chapter 30.
