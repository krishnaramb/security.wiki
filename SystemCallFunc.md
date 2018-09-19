### Contents

### memset()
```c
 void * memset(void *str, int c, size_t n);
```
* The `memset()` copies the character `c` (**an unsigned char**) to the first `n` characters of the string pointed to, by the argument `str`.
  - `str` − This is a pointer to the block of memory to fill.
  - `c` − This is the value to be set. The value is passed as an `int`, but the function fills the block of memory using the unsigned char conversion of this value.
  - `n` − This is the **number of bytes** to be set to the value
  ```c
  struct sockaddr_un addr;
  memset(&addr, 0, sizeof(struct sockaddr_un));
  ```
### read()[_ref_](http://pubs.opengroup.org/onlinepubs/009696699/functions/read.html)
  ```c
  #include <unistd.h>
  ssize_t read(int fildes, void *buf, size_t nbyte);
  ```
* The `read()` function shall attempt to read `nbyte` bytes from the file associated with the open file descriptor, `fildes`, into the buffer pointed to by `buf`
* No data transfer shall occur past the current end-of-file
* If the starting position is at or after the end-of-file, 0 shall be returned.
* If the value of `nbyte` is greater than {`SSIZE_MAX`}, the result is implementation-defined.
* When attempting to read a file (other than a pipe or FIFO) that supports non-blocking reads and has no data currently available:
  - If `O_NONBLOCK` is set, `read()` shall return `-1` and set `errno` to [`EAGAIN`].
  - If `O_NONBLOCK` is clear, `read()` shall block the calling thread until some data becomes available.
  - The use of the `O_NONBLOCK` flag has no effect if there is some data available.
* **Upon successful completion, where `nbyte` is greater than `0`, `read()` shall mark for update the `st_atime` field of the file, and shall return the number of bytes read**:revolving_hearts:
* This number shall never be greater than `nbyte`
* The value returned may be less than `nbyte` if the number of bytes left in the file is less than `nbyte`, if the `read()` request was interrupted by a signal, or if the file is a pipe or FIFO or special file and has fewer than `nbyte` bytes immediately available for reading.
* If a `read()` is interrupted by a signal before it reads any data, it shall return `-1` with `errno` set to [`EINTR`].
* If a `read()` is interrupted by a signal after it has successfully read some data, it shall return the number of bytes read.

* For regular files, no data transfer shall occur past the offset maximum established in the open file description associated with fildes.

* **If fildes refers to a socket, `read()` shall be equivalent to `recv()` with no flags set.**
* **A `read()` from a STREAMS file can read data in three different modes: _byte-stream mode_, _message-nondiscard mode_, and _message-discard mode_**
* The default shall be **byte-stream mode** :revolving_hearts:. This can be changed using the `I_SRDOPT` `ioctl()` request, and can be tested with `I_GRDOPT ioctl()`.
* **In byte-stream mode,` read()` shall retrieve data from the STREAM until as many bytes as were requested are transferred, or until there is no more data to be retrieved.**  :hibiscus::palm_tree::cherry_blossom:
* **Byte-stream mode ignores message boundaries**



### Open questions
* **what are the differences between pipes and Unix sockets, and when/how should you choose one over the other?**
  - Pipes and FIFOs (also known as named pipes) provide a unidirectional interprocess communication channel.
  - A pipe has a read end and a write end. Data written to the write end of a pipe can be read from the read end of the pipe.
  - A socket is bidirectional and can be used by a lot of processes simultaneously. A process can accept many connections on the same socket and attend several clients simultaneously.
  - The kernel delivers a new file descriptor each time `connect` or `accept` is called on the socket. The packets will always go to the right process.
  - On a FIFO, this would be impossible. For bidirectional communication, you need two FIFOs, and you need a pair of FIFOs for each of your clients. There is no way of writing or reading in a selective way, because they are a much more primitive way to communicate
