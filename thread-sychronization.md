### Protecting Accesses to Shared Variables: Mutexes
* **One of the principal advantages of threads is that they can share information via
global variables**. _However, this easy sharing comes at a cost:_ _**we must take care that
multiple threads do not attempt to modify the same variable at the same time, or
that one thread doesn’t try to read the value of a variable while another thread is
modifying it.**_
* The term **_critical section_** is used to refer to a section of code that
accesses a shared resource and whose execution should be atomic; **that is, its execution
should not be interrupted by another thread that simultaneously accesses the
same shared resource**.
```c
//Incorrectly incrementing a global variable from two threads
//threads/thread_incr.c
#include <pthread.h>
#include "tlpi_hdr.h"

static int glob = 0;

static void *                       /* Loop 'arg' times incrementing 'glob' */
threadFunc(void *arg)
{
  int loops = *((int *) arg);
  int loc, j;

  for (j = 0; j < loops; j++) {
    loc = glob;
    loc++;
    glob = loc;
  }
  return NULL;
}

int
main(int argc, char *argv[])
{
  pthread_t t1, t2;
  int loops, s;

  loops = (argc > 1) ? getInt(argv[1], GN_GT_0, "num-loops") : 10000000;

  s = pthread_create(&t1, NULL, threadFunc, &loops);
  if (s != 0)
    errExitEN(s, "pthread_create");
  s = pthread_create(&t2, NULL, threadFunc, &loops);
  if (s != 0)
    errExitEN(s, "pthread_create");
  s = pthread_join(t1, NULL);
  if (s != 0)
    errExitEN(s, "pthread_join");
  s = pthread_join(t2, NULL);
  if (s != 0)
    errExitEN(s, "pthread_join");

  printf("glob = %d\n", glob);
  exit(EXIT_SUCCESS);
}
```
![pointer](images/threads_wo_sync.PNG)




* When we run the above program  specifying that each thread should increment
the variable 1000 times, all seems well:
```
$ ./thread_incr 1000
glob = 2000
```
* However, what has probably happened here is that the first thread completed all of
its work and terminated before the second thread even started. When we ask both
threads to do a lot more work, we see a rather different result:
```
$ ./thread_incr 10000000
glob = 16517656
```
* At the end of this sequence, the value of glob should have been 20 million. The
problem here results from execution sequences such as the following

* This nondeterministic behavior is a consequence of the vagaries of the kernel’s
CPU scheduling decisions.

* To avoid the problems that can occur when threads try to update a shared variable,
we must use a _mutex_ (short for _mutual exclusion_) to ensure that only one thread
at a time can access the variable.

* More generally, _mutexes_ can be used to ensure
atomic access to any shared resource, but protecting shared variables is the most
common use.

* A mutex has two states: locked and unlocked. At any moment, at most one
thread may hold the lock on a mutex. Attempting to lock a mutex that is already
locked either blocks or fails with an error, depending on the method used to place
the lock.
