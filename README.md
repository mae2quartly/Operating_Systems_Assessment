# Operating Systems - Advanced Systems Programming

Repo Structure - 

- worksheet0/
    - files for worksheet 0
    - C pointers and tic-tac-toe
- worksheet1/
    - files for worksheet 1
    - 32 bit x86 NASM assembly
- worksheet2/
    - files for worksheet 2
    - bare-metal kernel, drivers, myos> shell, GRUB ISO
- screenshots/
    - screenshots for README

This is an individual submission developed remotely on csctcloud.uwe.ac.uk within VS Code. I used AI tools only as a learning aid during the process, not to replace my own understanding. 

# Worksheet 0 

## Task 1 (task1.c)
During Task 1 (pointers and file I/O), I used multiple tools to help write my code. These included pointer dereferencing, array traversal, null-safe array comparison, file summation and 2D array printing.
  - Pointer dereferencing - Declaring 'int *ptr_to_n = &n' for example, modifies n directly in memory rather than modifying a local copy. I used this for practice for passing buffer pointers into kernel drivers later.
  - Array traversal - Using '*(ptr + i)' to traverse {10, 30, 2000}. This was used to demonstrate how C scales pointer increments by sizeof(int) (4 bytes) across contiguous memory.
  - Null-safe array comparison - Checking 'if (a == NULL || b == NULL) return 0;' before comparing length elements to prevent undefined dereferencing/segmentation faults when invalid pointers have been passed and to enforce length bounds, as raw C pointers carry no metadata for array size.
  - File summation (foo.txt) - Using 'fopen(..., "r")' and 'fscanf' to sum data. OS file-stream abstractions such as FILE* in the Linux kernel.
  - 2D array printing - Indexing a flat pointer by '*(arr + row * width + col)' as hardware RAM is one-dimensional; therefore calculating linear offsets from (x, y) coordinates is identical to how 'fb_move(x,y)' maps column and row onto the text buffer.

## Task 2 (tictactoe)

