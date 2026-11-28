# OS Lab 5 - Process Management, Linker & Loader

Course: CSE233 - Operating Systems, Alamein International University

## Description
C programs and shell exercises that demonstrate process creation with `fork()`,
starting/stopping/pausing processes, and the roles of the linker and the loader.

## Contents
| File | Purpose |
|------|---------|
| `process_creation.c` | Exercise 1: creating a process with `fork()` |
| `file1.c`, `file2.c` | Exercise 5: two source files joined by the linker |
| `simple_program.c` | Exercise 6: inspecting dynamic libraries with `ldd` |
| `Makefile` | Builds and runs everything |
| `answers.txt` | Written explanations (code, Linker, Loader) |
| `LICENSE` | MIT License |

## Requirements
- Linux (Ubuntu recommended)
- GCC and make: `sudo apt install gcc make`

## Build
```bash
make
```

## Usage
```bash
make run      # build and run all programs
make clean    # remove binaries
```

## Expected Output
```
This is the parent process. PID: 1234
This is the child process. PID: 1235
Hello from file1!
This is a simple program.
```

## License
Distributed under the MIT License. See `LICENSE` for more information.
