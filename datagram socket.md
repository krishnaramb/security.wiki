### Datagram Sockets
* The operation of datagram sockets can be explained by analogy with the **postal system:**
* The `socket()` system call is the equivalent of setting up a mailbox.
* **In order to allow another application to send it datagrams (letters), an application
uses `bind()` to bind its socket to a well-known address** :hibiscus:
* Typically, **a server binds its socket to a well-known address**, and **a client initiates communication
by sending a datagram to that address**. :punch:
* **To send a datagram, an application calls `sendto()`, which takes as one of its arguments
the address of the socket to which the datagram is to be sent.** This is
analogous to putting the recipient’s address on a letter and posting it.
* **In order to receive a datagram, an application calls `recvfrom()`, which may block
if no datagram has yet arrived.** :cherry_blossom: :two_hearts: :hibiscus:
* **Because `recvfrom()` allows us to obtain the address of the sender, we can send a reply if desired.**  :revolving_hearts:
*  ![pointer](images/datagram_socket.PNG)

### Exchanging Datagrams: recvfrom() and sendto()
```c
#include <sys/socket.h>

ssize_t recvfrom(int sockfd, void *buffer, size_t length, int flags,
struct sockaddr *src_addr, socklen_t *addrlen);

//Returns number of bytes received, 0 on EOF, or –1 on error

ssize_t sendto(int sockfd, const void *buffer, size_t length, int flags,
const struct sockaddr *dest_addr, socklen_t addrlen);

//Returns number of bytes sent, or –1 on error
```
* The return value and the first three arguments to these system calls(`recvfrom` and `sendto`) are the same as
for `read()` and `write()`.
* The fourth argument, flags, is a bit mask controlling socket-specific I/O features(more on recv() and send() system calls)
* The `src_addr` and `addrlen` arguments are used to obtain or specify the address of
the peer socket with which we are communicating
* **For `recvfrom()`, the `src_addr` and `addrlen` arguments return the address of the
remote socket used to send the datagram** :revolving_hearts:
* (These arguments are analogous to the `addr`
and `addrlen` arguments of `accept()`, which return the address of a connecting peer
socket)
* **The `src_addr` argument is a pointer to an address structure appropriate to
the communication domain.**
* **As with `accept()`, `addrlen` is a value-result argument**
* Prior to the call, `addrlen` should be initialized to the size of the structure pointed to by
`src_addr`; upon return, **it contains the number of bytes actually written to this structure** ::heartpulse:
* **If we are not interested in the address of the sender, then we specify both
`src_addr` and `addrlen` as `NULL`.**. _In this case, `recvfrom()` is equivalent to using `recv()` to
receive a datagram_
* **We can also use `read()` to read a datagram, which is equivalent
to using `recv()` with a flags argument of `0`.** :hibiscus::four_leaf_clover::herb::cherry_blossom:
* **Regardless of the value specified for `length`, `recvfrom()` retrieves exactly one message
from a datagram socket.** _If the size of that message exceeds length bytes, the
message is silently truncated to length bytes_.
* For `sendto()`, the `dest_addr` and `addrlen` arguments specify the socket to which the
datagram is to be sent. These arguments are employed in the same manner as the
corresponding arguments to `connect()`.
