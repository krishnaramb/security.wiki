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
