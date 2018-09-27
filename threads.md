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
* Besides **global memory**, threads also share a number of other attributes (_i.e., these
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
