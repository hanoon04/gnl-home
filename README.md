*This activity has been created as part of the 42 curriculum by hal-tawa.*

# get_next_line

## Description

The **get_next_line** project consists of implementing a function that reads and returns a single line from a file descriptor each time it is called.

The main objective of this project is to understand and properly use file descriptors, static variables, dynamic memory allocation, and buffered reading in C.  
The function must handle different buffer sizes and correctly manage memory while reading until a newline character (`\n`) or the end of file.

---

## Instructions

### Compilation

The project must be compiled using `cc` with the required flags:

```bash
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c
```
If BUFFER_SIZE is not defined in the source code, it must be defined at compilation time:
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c
```
## Execution

Example usage:
```bash
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int fd;
    char *line;

    fd = open("file.txt", O_RDONLY);
    while ((line = get_next_line(fd)))
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```
### Algorithm Explanation and Justification

The algorithm is based on buffered reading combined with a static remainder buffer.

## Algorithm Overview

A static variable is used to store leftover data between function calls.

The read() function reads BUFFER_SIZE bytes at a time from the file descriptor.

Read data is appended to the static buffer until a newline character is found or EOF is reached.

When a newline is found:

A line is extracted and returned.

The remaining characters after the newline are kept for the next call.

If EOF is reached and data remains, the remaining data is returned as the last line.

## Justification

Efficiency: Reading by chunks minimizes system calls.

Persistence: The static variable allows the function to keep state between calls.

Memory Safety: All allocated memory is freed when no longer needed.

Flexibility: The algorithm works correctly for any valid BUFFER_SIZE.

This approach satisfies the project constraints and reflects common practices used in real-world file processing.

### Resources
## References

read() system call manual
https://man7.org/linux/man-pages/man2/read.2.html

File descriptors in Unix systems
https://www.geeksforgeeks.org/file-descriptors-in-unix/

Static variables in C
https://www.geeksforgeeks.org/static-variables-in-c/

## AI Usage

AI was used for:

Concept clarification related to read(), static variables, and memory management.

Reviewing the algorithm explanation.

Improving documentation structure and clarity.

All coding, testing, and final decisions were performed manually.
