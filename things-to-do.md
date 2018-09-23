### Things to do

### Error handling apparatus
- [x] Open a file that doesn't exist and check its return value to be -1 and  at the same time verify that `errno` variable is getting updated with this error types
- [x] First create a file with Readonly privilege for a user. Run the program from the same user where the program opens this file in ReadWrite mode? I want to see the privilege clashes
- [ ] Understand how this error is being handled by the socket program we tested in the tlpi book
- [ ] Verify that when fork is executed, the child and parent process keep the same file descriptor info. Open a file in main process in WR mode. Write "I am the parent before calling fork". Call the fork and write 100 times "parent" in parent and 100 times "child" in child process. Observe how these text are intermingled.
- [ ] Synchronize the above so that parent will `wait()` until the child process is exited using `exit()` call.
