# OS assignment 2: Basic Forks and C Style Development

## Description
Small C programs from Lab 5 that show how `fork()` creates processes, what the
linker does, and what the loader does. The explanations are in `answers.txt`.

## Files
- `process.c`: fork() example (Exercise 1)
- `file1.c`, `file2.c`: two files linked together (Exercise 5, the linker)
- `simple_program.c`: simple program inspected with `ldd` (Exercise 6, the loader)
- `Makefile`: compiles and runs everything
- `answers.txt`: my answers and explanations
- `screenshots/`: screenshots of compiling and running the code

## Requirements
Linux with `gcc` and `make`:
```sh
sudo apt install gcc make
```

## Usage
```sh
git clone https://github.com/habibaaaahmed/OS-assignment2
make          # compile all programs
make run      # run all programs and ldd
make clean    # delete the compiled files
```

## License
Distributed under the MIT License. See `LICENSE`.

## Author
Habiba Radwan
