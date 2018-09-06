### Unix Socket

* Sockets are a method of IPC that allow data to be exchanged between applications,
either on the same host (computer) or on different hosts connected by a network.
* In a typical client-server scenario, applications communicate using sockets as follows:
  - Each application creates a socket. A socket is the **“apparatus”** that allows communication, and both applications require one.
  - The server binds its socket to a **well-known address** (name) so that **clients can locate it**. :boom:

* A socket is created using the `socket()` system call, which returns a **file descriptor** used to refer to the socket in subsequent system calls: :two_hearts:
  ```
  fd = socket(domain, type, protocol);
  ```
* For all applications described in this book, **protocol is always specified as `0`**.
