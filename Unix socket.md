### contents
[1. Unix Socket](#unix-socket)   
[2. Communication domains](#communication-domains)    
[3. socket domain summary](#socket-domain-summary)  
[4. Socket types](#socket-types)  
[5. Socket system calls](#socket-system-calls)  
[6. Creating a Socket: `socket()`](#creating-a-socket-socket)  
[7. Binding a Socket to an Address: `bind()`](#binding-a-socket-to-an-address-bind)  
[8. Generic Socket Address Structures: `struct sockaddr`](#generic-socket-address-structures-struct-sockaddr)  
[9. Stream Sockets](#stream-sockets)  
[10. Active and passive sockets](#active-and-passive-sockets)  
[11. Listening for Incoming Connections: listen()](#listening-for-incoming-connections-listen)  
[12. Accepting a Connection: accept()](#accepting-a-connection-accept)  
[13. Connecting to a Peer Socket: connect()](#connecting-to-a-peer-socket-connect)  
[14. I/O on Stream Sockets](#io-on-stream-sockets)  
[15. Connection Termination: _close()_](#connection-termination-close)  
[16. UNIX Domain Socket Addresses: _struct sockaddr_un_](#unix-domain-socket-addresses-struct-sockaddr_un)  
[17. Stream Sockets in the UNIX Domain](#stream-sockets-in-the-unix-domain)  
[18. UNIX Domain Socket Permissions](#unix-domain-socket-permissions)  
[19. The Linux Abstract Socket Namespace](#the-linux-abstract-socket-namespace)
[20. Socket Design](#socket-design)  



### Unix Socket

* Sockets are a method of IPC that allow data to be exchanged between applications,
either on the same host (computer) or on different hosts connected by a network.
* In a typical client-server scenario, applications communicate using sockets as follows:
  - Each application creates a socket. A socket is the **“apparatus”** that allows communication, and both applications require one.
  - **The server binds its socket to a well-known address (name) so that clients can locate it.** :boom::punch:::hibiscus:

* A socket is created using the `socket()` system call, which returns a **file descriptor** used to refer to the socket in subsequent system calls: :two_hearts::cherry_blossom:
  ```c
  fd = socket(domain, type, protocol);
  ```
* For all applications described in this book, **protocol is always specified as `0`**.

### Communication domains
* Sockets exist in a _**communication domain**_, which determines:
  - **the method of identifying a socket** (i.e., **the format of a socket “address”**); and
  - **the range of communication** (i.e., either between applications on the same host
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

### socket domain summary
 ![pointer](images/socket_domain.PNG)

### Socket types
* Every sockets implementation provides at least two types of sockets: **stream and
datagram**:four_leaf_clover::tulip:. These socket types are supported in both the UNIX and the Internet
domains.
![pointer](images/socket_types.PNG)

* _Stream sockets_ (**SOCK_STREAM**) provide a reliable, bidirectional, byte-stream communication
channel. By the terms in this description, we mean the following:
* _Reliable_ means that we are guaranteed that either the transmitted data will
arrive intact at the receiving application, exactly as it was transmitted by the
sender (assuming that neither the network link nor the receiver crashes), or
that we’ll receive notification of a probable failure in transmission.
* _Bidirectional_ means that data may be transmitted in either direction between
two sockets.
* **_Byte-stream_ means that, as with pipes, there is no concept of message boundaries**:two_hearts:

* **A stream socket is similar to using a pair of pipes to allow bidirectional communication between two applications** :sparkling_heart:, with the difference that (Internet domain) sockets permit communication over a network.
* **Stream sockets operate in connected pairs**:two_hearts:. For this reason, stream sockets are
described as **connection-oriented**.
* The term _**peer socket**_ refers to the socket at the other
end of a connection; _**peer address**_ denotes the address of that socket; and _**peer
application**_ denotes the application utilizing the peer socket.
* Sometimes, the term _**remote**_ (or _**foreign**_) is used synonymously with _**peer**_.
* Analogously, sometimes the term
local is used to refer to the application, socket, or address for this end of the connection
* **A stream socket can be connected to only one peer** :boom:

* _Datagram sockets_ (**SOCK_DGRAM)** allow data to be exchanged in the form of messages called **datagrams**.
* With datagram sockets, **message boundaries are preserved**,:heartpulse:
but **data transmission is not reliable**
* **Messages may arrive out of order, be duplicated,
or not arrive at all.**
* **Datagram sockets** are an example of the more generic concept of a
**connectionless socket**.
* **Unlike a stream socket, a datagram socket doesn’t need to be
connected to another socket in order to be used**. :fire: :sparkling_heart::heartpulse:
* In the Internet domain, datagram sockets employ the User Datagram Protocol
(UDP), and stream sockets (usually) employ the Transmission Control Protocol (TCP).

### Socket system calls
* The key socket system calls are the following:
  - The `socket() `system call creates a new socket.
  - The `bind() `system call binds a socket to an address. Usually, a server employs
this call to bind its socket to a well-known address so that clients can locate
the socket.
  - The `listen()` system call allows a **stream socket** :fire: to accept incoming connections
from other sockets.
  - The `accept()` system call accepts a connection from a peer application on a listening stream socket, and optionally returns the address of the peer socket.
  - The `connect()` system call establishes a connection with another socket.

* Socket I/O can be performed using the conventional `read()` and `write()` system calls, or using a range of socket-specific system calls (e.g., `send()`, `recv()`, `sendto()`, and `recvfrom()`).

* **By default, these system calls block if the I/O operation can’t be completed
immediately.**

* Nonblocking I/O is also possible, by using the `fcntl()` **F_SETFL**
operation (Section 5.3) to enable the **O_NONBLOCK** open file status flag.

  - On Linux, we can call `ioctl(fd, FIONREAD, &cnt)` to obtain the number of
unread bytes available on the stream socket referred to by the file descriptor
`fd`.
  - For a **datagram socket**, this operation returns the **number of bytes in the
next unread datagram** (which may be zero if the next datagram is of zero
length), or zero if there are no pending datagrams

### Creating a Socket: `socket()`
* The socket() system call creates a new socket.
  ```c
  #include <sys/socket.h>
  int socket(int domain, int type, int protocol);
  //Returns file descriptor on success, or –1 on error
  ```

* The `domain` argument specifies the communication domain for the socket.
* The `type` argument specifies the socket type. This argument is usually specified as either
`SOCK_STREAM`, to create a stream socket, or `SOCK_DGRAM`, to create a datagram socket :boom:
* The `protocol` argument is always specified as `0` for the socket types we describe in
this book
* Nonzero `protocol` values are used with some socket types that we don’t
describe. For example, protocol is specified as `IPPROTO_RAW` for raw sockets (`SOCK_RAW`).

* **On success, `socket()` returns a file descriptor used to refer to the newly created socket in later system calls.**
* Upon successful completion, `socket() `shall return a **non-negative integer**, the socket file descriptor. Otherwise, a value of `-1` shall be returned and `errno` set to indicate the error. :two_hearts: :sparkling_heart: :hibiscus:. More can be found [here](http://pubs.opengroup.org/onlinepubs/009695399/functions/socket.html).

### Binding a Socket to an Address: `bind()`
* The `bind()` system call binds a socket to an address.
  ```c
  #include <sys/socket.h>
  int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
  //Returns 0 on success, or –1 on error
  ```

* The `sockfd` argument is a file descriptor obtained from a previous call to `socket()`.
* The `addr` argument is a pointer to a structure specifying the address to which this socket is to be bound. The type of structure passed in this argument depends on the socket domain.
* The `addrlen` argument specifies the size of the address structure.
* The `socklen_t` data type used for the `addrlen` argument is an integer type specified by SUSv3.

* **Typically, we bind a server’s socket to a well-known address—that is, a fixed
address that is known in advance to client applications that need to communicate
with that server**.:two_hearts: :sparkling_heart: :hibiscus:

### Generic Socket Address Structures: `struct sockaddr`
* The `addr` and `addrlen` arguments to `bind()` require some further explanation
* If we look at [above](#socket-domain-summary), we see that each socket domain uses a different address format. For example, **UNIX domain** sockets use **pathnames**, while **Internet domain** sockets use the combination of an **IP address plus a port number**
* For each socket domain, a different structure type is defined to store a socket address
* However, because system calls such as **`bind()` are generic to all socket domains**,:two_hearts: they **must be able to accept address structures of any type**:punch::punch:.
* In order to permit this, **the sockets API defines a generic address structure, `struct sockaddr`.**
* **The only purpose for this type is to cast the various domain-specific address structures to a single type for use as arguments in the socket system calls**. ::thumbsup:
* The `sockaddr` structure is typically defined as follows:
  ```c
  struct sockaddr {
    sa_family_t sa_family;          /* Address family (AF_* constant) */
    char sa_data[14];               /* Socket address (size varies
                                      according to socket domain) */
  };
  ```

* This structure serves as a template for all of the domain-specific address structures
* Each of these address structures begins with a `family` field corresponding to the
`sa_family` field of the `sockaddr` structure. (The `sa_family_t` data type is an integer type
specified in SUSv3.)
* The value in the `family` field is sufficient to determine the size
and format of the address stored in the remainder of the structure.

### Stream Sockets
* The operation of stream sockets can be explained by analogy with the telephone
system:
* The `socket()` system call, which creates a socket, is the equivalent of installing a
telephone. **In order for two applications to communicate, each of them must
create a socket.**
* Communication via a stream socket is analogous to a telephone call. One application
must connect its socket to another application’s socket before communication
can take place. Two sockets are connected as follows:
  - One application calls `bind()` in order to bind the socket to a _well-known
address_, and then calls `listen()` to notify the _kernel of its willingness to
accept incoming connections_. This step is analogous to having a known
telephone number and ensuring that our telephone is turned on so that
people can call us.
  - The other application establishes the connection by calling `connect()`, specifying
the address of the socket to which the connection is to be made. This
is analogous to dialing someone’s telephone number.
  - The application that called `listen()` then accepts the connection using `accept()`.
This is analogous to picking up the telephone when it rings. **If the `accept()` is
performed before the peer application calls `connect()`, then the `accept()` blocks**
(“waiting by the telephone”).
* Once a connection has been established, data can be transmitted in both directions
between the applications (analogous to a two-way telephone conversation)
until one of them closes the connection using `close()`.
* Communication is performed using the conventional `read()` and `write()` system calls or via a number of socket specific
system calls (such as `send()` and `recv()`) that provide additional functionality

### Active and passive sockets
* Stream sockets are often distinguished as being either active or passive:
* By default, a socket that has been created using `socket()` is active. **An active socket
can be used in a connect() call to establish a connection to a passive socket.** This is
referred to as performing **an active open**.
* A passive socket (also called a listening socket :sparkling_heart:) is one that has been marked to
allow incoming connections by calling `listen()`. **Accepting an incoming connection
is referred to as performing a passive open.**
* **In most applications that employ stream sockets, the server performs the passive
open, and the client performs the active open.**
![pointer](images/stream_socket_flow.PNG)

### Listening for Incoming Connections: listen()
* The `listen()` system call marks the stream socket referred to by the file descriptor
`sockfd` as passive. The socket will subsequently be used to accept connections from
other (active) sockets.
  ```c
  #include <sys/socket.h>
  int listen(int sockfd, int backlog);
  //Returns 0 on success, or –1 on error
  ```
* **We can’t apply `listen() `to a connected socket—that is, a socket on which a `connect()`
has been successfully performed or a socket returned by a call to `accept()`.** ::revolving_hearts::cupid:
* To understand the purpose of the `backlog` argument, we first observe that the
client may call `connect()` before the server calls `accept()`. This could happen, for
  example, because the server is busy handling some other `client(s)`. **This results in a
  pending connection**, as illustrated in Figure 56-2.
![pointer](images/pending_socket_connection.PNG)
* The kernel must record some information about each pending connection request
so that a subsequent `accept()` can be processed. **The `backlog` argument allows us to
limit the number of such pending connections** :cupid:
* Connection requests up to this limit (backlog)
succeed immediately
* **Further connection requests block until a pending connection
is accepted (via `accept()`), and thus removed from the queue of pending connections.** :four_leaf_clover::hibiscus::fire:


### Accepting a Connection: accept()
* The `accept()` system call accepts an incoming connection on the listening stream
socket referred to by the file descriptor `sockfd`.
* **If there are no pending connections
when `accept()` is called, the call blocks until a connection request arrives.**
  ```c
  #include <sys/socket.h>
  int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
  //Returns file descriptor on success, or –1 on error
  ```
* **The key point to understand about `accept()` is that it creates a new socket, and it is
this new socket that is connected to the peer socket that performed the `connect()`.** :hibiscus::cupid::revolving_hearts:
* **A file descriptor for the connected socket is returned as the function result of the
`accept()` call.** :punch::punch:
* The listening socket (`sockfd`) remains open, and can be used to accept
further connections. :punch:

* **A typical server application creates one listening socket, binds
it to a well-known address, and then handles all client requests by accepting connections
via that socket.**

* **The remaining arguments to `accept()` return the address of the peer socket.** :thumbsup:
* The `addr` argument points to a structure that is used to return the socket address. The type
of this argument depends on the socket domain (as for `bind()`).
* The `addrlen` argument is a value-result argument. **It points to an integer that,
prior to the call, must be initialized to the size of the buffer pointed to by `addr`, so
that the kernel knows how much space is available to return the socket address.** :cupid::revolving_hearts::sparkling_heart:
* **Upon return from `accept()`, this integer is set to indicate the number of bytes of data
actually copied into the buffer.** :heartbeat:
* **If we are not interested in the address of the peer socket, then `addr` and `addrlen`
should be specified as `NULL` and `0`, respectively**. (If desired, we can retrieve the peer’s
address later using the `getpeername()` system call)

### Connecting to a Peer Socket: connect()
* **The `connect()` system call connects the active socket referred to by the file descriptor
`sockfd` to the listening socket whose address is specified by `addr` and `addrlen`**.
  ```c
  #include <sys/socket.h>
  int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
  //Returns 0 on success, or –1 on error
  ```
* The `addr` and `addrlen` arguments are specified in the same way as the corresponding
arguments to `bind()`.
* If `connect()` fails and we wish to reattempt the connection, then SUSv3 specifies
that the portable method of doing so is to close the socket, create a new socket, and
reattempt the connection with the new socket

### I/O on Stream Sockets
* A pair of connected stream sockets provides a bidirectional communication channel
between the two endpoints. Figure 56-3 shows what this looks like in the UNIX
domain.
 ![pointer](images/bidirectional_comm_channel.PNG)

 * The semantics of I/O on connected stream sockets are similar to those for pipes:
 * To perform I/O, we use the `read()` and `write()` system calls (or the socket-specific
`send()` and `recv()`, which we describe in Section 61.3). Since sockets are bidirectional,
both calls may be used on each end of the connection.
* A socket may be closed using the `close()` system call or as a consequence of the
application terminating. Afterward, when the peer application attempts to
read from the other end of the connection, it receives `end-of-file` (once all buffered
data has been read).
* If the peer application attempts to write to its socket,
it receives a `SIGPIPE` signal, and the system call fails with the error `EPIPE`.
* the usual way of dealing with this possibility is to ignore
the `SIGPIPE` signal and find out about the closed connection via the `EPIPE` error


### Connection Termination: _close()_
* The usual way of terminating a stream socket connection is to call `close()`.
* **If multiple file descriptors refer to the same socket, then the connection is terminated when all
of the descriptors are closed.**
* Suppose that, after we close a connection, the peer application crashes or otherwise
fails to read or correctly process the data that we previously sent to it.
* In this case, we have no way of knowing that an error occurred. If we need to ensure that
the data was successfully read and processed, **then we must build some type of
acknowledgement protocol into our application**
* This normally consists of an
explicit acknowledgement message passed back to us from the peer
* we describe the `shutdown()` system call, which provides finer
control of how a stream socket connection is closed.

### UNIX Domain Socket Addresses: _struct sockaddr_un_
* In the UNIX domain, a socket address takes the form of a pathname, and the
domain-specific socket address structure is defined as follows:
```c
struct sockaddr_un {
  sa_family_t sun_family;     // Always AF_UNIX
  char sun_path[108];         // Null-terminated socket pathname
};
```
* In order **to bind a UNIX domain socket to an address**, we **initialize a
`sockaddr_un` structure**:revolving_hearts:, and **then pass a (cast) pointer**:punch::punch: to this structure as the `addr`
argument to `bind()`, and **specify `addrlen `as the size of the structure** :revolving_hearts:, as shown below
```c
//Binding a UNIX domain socket
const char *SOCKNAME = "/tmp/mysock";
int sfd;
struct sockaddr_un addr;
sfd = socket(AF_UNIX, SOCK_STREAM, 0);          // Create socket
if (sfd == -1)
  errExit("socket");

memset(&addr, 0, sizeof(struct sockaddr_un));   //Clear structure
addr.sun_family = AF_UNIX;                      // UNIX domain address
strncpy(addr.sun_path, SOCKNAME, sizeof(addr.sun_path) - 1);

if (bind(sfd, (struct sockaddr *) &addr, sizeof(struct sockaddr_un)) == -1)
  errExit("bind");
```
* The use of the `memset()` call above ensures that all of the structure fields
have the value `0`.
* **The subsequent `strncpy()` call takes advantage of this by specifying
its final argument as one less than the size of the `sun_path` field, to ensure that this
field always has a terminating null byte**  :fire::thumbsup:

* Using `memset()` to zero out the entire structure,
rather than initializing individual fields, ensures that any nonstandard fields
that are provided by some implementations are also initialized to `0`.

* **When used to bind a UNIX domain socket, `bind() `creates an entry in the file system.**  :sparkling_heart::hibiscus:(Thus, a directory specified as part of the socket pathname needs to be accessible and writable.:boom:)
* The ownership of the file is determined according to the usual rules for file creation (read further for ownership rules)
* The file is marked as a socket. **When `stat()` is applied to this pathname, it returns the value `S_IFSOCK` in the file-type component of
the `st_mode` field of the `stat structure`**
* When listed with `ls –l`, a UNIX domain socket is shown with the type `s`in the first column, and `ls –F` appends an
equal sign `(=)` to the socket pathname.

### The following points are worth noting about binding a UNIX domain socket:
* **We can’t bind a socket to an existing pathname** (`bind()` fails with the error
`EADDRINUSE`).
* It is usual to **bind a socket to an absolute pathname**, so that the socket resides
at a fixed address in the file system.
* **A socket may be bound to only one pathname; conversely, a pathname can be
bound to only one socket.**
* When the socket is no longer required, its pathname entry can (and generally
should) be removed using `unlink()` (or `remove()`).
* In most of our example programs, we bind UNIX domain sockets to pathnames in
the `/tmp` directory, because this directory is normally present and writable on every
system. **Be aware, however, that this is generally not a good
design technique.**
* creating files in publicly writable directories such as `/tmp` **can lead to various security vulnerabilities**
* For example, by creating a pathname in `/tmp` with the same name as that used by the application
socket, we can create a simple **denial-of-service attack**.
* **Real-world applications should `bind()` UNIX domain sockets to absolute pathnames in suitably secured
directories.** :hibiscus::cupid::four_leaf_clover:

### Stream Sockets in the UNIX Domain
* We now present a simple **client-server application that uses stream sockets in the
UNIX domain**.
* The client program  connects to the server, and uses
the connection to transfer data from its standard input to the server.
* The server program accepts client connections, and transfers all data sent on the
connection by the client to standard output.
* The server is a simple example of **an iterative server—a server** that handles one client at a time before proceeding to the
next client. (We consider server design in more detail in Chapter 60.)
```c
//sockets/us_xfr.h
//Header file for us_xfr_sv.c and us_xfr_cl.c
#include <sys/un.h>
#include <sys/socket.h>
#include "tlpi_hdr.h"
#define SV_SOCK_PATH "/tmp/us_xfr"
#define BUF_SIZE 100
```
* **A simple UNIX domain stream socket server**
```c
//sockets/us_xfr_sv.c
#include "us_xfr.h"
#define BACKLOG 5
int main(int argc, char *argv[])
{
  struct sockaddr_un addr;
  int sfd, cfd;
  ssize_t numRead;
  char buf[BUF_SIZE];

  sfd = socket(AF_UNIX, SOCK_STREAM, 0);
  if (sfd == -1)
    errExit("socket");

  /* Construct server socket address, bind socket to it,
  and make this a listening socket */

  if (remove(SV_SOCK_PATH) == -1 && errno != ENOENT)
    errExit("remove-%s", SV_SOCK_PATH);

  memset(&addr, 0, sizeof(struct sockaddr_un));
  addr.sun_family = AF_UNIX;
  strncpy(addr.sun_path, SV_SOCK_PATH, sizeof(addr.sun_path) - 1);

  if (bind(sfd, (struct sockaddr *) &addr, sizeof(struct sockaddr_un)) == -1)
    errExit("bind");

  if (listen(sfd, BACKLOG) == -1)
    errExit("listen");

  for (;;) { /* Handle client connections iteratively */

    /* Accept a connection. The connection is returned on a new
    socket, 'cfd'; the listening socket ('sfd') remains open
    and can be used to accept further connections. */

    cfd = accept(sfd, NULL, NULL);
    if (cfd == -1)
      errExit("accept");

    /* Transfer data from connected socket to stdout until EOF */

    while ((numRead = read(cfd, buf, BUF_SIZE)) > 0)
      if (write(STDOUT_FILENO, buf, numRead) != numRead)
        fatal("partial/failed write");

    if (numRead == -1)
      errExit("read");

    if (close(cfd) == -1)
      errMsg("close");
  }
}
```

* The server performs the following steps:
  - Create a socket.
  - Remove any existing file with the same pathname as that to which we want to
bind the socket.
  * Construct an address structure for the server’s socket, bind the socket to that
  address, and mark the socket as a listening socket.
  * Execute an infinite loop to handle incoming client requests. Each loop iteration
  performs the following steps:
    * Accept a connection, obtaining a new socket, cfd, for the connection.
    *  Read all of the data from the connected socket and write it to standard output.
    * Close the connected socket cfd.
* The server must be terminated manually (e.g., by sending it a signal).





* **A simple UNIX domain stream socket client**

```c
//sockets/us_xfr_cl.c
#include "us_xfr.h"
int main(int argc, char *argv[])
{
  struct sockaddr_un addr;
  int sfd;
  ssize_t numRead;
  char buf[BUF_SIZE];

  sfd = socket(AF_UNIX, SOCK_STREAM, 0); /* Create client socket */
  if (sfd == -1)
    errExit("socket");

  /* Construct server address, and make the connection */

  memset(&addr, 0, sizeof(struct sockaddr_un));
  addr.sun_family = AF_UNIX;
  strncpy(addr.sun_path, SV_SOCK_PATH, sizeof(addr.sun_path) - 1);

  if (connect(sfd, (struct sockaddr *) &addr,
              sizeof(struct sockaddr_un)) == -1)
    errExit("connect");
  /* Copy stdin to socket */
  while ((numRead = read(STDIN_FILENO, buf, BUF_SIZE)) > 0)
    if (write(sfd, buf, numRead) != numRead)
      fatal("partial/failed write");

  if (numRead == -1)
    errExit("read");

  exit(EXIT_SUCCESS); /* Closes our socket; server sees EOF */
}
```
* The client program performs the following steps:
  * Create a socket.
  * Construct the address structure for the server’s socket and connect to the
  socket at that address.
  * Execute a loop that copies its standard input to the socket connection. Upon
  encountering end-of-file in its standard input, the client terminates, with the
  result that its socket is closed and the server sees end-of-file when reading from
  the socket on the other end of the connection.

### shell session log
* We begin by running the server in the background:
```sh
$ ./us_xfr_sv > b &
[1] 9866
```

```sh
$ ls -lF /tmp/us_xfr                     Examine socket file with ls
srwxr-xr-x 1 mtk users 0 Jul 18 10:48 /tmp/us_xfr=
```
* We then create a test file to be used as input for the client, and run the client:
```sh
$ cat *.c > a
$ ./us_xfr_cl < a                       Client takes input from test file
```
* At this point, the child has completed. Now we terminate the server as well, and
check that the server’s output matches the client’s input:
```sh
$ kill %1                               Terminate server
[1]+ Terminated ./us_xfr_sv >b          Shell sees server’s termination
$ diff a b
$
```
* The `diff` command produces no output, indicating that the input and output files
are identical.
* Note that after the server terminates, the socket pathname continues to exist.
This is why the server uses `remove()` to remove any existing instance of the socket
pathname before calling `bind()`.
* If we did not do this, then the `bind()` call would fail if a previous invocation
of the server had already created this socket pathname.


### UNIX Domain Socket Permissions
* _The ownership and permissions of the socket file determine which processes are
able to communicate with that socket_
* **To connect to a UNIX domain stream socket, write permission is required on
the socket file** :punch:
* **To send a datagram to a UNIX domain datagram socket, write permission is
required on the socket file.** :punch:
* **In addition, `execute` (search) permission is required on each of the directories in
the socket pathname.**
* **By default, a socket is created (by `bind()`) with all permissions granted to owner
(user), group, and other**.
* To change this, we can precede the call to `bind()` with a call to `umask()` to disable the permissions that we do not wish to grant

### The Linux Abstract Socket Namespace
* The so-called _abstract namespace_ is a Linux-specific feature that allows us to bind a
UNIX domain socket to a name without that name being created in the file system
* **potential advantages:**
  - We don’t need to worry about possible collisions with existing names in the
file system.
  - It is not necessary to unlink the socket pathname when we have finished using
the socket. The abstract name is automatically removed when the socket is closed.
  - We don’t need to create a file-system pathname for the socket. This may be
useful in a chroot environment, or if we don’t have write access to a file system
* To create an abstract binding, we specify the first byte of the sun_path field as a null
byte (`\0`).
* This distinguishes abstract socket names from conventional UNIX
domain socket pathnames, which consist of a string of one or more nonnull bytes
terminated by a null byte.
* The remaining bytes of the `sun_path` field then define the
abstract name for the socket. These bytes are interpreted in their entirety, rather
than as a null-terminated string.

### Socket Design
* Iterative and Concurrent Servers
* **Iterative:** The server handles one client at a time, processing that client’s
request(s) completely, before proceeding to the next client.
* **Concurrent:** The server is designed to handle multiple clients simultaneously.
* Iterative servers are usually suitable only when client requests can be handled
quickly, since each client must wait until all of the preceding clients have been serviced.
* **A typical scenario for employing an iterative server is where the client and
server exchange a single request and response** :revolving_hearts::cherry_blossom:

* Concurrent servers are suitable when a significant amount of processing time
is required to handle each request, or where the client and server engage in an
extended conversation, passing messages back and forth.
* The traditional (and simplest) method of designing a concurrent server:
**creating a new child process for each new client** :cupid:
* Each server child performs all
tasks necessary to service a single client and then terminates.
* Since each of these processes can operate independently, multiple clients can be handled simultaneously.\
* **The principal task of the main server process (the parent) is to create a
new child process for each new client.** _(A variation on this approach is to create a new
thread for each client_.)
