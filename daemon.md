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
- [x] Perform a `fork()`, after which the parent exits and the child continues. (_As a consequence,
the daemon becomes a child of the `init` process._) This step is done
for two reasons:
    - Assuming the daemon was started from the command line, the parent’s
termination is noticed by the shell, which then displays another shell prompt
and leaves the child to continue in the background.
  - The child process is guaranteed not to be a _**process group leader**_, since it
inherited its **process group ID** from its parent and obtained its own unique
process ID, which differs from the inherited process group ID. This is
required in order to be able to successfully perform the next step.
