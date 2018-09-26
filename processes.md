### Processes and Programs
* A process is an **instance of an executing program**
* A program is a file containing a range of information that describes **how to construct
a process at run time**. This information includes the following:
  - _Binary format identification:_ Each program file includes metainformation describing
the **format of the executable file**. This enables the kernel to interpret the
remaining information in the file. Historically a.out format was famous but nowadays ELF(Executable
and Linking Format) is famous.

  - _Machine-language instructions_: These encode the algorithm of the program
  - Program entry-point address:
  - Data:
  - _Symbol and relocation tables:_ These describe the locations and names of functions
and variables within the program. These tables are used for a variety of purposes,
including debugging and run-time symbol resolution (dynamic linking).
  - _Shared-library and dynamic-linking information:_ The program file includes fields
listing the shared libraries that the program needs to use at run time and the
pathname of the dynamic linker that should be used to load these libraries

* One program may be used to construct many processes, or, put conversely, many
processes may be running the same program
* now recasting the definition of a process: **a process is an abstract entity, defined by the kernel, to which system
resources are allocated in order to execute a program**
* From the kernel’s point of view, a process consists of **user-space memory** containing
program code and variables used by that code, and a range of **kernel data
structures** that maintain information about the **state of the process**
* The information
recorded in the **kernel data structures** includes various identifier numbers
(**IDs**) associated with the process, **virtual memory tables**, **the table of open file
descriptors**, information relating to **signal delivery and handling**, process **resource
usages and limits**, the **current working directory**, and a host of other information


### Process ID and Parent Process ID
* Each process has a process ID (**PID**), **a positive integer that uniquely identifies the
process on the system**
* The `getpid()` system call returns the process ID of the calling process
```c
#include <unistd.h>
pid_t getpid(void);
//Always successfully returns process ID of caller
```
* The `pid_t` data type used for the return value of `getpid()` :fire:is an **integer type** for the purpose of storing process IDs
* `init` has the pid of `1`:rose:
* Each process has a **parent**—the process that created it.
*  A process can find out the process ID of its parent using the `getppid()` :fire: system call
```c
#include <unistd.h>
pid_t getppid(void);
//Always successfully returns process ID of parent of caller
```
* The parent of each process has its own
parent, and so on, going all the way back to process `1`, `init`, **the ancestor of all processes**
* This **“family tree”** can be viewed using the **`pstree(1)` command**
* If a child process becomes orphaned because its “birth” parent terminates,
then the child is adopted by the `init` process, and subsequent calls to `getppid()` in the
child return `1`


* The **`exit(status)`** library function **terminates a process**:rose:, making all resources
_(memory, open file descriptors, and so on_) used by the process available for
subsequent reallocation by the kernel. _The status argument is an integer that
determines the termination status for the process_:revolving_hearts: **Using the `wait()` system call,
the parent can retrieve this status** :punch::punch:

* The **`wait(&status)`** system call _has two purposes_. First, _if a child of this process
has not yet terminated by calling `exit()`_, _then `wait()` suspends execution of the
process until one of its children has terminated_. Second, the _termination status
of the child is returned in the status argument of `wait()`_.

### Creating a New Process: fork()
* The `fork()` system call allows one process, the parent, to create a new process,
the child.
* This is done by making the new child process an (almost) exact duplicate
of the parent: the child obtains copies of the parent’s stack, data, heap,
and text segments

```c
#include <unistd.h>
pid_t fork(void);
/*In parent: returns process ID of child on success, or –1 on error;
in successfully created child: always returns 0*/
```
* **The key point to understanding `fork()` is to realize that after it has completed its
work, two processes exist, and, in each process, execution continues from the point
where `fork()` returns** :revolving_hearts:
* The child’s :rose: **stack, data, and heap segments
are initially exact duplicates**:revolving_hearts: of the corresponding parts the parent’s memory
* After the `fork()`, :rose:**each process can modify the variables in its stack, data, and heap
segments without affecting the other process**.:rose:
* Within the code of a program, :punch:**we can distinguish the two processes via the
value returned from `fork()`** :punch:
* **For the parent, `fork()` returns the process ID of the
newly created child.** :rose::rose: This is useful because the parent may create, and thus need to
track, several children (via `wait()` or one of its relatives)
* **For the child, `fork()` returns `0`** :cherry_blossom::four_leaf_clover::hibiscus:
* _If necessary, the child can obtain its own process ID using `getpid()`, and the process
ID of its parent using `getppid()`_
* **If a new process can’t be created, `fork()` returns `–1`**

* The following **idiom** :rose: is sometimes employed **when calling `fork()`**: :thumbsup::thumbsup:
```c
pid_t childPid;     /* Used in parent after successful fork()
                       to record PID of child */

switch (childPid = fork()) {
  case -1:                 /* fork() failed */
    /* Handle error */

  case 0:                  /* Child of successful fork() comes here */
    /* Perform actions specific to child */

  default:                 /* Parent comes here after successful fork() */
    /* Perform actions specific to parent */
}
```
* **It is important to realize that after a `fork()`, it is indeterminate which of the two
processes is next scheduled to use the CPU** :boom:


```c
//procexec/t_fork.c

#include "tlpi_hdr.h"

static int idata = 111; /* Allocated in data segment */

int
main(int argc, char *argv[])
{
  int istack = 222;     /* Allocated in stack segment */
  pid_t childPid;

  switch (childPid = fork()) {
    case -1:
      errExit("fork");

    case 0:
      idata *= 3;
      istack *= 3;
      break;

    default:
      sleep(3);         /* Give child a chance to execute */
      break;
  }

  /* Both parent and child come here */

  printf("PID=%ld %s idata=%d istack=%d\n", (long) getpid(),
        (childPid == 0) ? "(child) " : "(parent)", idata, istack);

  exit(EXIT_SUCCESS);
}

```
* The above program creates a child that
modifies the copies of global and automatic variables that it inherits during the
during the `fork()`.
* The use of `sleep()` (_in the code executed by the parent_) in this program permits
the child to be scheduled for the CPU before the parent, so that the child can complete
its work and terminate before the parent continues execution.

* When we run the program in Listing 24-1, we see the following output:
```
$ ./t_fork
PID=28557 (child) idata=333 istack=666
PID=28556 (parent) idata=111 istack=222
```

### File Sharing Between Parent and Child
* When a `fork()` is performed, _the child receives duplicates of all of the **parent’s file
descriptors**_ :rose:
* These duplicates are made in the manner of `dup()`, which means that
**corresponding descriptors in the parent and the child refer to the same open file
description**:thumbsup:
* _Open file description contains the current file offset (as modified by `read()`, `write()`, and `lseek()`) and the open file status flags (set by `open()` and changed by the `fcntl()` `F_SETFL` operation)_
* **If the child updates the file offset, this change is visible through the corresponding
descriptor in the parent** :rose::revolving_hearts:

* Sharing of open file attributes between the parent and child processes is frequently
useful.
* For example, if the parent and child are both writing to a file, **sharing the
file offset ensures that the two processes don’t overwrite each other’s output** :rose:
* **It does not, however, prevent the output of the two processes from being randomly
intermingled** :fire::rose::fire:
* If this is not desired, then some form of **process synchronization is
required**:heartpulse::heartpulse::sparkling_heart:
* For example, **the parent can use the `wait()` system call to pause until the
child has exited** :rose::rose:
* _This is what the shell does, so that it prints its prompt only after
the child process executing a command has terminated (unless the user explicitly
runs the command in the background by placing an ampersand character at the
end of the command)_

### Avoiding Race Conditions by Synchronizing with Signals
* After a `fork()`, _if either process needs to wait for the other to complete an action_,:rose:
**then the active process can send a signal after completing the action**:cherry_blossom:; **the other process
waits for the signal**:hibiscus:
* The signal-related calls in the parent and child can be swapped if the child must wait on the parent
* It is even possible for both parent and child to signal each other multiple times in
order to coordinate their actions, although, _in practice, such coordination is more
likely to be done using **semaphores**, **file locks**, or **message passing**_.

### Signals
* _Signals_ are a mechanism for **one-way asynchronous notifications** :rose:
* signal may be sent from the **kernel to a process**, from a **process to another process**, or from a **process to
itself** :revolving_hearts:
* Signals typically **alert a process to some event**, such as a segmentation fault or the
user pressing `Ctrl-C`.
* A signal is **a notification to a process that an event has occurred**
* Signals are sometimes described as **software interrupts**
* Signals are analogous to hardware interrupts in that they interrupt the normal flow of execution of a program; in most cases, it is not possible to predict exactly when a signal will arrive
* One process can (_if it has suitable permissions_) send a signal to another process.
In this use, signals can be employed as a **synchronization technique**, or even as a
**primitive form of interprocess communication (_IPC_)**.
* **Signals interrupt an executing process**, causing it to **stop whatever it is doing** and immediately
**perform a predetermined action** :rose::cherry_blossom::hibiscus:
* With the exception of **`SIGKILL`** (_which always
terminates the process_), and **`SIGSTOP`** (_which always stops the process_), **processes
may control what happens when they receive a signal** :rose::four_leaf_clover::herb:
* _They can accept the_ **default action**, which may be to _**terminate the process**_, _**terminate and coredump the process**_, _**stop the process**_, or _**do nothing**_, depending on the signal.
* Alternatively, _**processes can elect to explicitly ignore or handle signals**_
* _**Ignored signals** are silently dropped_. _Handled signals cause the **execution of a user-supplied signal handler function**_. The program jumps to
this function as soon as the signal is received. When the signal handler returns, the
control of the program resumes at the previously interrupted instruction

* Each signal is defined as a unique (small) integer, starting sequentially from `1`. These integers are defined in `<signal.h>` with symbolic names of the form `SIGxxxx`. Since the actual numbers used for each signal vary across implementations, it is these symbolic names that are always used in programs.
* Eg, when the user types the interrupt character (usually Control-C), **`SIGINT`** (signal number 2) is delivered to a process.
* There are two types of signals- _**traditional or standard**_ and the other one is _**realtime signals**_
* standard signals are the one which are used by the kernel to notify processes of events
* **A signal is said to be generated by some event**:rose::cherry_blossom:. Once generated, a signal is later
**delivered to a process**, which then takes some _action in response to the signal_.
* Between the time it is generated and the time it is delivered, _**a signal is said to be
pending**_.
* Normally, a pending signal is delivered to a process as soon as it is next scheduled
to run, or immediately if the process is already running (e.g., if the process
sent a signal to itself).
* Sometimes, however, we need to ensure that **a segment of
code is not interrupted by the delivery of a signal**. To do this, we can add a signal to
the process’s _**signal mask**_ —_a set of signals whose delivery is currently blocked_. If a signal
is generated while it is blocked, it remains pending until it is later unblocked
(removed from the signal mask).
* Various system calls allow a process to add and
remove signals from its signal mask.
* **Upon delivery of a signal, a process carries out one of the following default
actions, depending on the signal**:
  - The signal is _**ignored**_; that is, it is discarded by the kernel and has no effect on
the process. (The process never even knows that it occurred.)
  - The process is _**terminated**_ (killed). This is sometimes referred to as abnormal
process termination, as opposed to the normal process termination that occurs
when a process terminates using _`exit()`_.
  - A _**core dump file**_ is generated, and the process is terminated. A core dump file
contains an image of the virtual memory of the process, which can be loaded
into a debugger in order to inspect the state of the process at the time that it
terminated.
  - The process is _**stopped**_—execution of the process is suspended
  - Execution of the process is _**resumed**_ after previously being stopped.

* Instead of accepting the default for a particular signal, a program can change the
action that occurs when the signal is delivered. **This is known as setting the _disposition
of the signal_**. A program can set one of the following dispositions for a signal:
  - The _**default action**_ should occur. This is useful to undo an earlier change of the
disposition of the signal to something other than its default.
  - The signal is _**ignored**_. This is useful for a signal whose default action would be to
terminate the process.
  - A _**signal handler**_ is executed.

* **A signal handler is a function, written by the programmer, that performs appropriate
tasks in response to the delivery of a signal**:rose:. For example, the shell has a handler
for the **`SIGINT` signal** (generated by the interrupt character, Control-C) that causes it to
stop what it is currently doing and return control to the main input loop, so that
the user is once more presented with the shell prompt.

* Notifying the kernel that a
handler function should be invoked is usually referred to as **_installing_ or _establishing_
a signal handler**:cupid::revolving_hearts:. When a signal handler is invoked in response to the delivery of a
signal, we say that the signal has been _handled_ or, synonymously, _caught_.

### Changing Signal Dispositions: `signal()`
* UNIX systems provide two ways of changing the disposition of a signal: `signal()` and
`sigaction()`
* The `signal()` system call, which is described in this section, was the original
API for setting the disposition of a signal, and it provides a simpler interface
than `sigaction()`.
* There are **variations in the behavior of `signal()`
across UNIX implementations** (Section 22.7), _**which mean that it should never be
used for establishing signal handlers in portable programs**_
* **Because of these portability issues, `sigaction()` is the (strongly) preferred**:punch::punch:

```c
#include <signal.h>

void ( *signal(int sig, void (*handler)(int)) ) (int);

//Returns previous signal disposition on success, or SIG_ERR on error
```
* **Using _Right-Left_ rule: we can decode `handler` as below:** :sparkling_heart::revolving_hearts:
  - `handler` is a pointer to a function(takes `int` as argument) returning  `void`
  - `signal` is a function(takes two arguments) returning pointer to function(takes `int` argument) returning `void`

- [x] **Function name itself is the address of function**(refer R&K notes). So you don't need to use `&` before function name to get its address while passing to a function which  expect a pointer to a function.  

- [x] **How should we call a function if a pointer to that function is only given?**    
The answer is, we should deference the function pointer variable with `*` and call the function as,
`int s = (*funcPointer)(argument list);`






* **Thus, a signal handler has the following general form:** :rose::cherry_blossom::revolving_hearts::herb:
```c
void
handler(int sig)
{
  /* Code for the handler */
}
```
* **The return value of `signal()` is the previous disposition of the signal** :rose:



* we could write code such as the following to temporarily establish a handler for a signal, and then reset the disposition of the signal to whatever it was previously

```c
void (*oldHandler)(int);

oldHandler = signal(SIGINT, newHandler);
if (oldHandler == SIG_ERR)
  errExit("signal");

/* Do something else here. During this time, if SIGINT is
    delivered, newHandler will be used to handle the signal. */

if (signal(SIGINT, oldHandler) == SIG_ERR)
  errExit("signal");
```
* **It is not possible to use `signal()` to retrieve the current disposition of a signal
without at the same time changing that disposition. To do that, we must use
`sigaction()`** :punch::punch:
* A successful call to `signal() `returns the previous disposition of the signal, which
may be the address of a previously installed handler function, or one of the constants
`SIG_DFL` or `SIG_IGN`. On error, `signal()` returns the value `SIG_ERR`.

### Introduction to Signal Handlers

*  A **_signal handler_** (also called a **_signal catcher_**) is a function that **is called when a specified
signal:punch: is delivered to a process**:heartpulse:
* Invocation of a  **signal handler may interrupt the main program flow** at any
time; _the kernel calls the handler on the process’s behalf, and when the handler
returns, execution of the program resumes at the point where the handler interrupted
it._
![pointer](images/signal_handler.PNG)

* **Installing a signal handler**
```c
//signals/ouch.c
#include <signal.h>
#include "tlpi_hdr.h"

static void
sigHandler(int sig)
{
  printf("Ouch!\n");          /* UNSAFE (see Section 21.1.2) */
}

int
main(int argc, char *argv[])
{
  int j;

  if (signal(SIGINT, sigHandler) == SIG_ERR)
    errExit("signal");

  for (j = 0; ; j++) {
    printf("%d\n", j);  
    sleep(3);                 /* Loop slowly... */
  }
}
```

```
$ ./ouch
0 Main program loops, displaying successive integers
Type Control-C
Ouch! Signal handler is executed, and returns
1 Control has returned to main program
2
Type Control-C again
Ouch!
3
Type Control-\ (the terminal quit character)
Quit (core dumped)
```
* **When the kernel invokes a signal handler, it passes the number of the signal that
caused the invocation as an integer argument to the handler**. (This is the `sig` argument
in the handler).
* If a signal handler catches only one type of signal,
then this argument is of little use. We can, however, _establish the same handler to
catch different types of signals and use this argument to determine which signal
caused the handler to be invoked_:rose:
* Real-world applications
should generally never call `stdio` functions from within a signal handler

```c
//signals/intquit.c
//Establishing the same handler for two different signals
#include <signal.h>
#include "tlpi_hdr.h"

static void
sigHandler(int sig)
{
  static int count = 0;

  /* UNSAFE: This handler uses non-async-signal-safe functions
    (printf(), exit(); see Section 21.1.2) */

  if (sig == SIGINT) {
    count++;
    printf("Caught SIGINT (%d)\n", count);
    return; /* Resume execution at point of interruption */
  }

  /* Must be SIGQUIT - print a message and terminate the process */

  printf("Caught SIGQUIT - that's all folks!\n");
  exit(EXIT_SUCCESS);
}
int
main(int argc, char *argv[])
{
  /* Establish same handler for SIGINT and SIGQUIT */

  if (signal(SIGINT, sigHandler) == SIG_ERR)
    errExit("signal");
  if (signal(SIGQUIT, sigHandler) == SIG_ERR)
    errExit("signal");
  for (;;)                /* Loop forever, waiting for signals */
    pause();              /* Block until a signal is caught */
}
```
