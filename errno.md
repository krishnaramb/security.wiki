### Error handling in system call
* In system programming, an error is signified via a function’s return value and
described via a special variable, `errno`.
* If the return value of the system call service routine indicated an error, the
wrapper function sets the global variable `errno` (see Section 3.4) using this
value.
* The wrapper function then returns to the caller, providing an integer
return value indicating the success or failure of the system call.
> On Linux, system call service routines follow a convention of returning a
nonnegative value to indicate success. In case of an error, the routine returns a
negative number, which is the negated value of one of the errno constants.
When a negative value is returned, the C library wrapper function negates it
(to make it positive), copies the result into errno, and returns –1 as the function
result of the wrapper to indicate an error to the calling program.

* Almost every system call and library function returns some type of status value indicating
whether the call succeeded or failed.
* This status value should always be
checked to see whether the call succeeded. If it did not, then appropriate action
should be taken—at the very least, the program should display an error message
warning that something unexpected occurred.
* _The manual page for each system call documents the possible return values of the
call, showing which value(s) indicate an error._
* **Usually, an error is indicated by a
return of `–1`. Thus, a system call can be checked with code such as the following:**
```c

fd = open(pathname, flags, mode);     /* system call to open a file */
if (fd == -1) {
    // Code to handle the error
}
...
if (close(fd) == -1) {
    // Code to handle the error
}
```

* When a system call fails, it sets the global integer variable `errno` to a positive value
that identifies the specific error.
* Including the `<errno.h> `header file provides a declaration
of `errno`, as well as a set of constants for the various error numbers.

* simple example of the use of `errno` to diagnose a system call error:
```c
cnt = read(fd, buf, numbytes);
if (cnt == -1) {
  if (errno == EINTR)
    fprintf(stderr, "read was interrupted by a signal\n");
  else {
    /* Some other error occurred */
  }
}
```

* **Successful system calls and library functions never reset `errno` to `0`, so this variable
may have a nonzero value as a consequence of an error from a previous call** :hibiscus::cherry_blossom::four_leaf_clover:
>  Therefore, when checking for an error, we should
always first check if the function return value indicates an error, and only then
examine `errno` to determine the cause of the error

* A common course of action after a failed system call is to print an error message
based on the `errno` value. The `perror() `and `strerror() `library functions are provided
for this purpose.

* The `perror()` function prints the string pointed to by its msg argument, followed
by a message corresponding to the current value of `errno`.

  ```c
  #include <stdio.h>
  void perror(const char *msg);
  ```
* A simple way of handling errors from system calls would be as follows:
```c
fd = open(pathname, flags, mode);

if (fd == -1) {
  perror("open");
  exit(EXIT_FAILURE);
}
```
