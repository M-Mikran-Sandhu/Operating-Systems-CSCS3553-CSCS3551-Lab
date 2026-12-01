# Linux Practice in VirtualBox

Practice list for Ubuntu in VirtualBox, starting from zero, then gcc and g++.

## Setup

- Ubuntu in VirtualBox, logged in, Terminal open.
- Check versions first:
  - `lsb_release -a`
  - `uname -a`
  - `gcc --version`
  - `g++ --version`
- If gcc and g++ are missing:
  - `sudo apt update`
  - `sudo apt install build-essential`

## 1. Terminal basics

- `pwd` — where am I?
- `ls` — list files. `ls -l` for details, `ls -a` for hidden files.
- `cd` — change folder. `cd ..` goes up, `cd ~` goes home.
- `mkdir practice` — make a folder. `cd practice`
- `touch hello.txt` — make an empty file.
- `echo "Hello Linux" > hello.txt` — write to a file.
- `cat hello.txt` — read a file.
- `cp hello.txt copy.txt` — copy. `mv copy.txt renamed.txt` — move or rename. `rm renamed.txt` — delete.
- Practice: make folders `linux-practice/day1`, and put a file in each.

## 2. Files, permissions, and text

- `ls -l` — read the permission column, for example `-rw-r--r--`.
- `chmod +x script.sh` — make a file executable.
- `chmod 644 hello.txt` — read and write for owner, read for others.
- `nano hello.txt` — edit a file in the terminal. `Ctrl + O` saves, `Ctrl + X` exits.
- `head hello.txt` and `tail hello.txt` — first and last lines.
- `grep "Hello" hello.txt` — search inside a file.
- `history` — commands you already ran.

## 3. Pipes and redirect

- `ls -l | grep ".txt"` — list, then filter.
- `cat hello.txt | wc -l` — count lines.
- `echo "line 2" >> hello.txt` — append, do not overwrite. `>` overwrites.
- `python3 --version` — check Python, the language used in Lab 1.

## 4. gcc, C

GCC is the GNU Compiler Collection. `gcc` is its C compiler command.

- Make `hello.c`:
  ```c
  #include <stdio.h>
  int main() {
      printf("Hello from C\n");
      return 0;
  }
  ```
- Compile and run:
  - `gcc hello.c -o hello`
  - `./hello`
- With warnings on, the good habit:
  - `gcc -Wall -Wextra hello.c -o hello`
- Useful flags: `-o` names the output, `-g` adds debug info, `-O2` optimises.

## 5. g++, C++

`g++` is the C++ command in GCC. It automatically links the C++ standard library, `gcc` does not.

- Make `hello.cpp`:
  ```cpp
  #include <iostream>
  int main() {
      std::cout << "Hello from C++\n";
      return 0;
  }
  ```
- Compile and run:
  - `g++ hello.cpp -o hello`
  - `./hello`
- Rule: `.c` files with `gcc`, `.cpp` files with `g++`.

## 6. Linux history, what to remember

- 1983: Richard Stallman starts the GNU Project, to build a free Unix-like operating system. By the early 1990s it had almost everything except a working kernel.
- 1987: MINIX, a small Unix-like system with source code for teaching.
- 1991: Linus Torvalds, a student at the University of Helsinki, starts the Linux kernel. Announced 25 August 1991, first version released September 1991.
- Linux plus GNU tools became the first free and open source operating system in wide use, usually called GNU/Linux.
- Kernel = the core that talks to hardware. Operating system = kernel plus tools. Distribution, for example Ubuntu = kernel plus GNU tools plus apps.

## Checklist

- [ ] Terminal basics, section 1, done in VirtualBox
- [ ] Files and permissions, section 2, done
- [ ] Pipes and redirect, section 3, done
- [ ] gcc hello.c compiled and run, section 4
- [ ] g++ hello.cpp compiled and run, section 5
- [ ] Can explain kernel vs operating system vs distribution, section 6
