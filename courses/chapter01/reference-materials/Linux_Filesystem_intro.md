# Linux File Systems from a Programming Perspective

## I. Introduction

The Linux file system is one of the core components of the Linux operating system. It provides users and applications with a unified file access interface, shielding them from differences among underlying storage devices. From a programming perspective, understanding the structure and principles of Linux file systems is essential for developing efficient and reliable file-handling programs.

## Introduction to the POSIX Interface

**POSIX** (Portable Operating System Interface) defines a set of standard interfaces for file operations in Linux, providing applications with a unified method of accessing files. The following are some commonly used POSIX interfaces.

### 1. The open() Interface

The open() function opens a file. Its function prototype is:

```c
int open(const char *pathname, int flags, mode_t mode);
```

- `pathname: File path.
- `flags: File-opening flags, such as `O_RDONLY (read-only), `O_WRONLY (write-only), and `O_RDWR (read/write).
- `mode: Permissions when creating a new file (optional). **This parameter specifies file permissions and takes effect when a new file is created. For existing files, the mode parameter is generally ignored, although some systems may use it for permission checks.**

### 2. The close() Interface

The close() function closes an open file. Its function prototype is:

```c
int close(int fd);
```

- `fd: File descriptor.

### 3. The read() Interface

The read() function reads data from a file. Its function prototype is:

```c
ssize_t read(int fd, void *buf, size_t count);
```

- `fd: File descriptor.
- `buf: Buffer for the data being read.
- `count: Number of bytes to read.

### 4. The write() Interface

The write() function writes data to a file. Its function prototype is:

```c
ssize_t write(int fd, const void *buf, size_t count);
```

- `fd: File descriptor.
- `buf: Buffer containing the data to be written.
- `count: Number of bytes to write.

## III. Linux File Programming Example

The following simple file read/write example demonstrates how to perform file operations using POSIX interfaces:

```c
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
    int fd;
    char *filename = "example.txt";
    char buf[128];

    // Open the file
    fd = open(filename, O_RDWR | O_CREAT, 0644);
    if (fd < 0) {
        perror("Failed to open file");
        exit(EXIT_FAILURE);
    }

    // Write data
    const char *data = "Hello, Linux file system!";
    ssize_t written = write(fd, data, strlen(data));
    if (written < 0) {
        perror("Failed to write to file");
        close(fd);
        exit(EXIT_FAILURE);
    }

    // Read data
    ssize_t read_bytes = read(fd, buf, sizeof(buf));
    if (read_bytes < 0) {
        perror("Failed to read from file");
        close(fd);
        exit(EXIT_FAILURE);
    }

    buf[read_bytes] = '\0';
    printf("Read from file: %s\n", buf);

    // Close the file
    close(fd);
    return 0;
}
```

## IV. Introduction to the File I/O Stack

The Linux file I/O stack has a layered structure extending from user space through kernel space to hardware devices. It mainly comprises the following layers.

### 1. LibC Layer

LibC is the standard C library in user space. It is part of the GNU C Library, encapsulating POSIX interfaces and providing applications with convenient file-operation functions. For example, fopen(), fread(), and fwrite() are functions provided by LibC.

### 2. POSIX Interface Layer

The POSIX interface layer defines standard file-operation interfaces, such as open(), close(), read(), and write(). These interfaces act as a bridge between user space and kernel space.

### 3. VFS (Virtual File System) Layer

VFS is an abstraction layer in the Linux kernel that provides a unified interface for specific file systems, such as ext4 and XFS.

### 4. Concrete File System Layer (XFS)

XFS is a high-performance **block-based** file system.

### 5. Block Device Layer

The block device layer interacts with storage devices such as disks to perform file data reads and writes. It uses block device drivers to manage disk devices.

## V. Principles of VFS, XFS, and Disks

### 1. VFS Data Structures

![VFS](images/task-files-file-dentry-inode.png)

VFS uses the following key data structures to manage file systems:

- **Superblock (super_block)**: Stores file system metadata, such as file system type, block size, and number of blocks. **The superblock is the metadata storage point for the entire file system. It contains global information such as its type and size and is the core configuration structure of the file system.**
- **Index node (inode)**: Stores file metadata, such as file size, permissions, and creation time. **An inode has a one-to-one correspondence with a file; each file has a unique inode that stores metadata such as file size, permissions, and access time.**
- **Directory entry (dentry)**: Stores the mapping between file names and inodes.
- **File object (file)**: Represents an open file and serves as the interface through which a process interacts with the file.

#### Relationships

- **Superblock (super_block)**:
  - The superblock is the metadata storage point for the entire file system and contains global information such as its type and size. Through the superblock, VFS can identify and manage different file systems.

- **Index node (inode)**:
  - An inode has a one-to-one correspondence with a file, and each file has a unique inode. The inode stores file metadata, such as size, permissions, and access time. It is an abstract representation of a file within the file system and does not contain the file name.

- **Directory entry (dentry)**:
  - A dentry connects a file name to its inode. It exists within a directory and contains the file name and a pointer to the file's inode. This mapping enables users to access files by name, while the file system manages the actual file data and metadata through inodes.

- **File object (file)**:
  - A file object represents an open file and is the interface through which a process interacts with the file. The file object contains information such as the current read/write position and file flags, and establishes a connection to a file in the file system through its dentry and inode.

### 2. XFS Principles

![XFS](images/project06-layout.png)

XFS is a high-performance file system with the following characteristics:

- **Journaling mechanism**: XFS uses a journal to record file system metadata operations and ensure file system integrity.
- **Metadata management**: XFS uses bitmaps to manage file system metadata, including inode bitmaps and block bitmaps.
- **Data layout**: XFS organizes data using block groups, each containing a certain number of blocks. **Block groups can be managed independently and contain data, metadata, and journal information to improve data storage and access efficiency.**

### XFS On-Disk Layout

The on-disk layout of the XFS file system typically comprises the following components:

1. **Superblock**
   - Located at a fixed position on disk (usually block 0), it contains file system metadata such as the file system version, UUID, block size, and journal information. It is the core structure of the XFS file system and records its overall state and configuration.

   ```c
   struct xfs_super_block {
       __be32 sb_magicnum;       /* Magic number identifying the file system */
       __be32 sb_blocksize;      /* File system block size */
       __be64 sb_dblocks;        /* Total number of blocks in the file system */
       __be64 sb_rblocks;        /* Number of reserved blocks */
       __be64 sb_rextents;       /* Total number of extents in reserved space */
       __u8 sb_uuid[16];         /* File system UUID */
       __be32 sb_logstart;       /* Starting block number of the journal area */
       /* Other fields */
   };
   ```

2. **Log Area**
   - Records file system metadata operations to ensure file system integrity. The journal is typically located in a specific region of the disk and may be internal (within the file system) or external (on a separate device).

3. **Variable-Length Data Area (AGF and AGFL)**
   - The Allocation Group Free and Freelist structures manage file system space allocation. They contain free-space information for each allocation group, helping the file system allocate and reclaim space efficiently.

4. **B+ Tree Index Area**
   - The B+ tree index area enables rapid lookup and management of data in the file system. XFS uses B+ trees to store file metadata, such as inodes and directory entries, improving data access efficiency.

5. **User Data Area**
   - This is the largest area in the file system and stores user data. It is divided into multiple allocation groups, each containing multiple block groups. Each block group can be managed independently, including the storage of data, metadata, and journal information.

### 3. Disk Principles

A disk is a block device that uses blocks as its fundamental storage units. Its physical structure consists of platters, heads, tracks, and sectors. Disk addressing methods include CHS (Cylinder-Head-Sector) addressing and LBA (Logical Block Address) addressing.

## VI. Read and Write Workflows in the I/O Stack

### 1. Read Operation Workflow

1. **User space initiates a read request**: The application calls read() to request data from a file.
2. **LibC processing**: The LibC library initially wraps and processes the read() request, including parameter checking and buffer management.
3. **Enter the kernel POSIX interface layer**: After entering the kernel, the POSIX interface layer passes the request to the VFS layer.
4. **VFS resolution and forwarding**: Using file system mount-point information, the VFS layer identifies the specific file system type to which the target file belongs (such as XFS).
5. **The concrete file system processes the read request**: Based on the requested file offset and size, XFS reads the corresponding data blocks from disk and passes the data to the VFS layer through its buffer management mechanism. **The file system may use caching (such as the page cache) to improve read performance.**
6. **VFS returns the data**: The VFS layer returns data to the POSIX interface layer, which then returns it to the LibC library in user space.
7. **LibC returns the data**: The LibC library returns the retrieved data to the application, completing the read operation.

### 2. Write Operation Workflow

1. **User space initiates a write request**: The application calls write() to write data to a file.
2. **LibC processing**: The LibC library initially wraps and processes the write() request, including parameter checking and buffer management.
3. **Enter the kernel POSIX interface layer**: After entering the kernel, the POSIX interface layer passes the request to the VFS layer.
4. **VFS resolution and forwarding**: Using file system mount-point information, the VFS layer identifies the specific file system type to which the target file belongs (such as XFS).
5. **The concrete file system processes the write request**: XFS receives the write request, writes the data to a buffer, and synchronizes it to disk as needed. **The file system may use caching (such as the page cache) to improve write performance.**
6. **VFS completes processing and returns the write result**: The VFS layer returns the write result to the POSIX interface layer, which then returns it to the LibC library in user space.
7. **LibC returns the result**: The LibC library returns the write result to the application, completing the write operation.

## VII. Linux Storage I/O Stack

![Linux Storage IO Stack](images/Linux-storage-stack-diagram%20v6.9.svg)
