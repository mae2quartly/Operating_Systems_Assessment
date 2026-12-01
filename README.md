# Operating Systems - Advanced Systems Programming

## Build and Run Commands 
- Worksheet 0 -
  - cd ~/operating_systems_y2/worksheet0
  - gcc -Wall -Wextra task1.c -o task1 && ./task1
  - ./tictactoe
- Worksheet 1 -
  - cd ~/operating_systems_y2/worksheet1
  - make clean && make task1 task1_2 task2_1 task2_2 task2_3
  - ./task1
  - ./task1_2
  - ./task2_1
  - ./task2_2
  - ./task2_3
  - make clean
- Worksheet 2 -
  - cd ~/operating_systems_y2/worksheet_2
  - make clean && make run
  - (open 2nd terminal)
    - telnet localhost 45454
    - (inside qemu) quit
  - make clean 

## Repo Structure - 

- worksheet0/
    - files for worksheet 0
    - C pointers and tic-tac-toe
- worksheet1/
    - files for worksheet 1
    - 32 bit x86 NASM assembly
- worksheet_2/
    - files for worksheet 2
    - bare-metal kernel, drivers, myos> shell, GRUB ISO
- screenshots/
    - screenshots for README

This is an individual submission developed remotely on csctcloud.uwe.ac.uk within VS Code. I used AI tools only as a learning aid during the process, not to replace my own understanding. 

# Worksheet 0 

![Worksheet 0 Task 1 Output](screenshots/w0_task1.png)
Worksheet 0 - Task 1 Output
![Worksheet 0 Tic-Tac-Toe Running](screenshots/w0_tictactoe_1.png)
Worksheet 0 - Tic-Tac-Toe Running
![Worksheet 0 Tic-Tac-Toe Victory](screenshots/w0_tictactoe_2.png)
Worksheet 0 - Tic-Tac-Toe Victory
![Worksheet 0 Testing](screenshots/w0_edge_cases.png)
Worksheet 0 - Testing
In this test, I started by intentionally entering out-of-bounds numbers which were not allocated to a square on the board. The program rejects this and asks for another input that is within the bounds set. The player who entered the invalid number is not skipped, and the board is preserved for the next move. 

## Task 1 (task1.c)
During Task 1 (pointers and file I/O), I used multiple tools to help write my code. These included pointer dereferencing, array traversal, null-safe array comparison, file summation and 2D array printing.

  - Pointer dereferencing - Declaring `int *ptr_to_n = &n` for example, modifies n directly in memory rather than modifying a local copy. I used this for practice for passing buffer pointers into kernel drivers later.
  - Array traversal - Using `*(ptr + i)` to traverse {10, 30, 2000}. This was used to demonstrate how C scales pointer increments by sizeof(int) (4 bytes) across contiguous memory.
  - Null-safe array comparison - Checking `if (a == NULL || b == NULL) return 0;` before comparing length elements to prevent undefined dereferencing/segmentation faults when invalid pointers have been passed and to enforce length bounds, as raw C pointers carry no metadata for array size.
  - File summation (foo.txt) - Using `fopen(..., "r")` and `fscanf` to sum data. OS file-stream abstractions such as FILE* in the C standard library.
  - 2D array printing - Indexing a flat pointer by `*(arr + row * width + col)` as hardware RAM is one-dimensional; therefore calculating linear offsets from (x, y) coordinates is identical to how `fb_move(x,y)` maps column and row onto the text buffer.

## Task 2 (tictactoe)
During task 2, I used two more important tools to write my code. Including multi-file structure implementation and passing board state by pointer. 

  - Multi-file structure - Separating function prototypes in headers from implementation in C files. This use of encapsulation separates internal logic and prevents duplicate symbol definitions during linking and establishes my driver forward naming pattern. 
  - Passing the state of the game board by pointer - Passing the board pointer into display, validation and win-check functions. This avoids copying the entire board structure on the call stack every time a move has been made and the board needs to be checked, and keeps the game state synchronised across modules

# Worksheet 1

![Worksheet 1 Task 1 output](screenshots/w1_task1.png)
Worksheet 1 - Task 1 output 
![Worksheet 1 Task 2_1 output](screenshots/w1_task2_1.png)
Worksheet 1 - Task 2_1 output 
![Worksheet 1 Task 2_2 output](screenshots/w1_task2_2.png)
Worksheet 1 - Task 2_2 output 
![Worksheet 1 Task 2_3 output](screenshots/w1_task2_3.png)
Worksheet 1 - Task 2_3 output
![Worksheet 1 Testing](screenshots/w1_boundary_tests.png)
Worksheet 1 - Testing
To verify the conditional jump logic in task2_1 and task2_3, I tested values right on the boundaries for task2_1 and values outside the boundaries and values that were inverted for task2_3. Invalid numbers trigger an error message without entering a loop or reading past the allocated .bss array. 

## Task 1 - Calling Assembler from C
A few of the key coding methods I have trialled and used in Task 1 (task1.asm, task1_2.asm, driver.c, asm_io.asm) are as follows. 

  - cdecl calling convention - declaring `int _attribute_((cdecl)) asm_main(void);` in driver.c to ensure C and NASM agree on the stack frame layout, order of parameters, register preservation (ebx, esi, edi, ebp) and returning the exit status in eax. 
  - 32-bit target flags - explicitly assembling and linking 32-bit objects on a 64 bit host (csctcloud). This is used because protected-mode x86 kernels use 32 bit registers; therefore, both C and assembly object files must share the elf_i386 ABI, or they will not link quickly. 
  - global memory and asm_io macros - These are used by storing operands in .data/.bss and calling `print_int/read_int` ; this exposes how high-level variables map directly to labelled memory addresses and how CPU registers act as bridges between memory and input/output routines. 

## Task 2 - Conditionals and Loops
Coding methods used in (task2_1.asm, task2_2.asm, task2_3.asm). 

  - input validation (task2_1) - using cmp with conditional jumps such as jle and jge to enforce `50 < count < 100`. Assembly doesn't have if/else blocks, and therefore combining cmp with conditional jumps is used to prevent runaway loops or invalid iteration counts. 
  - scaled indexed addressing (task2_2) - Using `[array + ebx*4]` to populate an array with 1...100 and sum to 5050. Multiplying the index register by 4 (size of an integer) directly accounts for 32 bit integer width without any extra arithmetic instructions.
  - range validation and partial sum (task2_3) - Validating `1 <= start <= end <= 100` before summing a user-specified part of the range. This prevents out-of-bounds memory reads past the allocated .bss buffer, which is a critical defensive habit in low-level code without runtime bounds checking.

## Task 3 - Build Automation
A coding method trialled and used within my first Makefile.

  - pattern rules (.o and .asm) - I used declarative dependency rules. I used these because compiling and linking multiple assembly and C modules manually is error-prone. `make` checks file modification timestamps so only the changed source files are recompiled, while `clean` guarantees fresh builds by deleting all stale compiled .o files. 

# Worksheet 2 Part 1 

![Worksheet 2 Boot and Framebuffer](screenshots/w2_boot_prompt.png)
Worksheet 2 - Boot and Framebuffer 

## Task 1 - Multiboot Kernel, Linker Script and GRUB ISO
Methods used within loader.asm, link.ld and menu.lst. 

  - multiboot header constants - Used when embedding `MAGIC_NUMBER = 0x1BADB002`, `FLAGS = 0x0` and `CHECKSUM = -MAGIC_NUMBER` in .text. GRUB scans the first 8 KB of the binary for a 4-byte-aligned header where magic + flags + checksum == 0 to confirm that the image is a valid bootable kernel rather than arbitrary data.
  - QEMU CPU trace - booting os.iso with -d cpu -D logQ.txt to verify EAX=CAFEBABE. Before a display driver exists, inspecting QEMU's register dump is the only deterministic proof that GRUB loaded the ELF sections correctly and transferred execution to the loader.

## Task 2 - Transitioning to Freestanding C 
Methods used within loader.asm and kmain.c files. 

  - freestanding compiler flags - compiling with `-nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs`. Standard library headers and stack-canary runtime hooks depend on an underlying operating system; when they are disabled, it ensures the kernel is completely self-contained.
  - kernel stack initialisation - allocating `KERNEL_STACK_SIZE` (size of 4096 bytes in memory) and setting `mov esp, kernel_stack + KERNEL_STACK_SIZE`. C functions rely on esp and ebp for local variables, arguments and return addresses because x86 stacks grow downward towards lower addresses; esp must be at the top of the reserved buffer for the stack.

## Task 3 - VGA Text-Mode Framebuffer Driver
Methods used within io.s and frame_buffer.c. 

  - memory-mapped input/output - writing 16-bit entries `(bg << 12) | (fg << 8) | ascii` directly to 0x000B8000. The controller continuously reads this physical address range to refresh the screen. This allows for 0-overhead text rendering via standard pointer writes. 
  - port-mapped input/output - sending commands 14 (high) and 15 (low) to a port and cursor position `y * 80 + x` to another port via outb. This is used because the blinking hardware cursor is controlled by internal VGA registers rather than RAM, which requires dedicated port instructions.
  - 2D API and scrolling - tracking cursor_x, cursor_y, wrapping at column 80, scrolling rows up at 25 and erasing characters when the backspace has been clicked. This abstracts raw linear memory offsets into a clean 2D terminal interface that higher-level shell code can use without worrying about screen boundaries.

# Worksheet 2 Part 2 

![Worksheet 2 Shell Commands](screenshots/w2_shell_commands.png)
Worksheet 2 - Shell Commands 
![Worksheet 2 Clear Command](screenshots/w2_clear.png)
Worksheet 2 - Clear Command
![Worksheet 2 Test and Error Handling](screenshots/w2_test_and_error.png)
Worksheet 2 - Testing
Running test verifies that user input is echoed cleanly onto the VGA framebuffer exactly. Entering an unrecognised command after this confirms that the string-matching helpers fall through safely to an error message rather than crashing the kernel over a simple input. 

## Task 1 - PIC Remapping, IDT and Keyboard Handler 
Methods used within pic.c, interrupts.c, interrupt_asm.s, keyboard.c. 

  - remapping the PIC - moves the hardware interrupt numbers to 32-39, placing the keyboard at 33. Vectors from 0 - 31 are already reserved by the CPU for hardware errors. Therefore, without remapping, pressing a key would clash with a CPU error.
  - masking unused IRQs and setting IDT size - masks every hardware interrupt except IRQ1 and sets `idt.size = sizeof(idt_descriptors) - 1`. Leaving the timer IRQ0 unmasked without a handler would cause the OS to crash and reboot, and `size - 1` is required by the x86 lidt instruction.
  - saving registers and sending EOI - saves all the CPU registers, runs the C code, restores all registers to their previous state and sends 0x20 to port 0x20. Interrupts pause code at random moments; saving the registers prevents data corruption, and sending an EOI signal tells the PIC it may read the next keypress.
  - reading scan codes - checks the status port, reads key codes from a port. Used as keyboards send hardware scan codes for presses and releases rather than ASCII letters. Ignoring releases prevents double letters.

## Task 2 - Circular Input Buffer 
Method used with getc() and readline() functions. 

  - volatile circular buffer - uses a 256-byte volatile array with write_index and read_index, wrapping around at 256. Marking them volatile stops the compiler from caching old values in registers and wrapping around lets us reuse fixed memory without malloc().
  - putting the CPU to sleep - running hlt inside getc() while waiting for read_index != write_index as an empty while loop wastes 100% of CPU in QEMU. hlt pauses the CPU cleanly until the next keyboard interrupt wakes it up.
  - safe line reading - eachoes typed charecters until '\n', blocks `fb_backspace() when count == 0`, stops at `max_len - 1`, and ends the string with '\0'. This stops users from deleting the myos> prompt and stops buffer overflow on long inputs, and ensures C string functions know where the text ends.

## Task 3 - Interactive Command Shell 
Custom string helpers - 
Compares string characters between 2 different strings character-by-character instead of using <string.h>. Standard libraries are disabled already under -nostdlib, so custom helpers let the shell safely carry out os instructions. 

## References
- Carter, P. (2019) *PC Assembly Language*. Available via UWE Blackboard.
- Helin, E. and Renberg, A. (2015) *The Little Book about OS Development*. Available via UWE Blackboard.
- OSDev Wiki (2026) *8259 PIC / PS/2 Keyboard / Interrupt Descriptor Table*. Available at: https://wiki.osdev.org/
