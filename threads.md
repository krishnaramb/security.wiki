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
![pointer](images/pthread-data-types.PNG)


* _A program should avoid any reliance on knowledge of the structure or contents of a variable of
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

### Thread Termination
* **The execution of a thread terminates in one of the following ways:**
  - The thread’s start function performs a return specifying a return value for the
thread.
  - The thread calls `pthread_exit()` (described below).
  - The thread is canceled using `pthread_cancel()` (described in Section 32.1).
  - Any of the threads calls `exit()`, or **the main thread performs a return** (in the
`main()` function), **which causes all threads in the process to terminate immediately**:punch::revolving_hearts::fire:

* The `pthread_exit()` function terminates the calling thread, and specifies a return
value that can be obtained in another thread by calling `pthread_join()`.:rose::sparkling_heart:
```c
#include <pthread.h>

void pthread_exit(void *retval);
```
* **Calling `pthread_exit()` is equivalent to performing a return in the thread’s start function**,
with the difference **that `pthread_exit()` can be called from any function that has
been called by the thread’s start function**:punch::punch::rose::fire:.

* The `retval` argument specifies the return value for the thread. **The value pointed
to by `retval` should not be located on the thread’s stack**:punch::punch:, _**since the contents of that
stack become undefined on thread termination**_:hibiscus:
* _**If the main thread calls `pthread_exit()` instead of calling `exit()` or performing a
return, then the other threads continue to execute**_:rose:


### Thread IDs
* **Each thread within a process is uniquely identified by a thread ID**. This ID is
returned to the caller of `pthread_create()`, and a thread can obtain its own ID using
`pthread_self()`.

```c
#include <pthread.h>

pthread_t pthread_self(void);
//Returns the thread ID of the calling thread
```

* **Thread IDs are useful within applications for the following reasons:**
  - Various Pthreads functions use thread IDs to identify the thread on which they
are to act. Examples of such functions include `pthread_join()`, `pthread_detach()`,
`pthread_cancel()`, and `pthread_kill()`, all of which we describe in this and the following
chapters.*
  - In some applications, it can be useful to tag dynamic data structures with the
ID of a particular thread. This can serve to identify the thread that created or
“owns” a data structure, or can be used by one thread to identify a specific
thread that should subsequently do something with that data structure.

* The `pthread_equal()` function allows us check whether two thread IDs are the same.
```c
#include <pthread.h>

int pthread_equal(pthread_t t1, pthread_t t2);
//Returns nonzero value if t1 and t2 are equal, otherwise 0
```
* For example, to check if the ID of the calling thread matches a thread ID saved in
the variable `tid`, we could write the following:
```c
if (pthread_equal(tid, pthread_self())
  printf("tid matches self\n");
```

* The `pthread_equal()` function is needed because the `pthread_t` data type must be
treated as opaque data so we can't use C's `==` for this purpose
* On Linux, `pthread_t` happens to be defined as an `unsigned
long`, but on other implementations, it could be a pointer or a structure.

* **We can’t portably use code such as the following to display a
thread ID** (though it does work on many implementations, including Linux, and is
sometimes useful for debugging purposes):
```c
pthread_t thr;

printf("Thread ID = %ld\n", (long) thr); /* WRONG! */
```
* **In the Linux threading implementations, thread IDs are unique across processes.**
_However, this is not necessarily the case on other implementations_, and SUSv3
explicitly notes that _an application can’t portably use a thread ID to identify a
thread in another process_.

- [x] POSIX thread IDs are not the same as the thread IDs returned by the Linuxspecific
`gettid()` system call. POSIX thread IDs are assigned and maintained by
the threading implementation. The thread ID returned by `gettid()` is a number
(similar to a process ID) that is assigned by the kernel. Although each POSIX
thread has a unique kernel thread ID in the Linux NPTL threading implementation,
an application generally doesn’t need to know about the kernel IDs
(and won’t be portable if it depends on knowing them).


### Joining with a Terminated Thread
* The `pthread_join()` function waits for the thread identified by `thread` to terminate. (If
that thread has already terminated, `pthread_join()` returns immediately.) This operation
is termed _joining_
```c
include <pthread.h>

int pthread_join(pthread_t thread, void **retval);
//Returns 0 on success, or a positive error number on error
```
* **If `retval` is a non-`NULL` pointer, then it receives a copy of the terminated thread’s
return value—that is, the value that was specified when the thread performed a
return or called `pthread_exit()`**

* Calling `pthread_join()` for a thread ID that has been previously joined can lead
to unpredictable behavior; for example, it might instead join with a thread created
later that happened to reuse the same thread ID.

* If a thread is **not detached** (see Section 29.7), then we must join with it using
`pthread_join()`. If we fail to do this, then, when the thread terminates, it produces
the thread equivalent of a **zombie process** (Section 26.2). _Aside from wasting system
resources, if enough thread zombies accumulate, we won’t be able to create additional
threads_.
* The task that `pthread_join()` performs for threads is similar to that performed
by `waitpid()` for processes. However, there are some notable differences:
  - **Threads are peers.** Any thread in **a process** can use `pthread_join()` to join with
any other thread in the process. For example, if thread A creates thread B,
which creates thread C, then it is possible for thread A to join with thread C, or
vice versa. **This differs from the hierarchical relationship between processes.**
When a parent process creates a child using `fork()`, it is the only process that
can `wait()` on that child. There is no such relationship between the thread that
calls `pthread_create()` and the resulting new thread.

* The program in Listing 29-1 creates another thread and then joins with it.
```c
#include <pthread.h>
#include "tlpi_hdr.h"

static void *
threadFunc(void *arg)
{
  char *s = (char *) arg;
  printf("%s", s);
  return (void *) strlen(s);
}

int
main(int argc, char *argv[])
{
  pthread_t t1;
  void *res;
  int s;
  s = pthread_create(&t1, NULL, threadFunc, "Hello world\n");
  if (s != 0)
    errExitEN(s, "pthread_create");

  printf("Message from main()\n");
  s = pthread_join(t1, &res);

  if (s != 0)
    errExitEN(s, "pthread_join");

  printf("Thread returned %ld\n", (long) res);
  exit(EXIT_SUCCESS);
}
```
* When we run the program the above program, we see the following:
```
$ ./simple_thread
Message from main()
Hello world
Thread returned 12
```
* Depending on how the two threads were scheduled, the order of the first two lines
of output might be reversed.

### Detaching a Thread
* **By default, a thread is _joinable_, meaning that when it terminates, another thread
can obtain its return status using `pthread_join()`**:rose:
* _Sometimes, we don’t care about
the thread’s return status;_ . In this case, we can mark the thread as _detached_,
by making a call to `pthread_detach()` specifying the thread’s identifier in `thread`
```c
#include <pthread.h>

int pthread_detach(pthread_t thread);
//Returns 0 on success, or a positive error number on error
```
  * As an example of the use of `pthread_detach()`, **a thread can detach itself using the following
call:**
```c
pthread_detach(pthread_self());
```
* Once a thread has been detached, it is no longer possible to use `pthread_join()` to
obtain its return status, and the thread can’t be made joinable again.
* **Detaching a thread doesn’t make it immune to a call to `exit()` in another thread
or a `return` in the main thread.**:revolving_hearts: _**In such an event, all threads in the process are immediately terminated, regardless of whether they are joinable or detached**_:punch::punch:. _To put
things another way, `pthread_detach()` simply controls what happens after a thread
terminates, not how or when it terminates_.
