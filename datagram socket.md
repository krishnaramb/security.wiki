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

### Using connect() with Datagram Sockets
* Even though datagram sockets are connectionless, **the `connect() `system call serves a
purpose when applied to datagram sockets**.
* **Calling `connect()` on a datagram socket
causes the kernel to record a particular address as this socket’s peer** :hibiscus::cupid:

### Datagram Sockets in the UNIX Domain
* when we described datagram socket as unreliable, we are referring to the case where datagram transferred over a network.
* **For UNIX domain sockets, datagram transmission is carried out within the kernel, and is reliable**- _All messages are delivered in order and unduplicated_.
### Datagram socket program examples
```c  
//sockets/ud_ucase.h
 //Header file used by ud_ucase_sv.c and ud_ucase_cl.c
#include <sys/un.h>
#include <sys/socket.h>
#include <ctype.h>
#include "tlpi_hdr.h"
#define BUF_SIZE 10           /* Maximum size of messages exchanged
                                between client to server */
#define SV_SOCK_PATH "/tmp/ud_ucase"
```

```c
//sockets/ud_ucase_sv.c
#include "ud_ucase.h"
int
main(int argc, char *argv[])
{
  struct sockaddr_un svaddr, claddr;
  int sfd, j;
  ssize_t numBytes;
  socklen_t len;
  char buf[BUF_SIZE];

  sfd = socket(AF_UNIX, SOCK_DGRAM, 0);           /* Create server socket */
  if (sfd == -1)
    errExit("socket");

  /* Construct well-known address and bind server socket to it */

  if (remove(SV_SOCK_PATH) == -1 && errno != ENOENT)
    errExit("remove-%s", SV_SOCK_PATH);

  memset(&svaddr, 0, sizeof(struct sockaddr_un));
  svaddr.sun_family = AF_UNIX;
  strncpy(svaddr.sun_path, SV_SOCK_PATH, sizeof(svaddr.sun_path) - 1);

  if (bind(sfd, (struct sockaddr *) &svaddr, sizeof(struct sockaddr_un)) == -1)
    errExit("bind");

  /* Receive messages, convert to uppercase, and return to client */

  for (;;) {
    len = sizeof(struct sockaddr_un);
    numBytes = recvfrom(sfd, buf, BUF_SIZE, 0,
                        (struct sockaddr *) &claddr, &len);
    if (numBytes == -1)
      errExit("recvfrom");

    printf("Server received %ld bytes from %s\n", (long) numBytes,
            claddr.sun_path);

    for (j = 0; j < numBytes; j++)
      buf[j] = toupper((unsigned char) buf[j]);

    if (sendto(sfd, buf, numBytes, 0, (struct sockaddr *) &claddr, len) !=
                numBytes)
      fatal("sendto");
  }
}
```

```c
//sockets/ud_ucase_cl.c
#include "ud_ucase.h"
int
main(int argc, char *argv[])
{
  struct sockaddr_un svaddr, claddr;
  int sfd, j;
  size_t msgLen;
  ssize_t numBytes;
  char resp[BUF_SIZE];

  if (argc < 2 || strcmp(argv[1], "--help") == 0)
    usageErr("%s msg...\n", argv[0]);

  /* Create client socket; bind to unique pathname (based on PID) */

  sfd = socket(AF_UNIX, SOCK_DGRAM, 0);

  if (sfd == -1)
    errExit("socket");

  memset(&claddr, 0, sizeof(struct sockaddr_un));
  claddr.sun_family = AF_UNIX;
  snprintf(claddr.sun_path, sizeof(claddr.sun_path),
            "/tmp/ud_ucase_cl.%ld", (long) getpid());

  if (bind(sfd, (struct sockaddr *) &claddr, sizeof(struct sockaddr_un)) == -1)
  errExit("bind");

  /* Construct address of server */

  memset(&svaddr, 0, sizeof(struct sockaddr_un));
  svaddr.sun_family = AF_UNIX;
  strncpy(svaddr.sun_path, SV_SOCK_PATH, sizeof(svaddr.sun_path) - 1);

  /* Send messages to server; echo responses on stdout */

  for (j = 1; j < argc; j++) {
    msgLen = strlen(argv[j]);         /* May be longer than BUF_SIZE */

    if (sendto(sfd, argv[j], msgLen, 0, (struct sockaddr *) &svaddr,
                sizeof(struct sockaddr_un)) != msgLen)
      fatal("sendto");

    numBytes = recvfrom(sfd, resp, BUF_SIZE, 0, NULL, NULL);

    if (numBytes == -1)
      errExit("recvfrom");

    printf("Response %d: %.*s\n", j, (int) numBytes, resp);
  }
  remove(claddr.sun_path); /* Remove client socket pathname */
  exit(EXIT_SUCCESS);
}
```
