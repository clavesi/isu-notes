---
tags:
  - Notes
  - CS3520
---
# Files and Directories (Chapter 39)
File system provide __persistent storage__. Users have expectation that persistent data is kept intact despite potential system crashes or power outages. Users also want to be able to organize, search, and secure data.  What is the file system API?

__File__—an array of bytes given an identifier (__inode number__ in Unix/Linux)
__Directory__—a list of (user-readable name, inode number) pairs that is also given an inode
![[filesanddirectories.png]]

A director points to files or other directories resulting in a __directory tree__. The head of the tree is the __root director__ (denoted as `/`). This same separator is used to name subsequent directories. We can name a file by its __absolute path__ starting at root, for example: `/bar/foo/bar.txt`.
![[directorytree.png]]
## POSIX File System API
### Creating File
```c
int fd = open("foo", O_CREAT|O_RDWR|O_TRUNC, S_IRUSR|S_IWUSR);
```
Open system call takes a file name and options. The file will be opened in the __current working directory__.
Options:
- `O_CREAT`—create the file if it's doesn't exist
- `O_RDWR`—allow read/write from/to the file
- `O_TRUNC`—zero out the contents of the file
- `S_IRUSR`—user (caller) has read permission
- `S_IWUSR`—user (caller) has write permission
Returns a __file descriptor__—an identifier the process uses to reference a resource when making system calls. Think of file descriptors as pointers to an object that stores information about an open file.
### Open File Descriptors
Information about opened files are stored in the Process Control Block (PCB).
In xv6, the file descriptor is used as an index to an array of open files, the array is stored in the process structure (i.e. PCB).
```c
struct proc {
	// ...
	struct file *ofile[NOFILE]; // Open files
	// ...
}
```
### File Read and Write
```c
ssize_t read(int fd, void *buf, size_t count);
```
Attempts to read up to `count` bytes from file descriptor `fd` into the buffer starting at `buf`.
```c
ssize_t write(int fd, const void *buf, size_t count);
```
Writes up to `count` bytes from the buffer starting at `buf` to the file referred to by the file descriptor `fd`. The write is promised to happen but may not right now.
```c
int fsync(int fd);
```
Transfers (flushes) all modified data of the file referred to by the file descriptor `fd` to the disk device so that all changed information can be retrieved even if the system crashes or is rebooted. `0` is returned on success.
### Close File Descriptor
```c
int close(int fd);
```
Close a file descriptor so that it no longer refers to any file and may be reused.
## Tracing SYstem Calls of Example Program
```bash
> strace cat foo
...
open("foo", O_RDONLY|O_LARGEFILE)     = 3
read(3, "hello\n", 4096)              = 6
write(1, "hello\n", 6)                = 6
hello
read(3, "", 4096)                     = 0
close(3)                              = 0
...
>
```
## Sequential vs Random Read/Writing
By default, the first read/write begins at byte 0 of the file. Every read/write after that starts at the next byte following the previous read/write.
Change the location of the next read/write with `lseek`
```c
off_t lseek(int fd, off_t offset, int whence);
```
`whence` describes how to apply the offset
- If `whence` is `SEEK_SET`, the offset is set to offset bytes
- If `whence` is `SEEK_CUR`,  the offset is set to its current location plus offset bytes
- If `whence` is `SEEK_END`, the offset is set to the size of the file plus offset bytes

Support for random access is in the file struct
```c
struct proc {
	// ...
	struct file *ofile[NOFILE]; // Open files
	// ...
}

struct file {
	int ref;
	char readable;
	char writable;
	struct inode *ip;
	uint off; // Offset for next read/write
}
```

File sequential access

| System calls                 | Return code | Current offset |
| ---------------------------- | ----------- | -------------- |
| `fd=open("file", O_RDONLY);` | 3           | 0              |
| `read(fd, buffer, 100);`     | 100         | 100            |
| `read(fd, buffer, 100);`     | 100         | 200            |
| `read(fd, buffer, 100);`     | 100         | 300            |
| `read(fd, buffer, 100);`     | 0           | 300            |
| `close(fd);`                 | 0           | ...            |

File sequential access with 2 file descriptors

| System calls                  | Return code | `OFT[10].CO` | `OFT[11].CO` |
| ----------------------------- | ----------- | ------------ | ------------ |
| `fd1=open("file", O_RDONLY);` | 3           | 0            | ...          |
| `fd2=open("file", O_RDONLY);` | 4           | 0            | 0            |
| `read(fd1, buffer1, 100);`    | 100         | 100          | 0            |
| `read(fd2, buffer2, 100).`    | 100         | 100          | 100          |
| `close(fd1);`                 | 0           | ...          | 100          |
| `close(fd2);`                 | 0           | ...          | ...          |

File random access

| System calls                 | Return code | Current offset |
| ---------------------------- | ----------- | -------------- |
| `fd=open("file", O_RDONLY);` | 3           | 0              |
| `lseek(fd, 200, SEEK_SET);`  | 200         | 200            |
| `read(fd, buffer, 50);`      | 50          | 250            |
| `close(fd);`                 | 0           | ...            |
## Sync/Flush Writes
```c
int fd = open("foo", O_CREAT|O_WRONLY|O_TRUNC,S_IRUSR|W_IWUSR);
assert(fd > -1);
int rc = write(fd, buffer, size);
assert (rc == size);
rc = fsync(fd);
assert (rc == 0);
```
## Support for Concurrent Access
What if multiple processes access a file at the same time? Do we get a race condition?
- Each process has a list of pointers to open files in its PCB
- The kernel also keeps a list of all files open by processes
xv6 uses this list of open files to place a lock such that only one process can be accessing a file at one time
```c
struct {
	struct spinlock lock;
	struct file file[NFILE];
} ftable;
```
## Shared File Table Entries
A child inherits its parents open file descriptors from the fork
![[sharedfiletableentries.png]]
## Permission Bits and Access Control
Files are owned by a user and a group. Permissions for read, write, and execute are specified for the user, group, and all other users.
```bash
>ls -l foo.txt
-rw-r--r--  l  remzi  wheel      0       Aug 24 16:29  foo.txt
permissions    user   group  file_size   date modified
```
## Command Line
Useful Linux commands for files and directories
`mv`—rename a file
`rm`—remove a file
`mkdir``—make a directory
`ls`—list the contents of a directory
`rmdir`—removes a directory
`stat`—display file or file system status
## Hard Links vs Soft Links
__Hard link__ connects a filename to an inode
```bash
ln filename1 filename2
# make filename2 point to the same inode as filename 1
```
__Soft (symbolic) link__ gives an alias to a name
```bash
ln -s filename1 filename2
# make filename2 another name for filename 1
```