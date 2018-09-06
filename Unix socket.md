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

### Communication domains
* Sockets exist in a _**communication domain**_, which determines:
  - the method of identifying a socket (i.e., **the format of a socket “address”**); and
  - the range of communication (i.e., either between applications on the same host
or between applications on different hosts connected via a network).
* Modern Operating system supports
  - The _**UNIX (AF_UNIX)**_ domain allows communication **between applications on
the same host**.:sparkling_heart:
  - The _**IPv4 (AF_INET)**_ domain allows communication between applications running
**on hosts connected via** an Internet Protocol version 4 **(IPv4)** network.
  - The _**IPv6 (AF_INET6)**_ domain allows communication between applications running
**on hosts connected via** an Internet Protocol version 6 **(IPv6)** network.
Although IPv6 is designed as the successor to IPv4, the latter protocol is currently
still the most widely used.  

* socket domain summary:
 ![pointer](images/socket_domain.PNG)
