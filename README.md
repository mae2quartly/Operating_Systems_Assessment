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
During task 2, I used two more important tools to write my code. Including multi-file structure implementation and passing board state by pointer. 

  - Multi-file structure - Separating function prototypes in headers from implementation in C files. This use of encapsulation separates internal logic and prevents duplicate symbol definitions during linking and establishes my driver forward naming pattern. 
  - Passing the state of the game board by pointer - Passing the board pointer into display, validation and win-check functions. This avoids copying the entire board structure on the call stack every time a move has been made and the board needs to be checked, and keeps the game state synchronised across modules

# Worksheet 1

## Task 1 - Calling Assembler from C
A few of the key coding methods I have trialled and used in Task 1 (task1.asm, task1_2.asm, driver.c, asm_io.asm) are as follows. 

  - cdecl calling convention - declaring 'int _attribute_((cdecl)) asm_main(void);' in driver.c to ensure C and NASM agree on the stack frame layout, order of parameters, register preservation (ebx, esi, edi, ebp) and returning exit status in eax. 
  - 32-bit target flags - explicitly assembling and linking 32-bit objects on a 64 bit host (csctcloud). This is used because protected-mode x86 kernels use 32 bit registers; therefore, both C and assembly object files must share the elf_i386 ABI, or they will not link quickly. 
  - global memory and asm_io macros - These are used by storing operands in .data/.bss and calling print_int/read_int; this exposes how high-level variables map directly to labelled memory addresses and how CPU registers act as bridges between memory and input/output routines. 

## Task 2 - Conditionals and Loops
Coding methods used in (task2_1.asm, task2_2.asm, task2_3.asm). 

  - input validation (task2_1) - using cmp with conditional jumps such as jle and jge to enforce 50 < count < 100. Assembly doesn't have if/else blocks, and therefore combining cmp with conditional jumps is used to prevent runaway loops or invalid iteration counts. 
  - scaled indexed addressing (task2_2) - Using '[array + ebx*4]' to populate an array with 1...100 and sum to 5050. Multiplying the index register by 4 (size of an integer) directly accounts for 32 bit integer width without any extra arithmetic instructions.
  - range validation and partial sum (task2_3) - Validating '1 <= start <= end <= 100' before summing a user-specified part of the range. This prevents out-of-bounds memory reads past the allocated .bss buffer, which is a critical defensive habit in low-level code without runtime bounds checking.

## Task 3 - Build Automation
A coding method trialled and used within my first Makefile.

  - pattern rules (.o and .asm) - I used declarative dependency rules. These are used because compiling and linking multiple assembly and C modules manually is error-prone. 'Make' checks file modification timestamps so only the changed source files are recompiled, while 'clean' guarantees fresh builds by deleting all stale compiled .o files. 

# Worksheet 2 Part 1 

## Task 1 - Multiboot Kernel, Linker Script and GRUB ISO
Methods used within loader.asm, link.ld and menu.lst. 

  - multiboot header constants - Used when embedding 'MAGIC_NUMBER = 0x1BADB002', 'FLAGS = 0x0' and 'CHECKSUM = -MAGIC_NUMBER'. 
