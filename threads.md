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

* To Linux, threads are simply a manner of sharing resources between processes (which are
already quite lightweight).
- [x] For example, assume you have a process that consists of four
threads. In Linux, there are simply four processes and thus four
normal `task_struct` structures. The four processes are set up to share certain resources.
