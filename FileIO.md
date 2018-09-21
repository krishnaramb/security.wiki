### File I/O
* **Before a file can be read from or written to, it must be opened** :punch::punch:
* **The kernel maintains a per-process list of open files, called the _file table_**
* **This table is indexed via nonnegative integers known as file descriptors (often abbreviated _fds_)** :revolving_hearts::cupid::cherry_blossom:
* **Each entry in the list contains information about an open file, including a pointer to an in-memory copy of the file’s backing inode and associated metadata, such as the file position and access modes**
* Both user space and kernel space use file descriptors as unique cookies:
* **Opening a file returns a file descriptor, while subsequent operations (reading, writing, and so on) take the file
descriptor as their primary argument** :punch::punch:
* **File descriptors are represented by the C `int` type** :heartbeat::heartpulse::hibiscus:
* Each Linux process has a maximum number of files that it may open
* **File descriptors start at `0` and go up to one less than this maximum value** :fire:
* **Because negative values are not legal file descriptors, `−1` is often used to
indicate an error from a function that would otherwise return a valid file descriptor** :revolving_hearts:
* **Unless the process explicitly closes them, every process by convention has at least three
file descriptors open: 0, 1, and 2** :cherry_blossom::herb::four_leaf_clover::cherry_blossom:
* **File descriptor `0` is _standard in (stdin)_, file descriptor
`1` is _standard out (stdout)_, and file descriptor `2` is _standard error (stderr)_** :punch::fire::punch:
* Instead of referencing these integers directly,  **the C library provides the preprocessor defines
STDIN_FILENO, STDOUT_FILENO, and STDERR_FILENO, respectively for 0, 1 and 2** :revolving_hearts:
* **Normally, `stdin` is connected to the terminal’s input device (usually the user’s keyboard) and `stdout` and `stderr` are connected to the terminal’s display**
* _Users can redirect these standard file
descriptors and even pipe the output of one program into the input of another_
* File descriptors can reference more than just regular files
* Indeed, file descriptors are
used for accessing device files and pipes, directories and futexes, FIFOs and sockets—
**_following the everything-is-a-file philosophy_**, just about anything you can read or write
is accessible via a file descriptor
* **By default, a child process receives a copy of its parent’s file table** :boom::fire::punch:
* **The list of open files and their access modes, current file positions, and other metadata are the same, _but a
change in one process—say, the child closing a file—does not affect the other process’s
file table_** :rose::herb:


### Opening Files
* The most basic method of accessing a file is via the `read() `and `write() `system calls
* **Before a file can be accessed, however, it must be opened via an `open()` or `creat()` call.**
* _Once done using the file, it should be closed using the system call `close()`_


### The open() System Call
```c
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
int open (const char *name, int flags);
int open (const char *name, int flags, mode_t mode);
```
* The `open()` system call maps the file given by the pathname name to a _file descriptor_,
which it returns on success.
* The file position is to the start of the file (zero) and the file
is opened for access according to the _flags_ given by `flags`
* The flags argument is the **bitwise-OR** of one or more flags. It must contain an access
mode, which is one of `O_RDONLY`, `O_WRONLY`, or `O_RDWR`.
```c
//opens /home/kidd/madagascar for reading
int fd;
fd = open ("/home/kidd/madagascar", O_RDONLY);
if (fd == −1)
  /* error */
```
* **The process issuing the `open()` system call must have sufficient permissions to obtain the access requested** :punch::punch:
* **For example, if a file is read-only to a given user, then a process owned by that user can
open that file in `O_RDONLY` but not in `O_WRONLY` or `O_RDWR`** :cherry_blossom:

### Owners of New Files
* Determining which user owns a new file is straightforward: **the uid of the file’s owner
is the effective uid of the process creating the file**.


### Reading via read()
```c
#include <unistd.h>
ssize_t read (int fd, void *buf, size_t len);
```
* Consider the following naïve implementation
```c
unsigned long word;
ssize_t nr;

/* read a couple bytes into 'word' from 'fd' */
nr = read (fd, &word, sizeof (unsigned long));

if (nr == −1)
  /* error */
```

> _There are two problems with this naïve implementation: the call might return without
reading all `len` bytes, and it could produce certain actionable errors that this code does
not check for and handle. Code such as this, unfortunately, is very common. **Let’s see
how to improve it**_.

### Reading All the Bytes
* **How can we ensure we are reading all bytes?**
* If you want to handle all errors and actually read all `len` bytes (at least up to an `EOF`), _we need a loop, and a handful of conditional statements_
```c
ssize_t ret;

while (len != 0 && (ret = read (fd, buf, len)) != 0) {
  if (ret == −1) {
    if (errno == EINTR)
      continue;

    perror ("read");
    break;
  }

  len -= ret;
  buf += ret;
}
```
>This snippet handles all five conditions. The loop reads `len` bytes from the current file
position of `fd` into `buf`, which of course must be at least `len` bytes in length. It continues
reading until it reads all `len` bytes, or until EOF is reached. If more than zero, but less
than `len` bytes are read, `len` is reduced by the amount read, `buf` is increased by the
amount read, and the call is reissued. If the call returns −1, and `errno` equals EINTR, the
call is reissued without updating the parameters. If the call returns −1, and `errno` is set
to anything else, `perror()` is called to print a description to standard error and the loop
terminates.
