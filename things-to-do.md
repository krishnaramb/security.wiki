### Things to do

### Error handling apparatus
1. Open a file that doesn't exist and check its return value to be -1 and  at the same time verify that errno variable is getting updated with this error types
2. First create a file with Readonly privilege for a user. Run the program from the same user where the program opens this file in ReadWrite mode? I want to see the privilege clashes
3. Understand how this error is being handled by the socket program we tested in the tlpi book 
