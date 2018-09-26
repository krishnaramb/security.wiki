### what is a daemon?
* **A _daemon_ is a process that runs in the background, not connecting to any controlling
terminal** :rose::cherry_blossom::herb:
- [x]  _The lack of a controlling terminal ensures that **the kernel never automatically generates any job-control
or terminal-related signals** (such as `SIGINT`, `SIGTSTP`, and `SIGHUP`) for a daemon._
* Daemons are **normally started at boot time**, are **run as root or some other special user** (such as apache or postfix), and **handle system-level tasks**
* As a convention, the name of a daemon often ends in `d` (as in `crond` and `sshd`), but this is not required or
even universal
* **A daemon has two general requirements:** :punch::punch:_**it must run as a child of `init` and it must not
be connected to a terminal.**_:revolving_hearts:

### Creating a Daemon
* To become a daemon, a program performs the following steps:
- [x] **Perform a `fork()`, after which the parent exits and the child continues** (_As a consequence,
the daemon becomes a child of the `init` process._) This step is done
for two reasons:
    - Assuming the daemon was started from the command line, the parent’s
termination is noticed by the shell, which then displays another shell prompt
and leaves the child to continue in the background.
  - The child process is guaranteed not to be a _**process group leader**_, since it
inherited its **process group ID** from its parent and obtained its own unique
process ID, which differs from the inherited process group ID. This is
required in order to be able to successfully perform the next step.
- [x] **The child process calls `setsid()`**:punch: (Section 34.3) _to start a new session and free
itself of any association with a controlling terminal_
- [x] If the daemon never opens any terminal devices thereafter, then **we don’t need
to worry about the daemon reacquiring a controlling terminal**. _If the daemon
might later open a terminal device, then we must take steps **to ensure that the
device does not become the controlling terminal_**.
  - Specify the `O_NOCTTY` flag on any `open()` that may apply to a terminal device.
  - Alternatively, and more simply, perform a second `fork()` after the `setsid()`
call, and again have the parent exit and the (grand)child continue. This
ensures that the child is not the **session leader**, and thus, according to the
System V conventions **for the acquisition of a controlling terminal (which
Linux follows), the process can never reacquire a controlling terminal**
(Section 34.4).
- [x] Clear the **process umask** (Section 15.4.6), to ensure that, **when the daemon creates
files and directories, they have the requested permissions**:rose:
- [x] **Change the process’s current working directory, typically to the root directory
`(/)`**:hibiscus:. This is necessary _because a daemon usually runs until system shutdown; if
the daemon’s current working directory is on a file system other than the one
containing `/`, then that **file system can’t be unmounted**_:punch::revolving_hearts:  
Alternatively,
the daemon can change its working directory to a location where it
does its job or a location defined in its configuration file, _as long as we know
that the file system containing this directory never needs to be **unmounted_**. For
example, `cron` places itself in `/var/spool/cron`.
- [x] **Close all open file descriptors that the daemon has inherited from its parent**.
(_A daemon may need to keep certain inherited file descriptors open, so this
step is optional, or open to variation_:herb:.) This is done for a variety of reasons.
_Since the daemon has lost its controlling terminal and is running in the background,
it makes no sense for the daemon to keep file descriptors 0, 1, and 2
open if these refer to the terminal_. Furthermore, _**we can’t unmount any file systems
on which the long-lived daemon holds files open**_. _And, as usual, we
should close unused open file descriptors because file descriptors are a finite
resource_.
- [x] After having closed file descriptors 0, 1, and 2, a daemon normally opens `/dev/null`
and uses `dup2()` (or similar) to make all those descriptors refer to this device.This is done for two reasons:
  - It ensures that if the daemon calls library functions that perform I/O on
these descriptors, those functions _won’t unexpectedly fail_.
– It prevents the possibility that the daemon later opens a file using descriptor
1 or 2, which is then written to—and thus corrupted—by a library function
that expects to treat these descriptors as standard output and standard error
> **`/dev/null `is a virtual device that always discards the data written to it**:fire:. _When we
want to eliminate the standard output or error of a shell command, we can
redirect it to this file. Reads from this device always return end-of-file_.

```c
//program that daemonizes itself:
#include <sys/types.h>
#include <sys/stat.h>
#include <stdlib.h>
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <linux/fs.h>

int main (void)
{
  pid_t pid;
  int i;

  /* create new process */
  pid = fork ();

  if (pid == −1)
    return −1;

  else if (pid != 0)
    exit (EXIT_SUCCESS);

  /* create new session and process group */  
  if (setsid () == −1)
    return −1;

  /* set the working directory to the root directory */
  if (chdir ("/") == −1)
    return −1;

  /* close all open files--NR_OPEN is overkill, but works */
  for (i = 0; i < NR_OPEN; i++)
    close (i);

  /* redirect fd's 0,1,2 to /dev/null */
  open ("/dev/null", O_RDWR);       /* stdin */
  dup (0);                          /* stdout */
  dup (0);                          /* stderror */

  /* do its daemon thing... */

  return 0;
}
```
