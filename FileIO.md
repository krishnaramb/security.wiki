### File I/O
* **Before a file can be read from or written to, it must be opened** :punch::punch:
* **The kernel maintains a per-process list of open files, called the _file table_**
* **This table is indexed via nonnegative integers known as file descriptors (often abbreviated _fds_)** :revolving_hearts::cupid::cherry_blossom:
* **Each entry in the list contains information about an open file, including a pointer to an in-memory copy of the file’s backing inode and associated metadata, such as the file position and access modes**
* Both user space and kernel space use file descriptors as unique cookies:
* **Opening a file returns a file descriptor, while subsequent operations (reading, writing, and so on) take the file
descriptor as their primary argument** :punch::punch:
* **File descriptors are represented by the C `int` type** :heartbeat::heartpulse::hibiscus:
* Each Linux process has a maximum number of files that it may open
* **File descriptors start at `0` and go up to one less than this maximum value** :fire:
* **Because negative values are not legal file descriptors, `−1` is often used to
indicate an error from a function that would otherwise return a valid file descriptor** :revolving_hearts:
* **Unless the process explicitly closes them, every process by convention has at least three
file descriptors open: 0, 1, and 2** :cherry_blossom::herb::four_leaf_clover::cherry_blossom:
* **File descriptor `0` is _standard in (stdin)_, file descriptor
`1` is _standard out (stdout)_, and file descriptor `2` is _standard error (stderr)_** :punch::fire::punch:
* Instead of referencing these integers directly,  **the C library provides the preprocessor defines
STDIN_FILENO, STDOUT_FILENO, and STDERR_FILENO, respectively for 0, 1 and 2** :revolving_hearts:
* **Normally, `stdin` is connected to the terminal’s input device (usually the user’s keyboard) and `stdout` and `stderr` are connected to the terminal’s display**
* _Users can redirect these standard file
descriptors and even pipe the output of one program into the input of another_
* File descriptors can reference more than just regular files
* Indeed, file descriptors are
used for accessing device files and pipes, directories and futexes, FIFOs and sockets—
**_following the everything-is-a-file philosophy_**, just about anything you can read or write
is accessible via a file descriptor
* **By default, a child process receives a copy of its parent’s file table** :boom::fire::punch:
* **The list of open files and their access modes, current file positions, and other metadata are the same, _but a
change in one process—say, the child closing a file—does not affect the other process’s
file table_** :rose::herb:
