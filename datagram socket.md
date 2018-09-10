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
