<div align="center">

# 42 C++ Modules — CPP00 to CPP09

**All 42 C++ Modules in C++98: from your first class to templates and the STL.**

[![Language](https://img.shields.io/badge/language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org)
[![Standard](https://img.shields.io/badge/standard-C%2B%2B98-blue?style=for-the-badge)](https://en.cppreference.com/w/cpp/98)
[![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)](https://1337.ma)
[![Build](https://img.shields.io/badge/build-Wall%20-Wextra%20-Werror%20-std%3Dc%2B%2B98-brightgreen?style=for-the-badge)](CPP00/ex00/Makefile)
[![Modules](https://img.shields.io/badge/modules-10-blueviolet?style=for-the-badge)](#module-list)
[![Exercises](https://img.shields.io/badge/exercises-38-blueviolet?style=for-the-badge)](#module-list)

*Object-oriented programming, canonical form, inheritance, polymorphism, exceptions, casts, templates, and the STL — one exercise at a time, in strict C++98.*

[Overview](#overview) • [What You Will Learn](#what-you-will-learn) • [Module List](#module-list) • [Getting Started](#getting-started) • [How to Build & Run](#how-to-build--run) • [Project Structure](#project-structure) • [Build System](#build-system) • [Examples](#examples) • [Resources](#resources) • [Notes & Known Gaps](#notes--known-gaps)

</div>

---

## Overview

This repository contains all **10 C++ modules (CPP00–CPP09)** completed as part of the curriculum at **42 School / 1337 Coding School**.

Each module is a series of exercises designed to reinforce and expand knowledge of C++ — ranging from basic OOP and memory management to advanced templates and STL algorithms. Every exercise is standalone: it has its own `Makefile`, its own `main.cpp` (with two exceptions, noted below), and it builds its own binary.

> **Author:** Mohammed Ali Garouj ([@mgarouj](https://github.com/mgarouj)) — `mgarouj@student.42.fr`
> **School:** 1337 Coding School, 42 Network
> **Language:** C++ — **C++98 only** (`-std=c++98`), no C++11 or later features
> **Compiler:** `c++` (GCC / Clang)
> **Repository:** [github.com/mgarouj/42-CPP-Modules](https://github.com/mgarouj/42-CPP-Modules)
> **Default branch:** `main` — 143 commits, public
> **Topics:** `cpp`, `cpp98`, `42`, `1337`, `oop`

### At a glance

| | |
| :--- | :--- |
| **Modules** | 10 — CPP00 to CPP09 |
| **Exercises** | 38 |
| **Files** | 226 files in total — 224 source / header / data files + `README.md` + `.gitignore` |
| **Makefiles** | 38 — one per exercise, no root Makefile |
| **Language** | C++ 99.9%, Makefile 0.1% |
| **Standard** | C++98, `-Wall -Wextra -Werror` everywhere |

---

## What You Will Learn

| Module | Core idea | Key concepts |
| :--- | :--- | :--- |
| **CPP00** | C++ basics & OOP | Namespaces, classes, `std::cin` / `std::cout`, constructors, destructors |
| **CPP01** | Memory | Stack vs heap, `new` / `delete`, pointers, references, member-function pointers |
| **CPP02** | Ad-hoc polymorphism | Orthodox Canonical Form, fixed-point numbers, operator overloading |
| **CPP03** | Inheritance | Inheritance, constructor / destructor chaining, the Diamond Problem |
| **CPP04** | Subtype polymorphism | Virtual functions, abstract classes, interfaces, deep vs shallow copy |
| **CPP05** | Exceptions | `try` / `catch`, custom exceptions, abstract forms, factory method |
| **CPP06** | Casts | `static_cast`, `reinterpret_cast`, `dynamic_cast`, type conversion |
| **CPP07** | Templates | Function templates, class templates, `.tpp` files |
| **CPP08** | Templated containers | Iterators, algorithms, `std::vector`, `std::stack`, `std::map` |
| **CPP09** | STL in practice | `std::map`, `std::stack`, `std::vector` / `std::deque`, Ford-Johnson sort |

The single most important habit in this repo: **Orthodox Canonical Form** — every class has a default constructor, a copy constructor, a copy-assignment operator, and a destructor. It appears from CPP02 onward and is the backbone of the later modules.

---

## Module List

### Module 00 — Namespaces, Classes, & Std I/O

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — Megaphone** | String manipulation and command-line argument handling — shout the arguments in uppercase | `megaphone.cpp` |
| **ex01 — PhoneBook** | Classes, object instantiation, basic I/O, string manipulation — a contact book with `ADD`, `SEARCH`, `EXIT` | `PhoneBook.cpp/.hpp`, `Contact.cpp/.hpp`, `main.cpp` |
| **ex02 — Account** | File recreation, C++ programming, object-oriented design — recreate `Account` from a tests file | `Account.cpp/.hpp`, `tests.cpp` |

#### 🔗 Resources

* [OOP in CPP - GeeksforGeeks](https://www.geeksforgeeks.org/object-oriented-programming-in-cpp/)
* [std::cin.getline() vs. std::cin - Stack Overflow](https://stackoverflow.com/questions/4406359/stdcingetline-vs-stdcin)
* [atoi() in cpp strings - Stack Overflow](https://stackoverflow.com/questions/29200635/convert-string-to-int-using-atoi)
* [string.length() vs. string.size() - Stack Overflow](https://stackoverflow.com/questions/905479/stdstring-length-and-size-member-functions)
* [Constructors in CPP - GeeksforGeeks](https://www.geeksforgeeks.org/constructors-c/)
* [Destructors in CPP - GeeksforGeeks](https://www.geeksforgeeks.org/destructors-c/)
* [C++ iomanip Library - YouTube](https://www.youtube.com/watch?v=Zn4kXl7J9do)

---

### Module 01 — Memory Allocation, Pointers, & References

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — Zombie** | Stack vs heap allocation, destructors — `newZombie()` vs `randomChump()` | `Zombie.cpp/.hpp`, `newZombie.cpp`, `randomChump.cpp` |
| **ex01 — Zombie Horde** | Arrays of objects, memory allocation | `Zombie.cpp/.hpp`, `zombieHorde.cpp` |
| **ex02 — Brain** | Pointers, references, memory addresses | `main.cpp` |
| **ex03 — Weapon / Human** | Composition, aggregation, object relationships — `HumanA` (reference) vs `HumanB` (pointer) | `Weapon.cpp/.hpp`, `HumanA.cpp/.hpp`, `HumanB.cpp/.hpp` |
| **ex04 — Sed** | File I/O, content copy, error handling — find-and-replace in a file | `main.cpp` |
| **ex05 — Harl** | Pointers to member functions, enumeration | `Harl.cpp/.hpp` |
| **ex06 — Harl Filter** | Switch statement, filtering, logging | `Harl.cpp/.hpp` |

#### 🔗 Resources

* [References in CPP - GeeksforGeeks](https://www.geeksforgeeks.org/references-in-c/)
* [Pointers to Member Functions - CodeGuru](https://www.codeguru.com/cplusplus/pointers-to-member-functions-in-c/)
* [How to Read File Line by Line - Medium](https://medium.com/@georgelombardia/how-to-read-a-file-line-by-line-in-c-47b003856980)
* [C++ File Handling - Guru99](https://www.guru99.com/cpp-file-handling.html)

---

### Module 02 — Ad-hoc Polymorphism & Operator Overloading

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — Fixed** | Fixed-point numbers, Orthodox Canonical Form | `Fixed.cpp/.hpp` |
| **ex01 — Fixed** | Constructors (`int` / `float`), `toFloat()` / `toInt()`, operator overloading | `Fixed.cpp/.hpp` |
| **ex02 — Fixed** | Operator overloading (comparison, arithmetic, increment / decrement), static `min` / `max` | `Fixed.cpp/.hpp` |
| **ex03 — BSP** | Binary Space Partitioning, fixed-point arithmetic, triangle point-inclusion test | `Fixed.cpp/.hpp`, `Point.cpp/.hpp`, `bsp.cpp` |

#### 🔗 Resources

* [Fixed Point Number Representation - CS61c (Berkeley)](https://inst.eecs.berkeley.edu/~cs61c/sp06/handout/fixedpt.html)
* [Back To Basics! Fixed Point Numbers - YouTube](https://www.youtube.com/watch?v=ZMsrZB94HRk)
* [Understanding Floating Point Numbers - Cprogramming](https://www.cprogramming.com/tutorial/floating_point/understanding_floating_point_representation.html)
* [Copy Constructor in C++ - GeeksforGeeks](https://www.geeksforgeeks.org/copy-constructor-in-cpp/)
* [Overloading the assignment operator - LearnCpp](https://www.learncpp.com/cpp-tutorial/overloading-the-assignment-operator/)
* [IEEE 754 Standard for Floating Point - YouTube](https://www.youtube.com/watch?v=RuKkePyo9zk)

---

### Module 03 — Inheritance

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — ClapTrap** | Class implementation | `ClapTrap.cpp/.hpp` |
| **ex01 — ScavTrap** | Inheritance, constructors / destructors chaining | `ScavTrap.cpp/.hpp` |
| **ex02 — FragTrap** | Overriding member functions | `FragTrap.cpp/.hpp` |
| **ex03 — DiamondTrap** | The Diamond Problem, multiple inheritance, accessing attributes from parent classes | `DiamondTrap.cpp/.hpp` |

#### 🔗 Resources

* [Inheritance And Polymorphism - YouTube](https://www.youtube.com/watch?v=X8nMJ8gyP3o)
* [Multiple Inheritance in C++ - GeeksforGeeks](https://www.geeksforgeeks.org/multiple-inheritance-in-c/)
* [Diamond Problem & Hybrid Inheritance - YouTube](https://www.youtube.com/watch?v=jD5b5Q8eB50)

---

### Module 04 — Subtype Polymorphism, Abstract Classes, Interfaces

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — Animal** | Polymorphism, inheritance, virtual functions — `Animal` / `Cat` / `Dog`, plus `WrongAnimal` | `Animal.cpp/.hpp`, `Cat.cpp/.hpp`, `Dog.cpp/.hpp`, `WrongAnimal.cpp/.hpp` |
| **ex01 — Brain** | Memory management, deep copy vs shallow copy | `Brain.cpp/.hpp` |
| **ex02 — Abstract Animal** | Abstract classes | `Brain.cpp/.hpp` |
| **ex03 — Materia** | Interfaces / pure abstract classes — `AMateria`, `Character`, `Cure` / `Ice`, `MateriaSource` | `AMateria.cpp/.hpp`, `Character.cpp/.hpp`, `Cure.cpp/.hpp`, `Ice.cpp/.hpp`, `ICharacter.hpp`, `IMateriaSource.hpp`, `MateriaSource.cpp/.hpp` |

#### 🔗 Resources

* [Polymorphism (Compile vs Run time) - YouTube](https://www.youtube.com/watch?v=4b7pA5s0_rE)
* [Virtual Functions & Abstract Classes - YouTube](https://www.youtube.com/watch?v=NDw1_j3k6T4)
* [Difference between abstract & pure abstract class - Stack Overflow](https://stackoverflow.com/questions/2652198/difference-between-pure-virtual-and-virtual-function)
* [How to copy/clone a STL List - thispointer](https://www.thispointer.com/cpp-how-to-copy-or-clone-a-list-stdlist/)

---

### Module 05 — Try/Catch & Exceptions

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — Bureaucrat** | Exception handling, class design | `Bureaucrat.cpp/.hpp` |
| **ex01 — Form** | Custom exception classes, resource protection | `Form.cpp/.hpp` |
| **ex02 — AForm** | Abstract classes, inheritance, execution logic — `ShrubberyCreationForm`, `RobotomyRequestForm`, `PresidentialPardonForm` | `AForm.cpp/.hpp`, `ShrubberyCreationForm.cpp/.hpp`, `RobotomyRequestForm.cpp/.hpp`, `PresidentialPardonForm.cpp/.hpp` |
| **ex03 — Intern** | Factory method pattern, string manipulation — the `Intern` creates forms by name | `Intern.cpp/.hpp` |

> **Note:** CPP05/ex03 has no `main.cpp` — unlike the other CPP05 exercises. See [Notes & Known Gaps](#notes--known-gaps).

#### 🔗 Resources

* [Exception Handling Tutorial - NeuralNine (YouTube)](https://www.youtube.com/watch?v=gqOvMIsW_bs)
* [Throwing Exceptions in C++ - RollBar](https://rollbar.com/blog/error-handling-in-c/)
* [Standard Exceptions (std::exception) - cppreference](https://en.cppreference.com/w/cpp/error/exception)
* [Factory Method in C++ - Medium](https://medium.com/@georgelombardia/factory-method-pattern-in-c-333333333333)

---

### Module 06 — C++ Casts

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — ScalarConverter** | Type conversion, `static_cast` — convert a literal to `char` / `int` / `float` / `double` | `ScalarConverter.cpp/.hpp` |
| **ex01 — Serializer** | Serialization, `reinterpret_cast` — `Data` ↔ `uintptr_t` | `Data.cpp/.hpp`, `Serializer.cpp/.hpp` |
| **ex02 — Base** | Dynamic casting, type identification (`dynamic_cast`) — `Base` / `A` / `B` / `C` | `Base.cpp/.hpp`, `A.cpp/.hpp`, `B.cpp/.hpp`, `C.cpp/.hpp`, `functions.cpp/.hpp` |

> **Note:** CPP06/ex01 has no `main.cpp`. See [Notes & Known Gaps](#notes--known-gaps).

#### 🔗 Resources

* [Type Conversion in C++ - Scaler](https://www.scaler.com/topics/cpp/type-conversion-in-cpp/)
* [Type Punning in C++ - The Cherno](https://www.youtube.com/watch?v=S2ftE-9S68s)
* [C++ Casting (static_cast & dynamic_cast) - Mike Shah](https://www.youtube.com/watch?v=2fGLR249O68)
* [What is uintptr_t? - Stack Overflow](https://stackoverflow.com/questions/1845482/what-is-the-uintptr-t-data-type)

---

### Module 07 — C++ Templates

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — whatever** | Template functions (`swap`, `min`, `max`) | `whatever.hpp` |
| **ex01 — iter** | Iterating with templates | `iter.hpp` |
| **ex02 — Array** | Template classes — a bounds-checked `Array<T>` | `Array.hpp`, `Array.tpp` |

> `Array.tpp` is the only `.tpp` file in the repo — template implementations live in the header / `.tpp`, not in a `.cpp`, because templates are only instantiated when used.

#### 🔗 Resources

* [C++ Templates Guide - Programiz](https://www.programiz.com/cpp-programming/templates)
* [Why use a "tpp" file? - Stack Overflow](https://stackoverflow.com/questions/495021/why-can-templates-only-be-implemented-in-the-header-file)
* [Template Specialization - GeeksforGeeks](https://www.geeksforgeeks.org/template-specialization-c/)

---

### Module 08 — Templated Containers, Iterators, Algorithms

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — easyfind** | Function templates, container manipulation | `easyfind.hpp` |
| **ex01 — Span** | `std::max`, `std::min`, `std::sort`, iterators — shortest / longest span | `Span.cpp/.hpp` |
| **ex02 — MutantStack** | Iterators, template specialization — a `std::stack` you can iterate | `MutantStack.hpp` |

#### 🔗 Resources

* [Back To Basics: C++ Containers - javidx9 (YouTube)](https://www.youtube.com/watch?v=iWvcoIxHUms)
* [The C++ Standard Template Library (STL) - GeeksforGeeks](https://www.geeksforgeeks.org/the-c-standard-template-library-stl/)
* [Finding Max Element in Vector - Stack Overflow](https://stackoverflow.com/questions/10158756/using-stdmax-element-on-a-vector)

---

### Module 09 — STL (Standard Template Library)

| Exercise | What it is | Key files |
| :--- | :--- | :--- |
| **ex00 — BitcoinExchange** | File manipulation, `std::map`, date parsing — look up a Bitcoin price by date from `data.csv` | `BitcoinExchange.cpp/.hpp`, `data.csv` |
| **ex01 — RPN** | Reverse Polish Notation, `std::stack` | `RPN.cpp/.hpp` |
| **ex02 — PmergeMe** | PmergeMe (Ford-Johnson merge-insert sort), `std::vector`, `std::deque` — sort the same input with two containers and compare the time | `PmergeMe.cpp/.hpp` |

> `data.csv` is the only data file in the repo, and it belongs to CPP09/ex00.

#### 🔗 Resources

* [Reverse Polish Notation and The Stack - Computerphile](https://www.youtube.com/watch?v=7ha78yWRDlE)
* [Ford-Johnson Merge-Insert Sort - Wikipedia](https://en.wikipedia.org/wiki/Merge-insertion_sort)
* [Calculating Execution Time - Stack Overflow](https://stackoverflow.com/questions/22387586/measuring-execution-time-of-a-function-in-c)
* [std::map Usage - cppreference](https://en.cppreference.com/w/cpp/container/map)

---

## Getting Started

Follow these steps to run the exercises on your local machine.

### Prerequisites

* A C++ compiler — `c++`, GCC, or Clang
* `make`
* Linux or macOS — no external libraries or dependencies

### Installation & Usage

**1. Clone the repository:**

```bash
git clone https://github.com/mgarouj/42-CPP-Modules.git
cd 42-CPP-Modules
```

> The old clone URL `github.com/mohammedali1337/42-CPP-Modules` no longer applies — the current account is `mgarouj`.

**2. Pick a module and an exercise:**

```bash
cd CPP00/ex00
```

**3. Build it:**

```bash
make
```

**4. Run it:**

```bash
./megaphone "hello world"
```

Every exercise is standalone — there is **no root Makefile**. You must `cd` into the exercise folder and run `make` there. The binary name is the `NAME` in that exercise's `Makefile` (for example `megaphone` in CPP00/ex00, `AForm` in CPP05/ex02, `PmergeMe` in CPP09/ex02).

**5. Clean up:**

```bash
make clean   # remove .o files
make fclean  # remove .o files and the binary
make re      # fclean + all — a full rebuild
```

---

## How to Build & Run

```bash
# One exercise, start to finish
git clone https://github.com/mgarouj/42-CPP-Modules.git
cd 42-CPP-Modules/CPP09/ex02
make
./PmergeMe 3 5 9 7 4
make fclean
```

```bash
# Another example — the very first program
cd 42-CPP-Modules/CPP00/ex00
make
./megaphone "shhhhh... I think the students are asleep..."
# SHHHHH... I THINK THE STUDENTS ARE ASLEEP...
```

```bash
# Bitcoin Exchange needs its data file in the same folder
cd 42-CPP-Modules/CPP09/ex00
make
./<binary> input.txt
# (binary name is the NAME in that exercise's Makefile — check it before running)
```

> If a binary name is not obvious, open the exercise's `Makefile` and look for `NAME = …` — that is the executable `make` produces.

---

## Project Structure

```text
42-CPP-Modules/
├── README.md
├── .gitignore              # *.o, *.d, *.a, .DS_Store, .vscode/, .idea/, *.out
├── CPP00/                  # Namespaces, Classes, Std I/O
│   ├── ex00/               # Megaphone
│   ├── ex01/               # PhoneBook
│   └── ex02/               # Account
├── CPP01/                  # Memory Allocation, Pointers, References
│   ├── ex00/ … ex06/       # Zombie, Zombie Horde, Brain, Weapon, Sed, Harl, Harl Filter
├── CPP02/                  # Ad-hoc Polymorphism, Operator Overloading
│   ├── ex00/ … ex03/       # Fixed (x3), BSP
├── CPP03/                  # Inheritance
│   ├── ex00/ … ex03/       # ClapTrap, ScavTrap, FragTrap, DiamondTrap
├── CPP04/                  # Subtype Polymorphism, Abstract Classes, Interfaces
│   ├── ex00/ … ex03/       # Animal, Brain, Abstract Animal, Materia
├── CPP05/                  # Try/Catch & Exceptions
│   ├── ex00/ … ex03/       # Bureaucrat, Form, AForm, Intern
├── CPP06/                  # C++ Casts
│   ├── ex00/ … ex02/       # ScalarConverter, Serializer, Base
├── CPP07/                  # C++ Templates
│   ├── ex00/ … ex02/       # whatever, iter, Array
├── CPP08/                  # Templated Containers, Iterators, Algorithms
│   ├── ex00/ … ex02/       # easyfind, Span, MutantStack
└── CPP09/                  # STL
    ├── ex00/               # BitcoinExchange (+ data.csv)
    ├── ex01/               # RPN
    └── ex02/               # PmergeMe
```

Each exercise folder follows the same pattern:

```text
CPPxx/exyy/
├── Makefile
├── main.cpp        # (except CPP05/ex03 and CPP06/ex01 — see Notes)
├── <Class>.cpp
└── <Class>.hpp
```

Template-only exercises are the exception: CPP07/ex00 (`whatever.hpp`), CPP07/ex01 (`iter.hpp`), CPP07/ex02 (`Array.hpp` + `Array.tpp`), CPP08/ex00 (`easyfind.hpp`), and CPP08/ex02 (`MutantStack.hpp`) keep the implementation in headers, as C++ templates require.

---

## Build System

Every one of the 38 Makefiles follows the same pattern, sampled and verified in CPP00/ex00, CPP01/ex01, CPP05/ex02, and CPP09/ex02:

| | |
| :--- | :--- |
| **Compiler** | `c++` (variable `CXX`, spelled `C++` in CPP00/ex00) |
| **Flags** | `-Wall -Wextra -Werror -std=c++98` |
| **Rules** | `all`, `clean`, `fclean`, `re` |
| **Objects** | `$(CXX) $(CXX_F) -c $< -o $@` |
| **Link** | `$(CXX) $(CXX_F) $(OBJS) -o $(NAME)` |
| **Clean** | `RM = rm -f` |

That means:

- **C++98 only** — no `auto`, no range-based `for`, no `nullptr`, no C++11 STL additions. If it does not compile with `-std=c++98`, it does not belong here.
- **Warnings are errors** — `-Werror` turns every warning into a failed build.
- **No external dependencies** — only the C++ standard library.

The `.gitignore` already ignores build artefacts: `*.o`, `*.d`, `*.a`, `.DS_Store`, `.vscode/`, `.idea/`, `*.out`.

---

## Examples

These are the flagship exercises — the ones to try first if you are browsing the repo:

| Exercise | Try it | What you will see |
| :--- | :--- | :--- |
| **CPP00/ex00 — Megaphone** | `./megaphone "hello"` | `HELLO` — uppercase echo of the arguments |
| **CPP00/ex01 — PhoneBook** | `make && ./<binary>` (check `NAME` in the Makefile) | An interactive contact book: `ADD`, `SEARCH`, `EXIT` |
| **CPP02/ex02 — Fixed** | Build and run the `main.cpp` test | Fixed-point arithmetic and overloaded operators |
| **CPP03/ex03 — DiamondTrap** | Build and run the `main.cpp` test | Multiple inheritance and the Diamond Problem, solved |
| **CPP04/ex03 — Materia** | Build and run the `main.cpp` test | `AMateria` / `Character` / `Cure` / `Ice` in action |
| **CPP05/ex02 — AForm** | `./AForm` | Bureaucrats signing and executing forms |
| **CPP06/ex00 — ScalarConverter** | `make && ./<binary> 42` (check `NAME` in the Makefile) | One literal shown as `char`, `int`, `float`, and `double` |
| **CPP07/ex02 — Array** | Build and run the `main.cpp` test | A bounds-checked template `Array<T>` |
| **CPP08/ex01 — Span** | Build and run the `main.cpp` test | Shortest and longest span in a set of numbers |
| **CPP09/ex00 — BitcoinExchange** | `make && ./<binary> input.txt` (check `NAME`, run in the ex00 folder so `data.csv` is found) | A date looked up in `data.csv` with `std::map` |
| **CPP09/ex02 — PmergeMe** | `./PmergeMe 3 5 9 7 4` | Ford-Johnson sort with `std::vector` and `std::deque`, timed |

> Binary names vary by exercise. When in doubt, check `NAME` in the exercise's `Makefile` before running — do not guess it.

---

## Resources

All 42 resource links from the original README, kept and grouped by module — plus the core references for the whole repo.

**For the whole repo:**

* [cppreference — C++ reference](https://en.cppreference.com/w/cpp)
* [LearnCpp — C++ tutorials](https://www.learncpp.com/)
* [GeeksforGeeks — C++](https://www.geeksforgeeks.org/c-plus-plus/)

**Per module:** see the “🔗 Resources” list under each module above — CPP00 (7 links), CPP01 (4), CPP02 (6), CPP03 (3), CPP04 (4), CPP05 (4), CPP06 (4), CPP07 (3), CPP08 (3), CPP09 (4).

---

## Notes & Known Gaps

Honest notes, so the repo is not oversold:

1. **Two exercises have no `main.cpp`** — CPP05/ex03 (Intern) and CPP06/ex01 (Serializer). They still have a `Makefile` and class files, but there is no program to run as-is. Add a small `main.cpp` to each if you want them runnable like the others.
2. **No root Makefile, no CI, no tests** — every exercise is built individually. There is no automated test suite, and no GitHub Actions workflow yet. That is normal for a 42 learning repo, but it is the next improvement to add if you want it.
3. **No license file** — no license is displayed on GitHub. Add a `LICENSE` (e.g. MIT) if you want others to reuse the code.
4. **Binary names were only verified for 4 of 38 Makefiles** (`megaphone`, `AForm`, `PmergeMe`, plus the pattern in the others). The README therefore does not list a binary name for every exercise — check `NAME` in the `Makefile` before running.
5. **A related, partial repo exists:** [cpp_c5](https://github.com/mgarouj/cpp_c5) — “42 C++ Modules 05-09”, 74 commits, CPP05–CPP09 only, plus `CPP_Modules_Study_Notes.md`. **This repo, `42-CPP-Modules`, is the complete one — CPP00–CPP09, 143 commits.** Use this one as the canonical repo.
6. **The old clone URL is fixed in this README** — the previous README used `github.com/mohammedali1337/42-CPP-Modules`, which is not the current account. The correct URL is `github.com/mgarouj/42-CPP-Modules`.

---

## Contributing

Contributions are welcome — especially fixes, tests, and the two missing `main.cpp` files above.

1. Fork the repo
2. Create a branch: `git checkout -b fix/your-change`
3. Keep the build strict: `c++ -Wall -Wextra -Werror -std=c++98` must pass with no warnings
4. Test the exercise you touched: `cd CPPxx/exyy && make && ./<binary> && make fclean`
5. Open a pull request with a short description

---

## License

No license file is included in this repository yet. All rights reserved to the author unless a license is added.

---

<div align="center">

Made by **Mohammed Ali Garouj** — [@mgarouj](https://github.com/mgarouj) — at 1337 / 42 Network

All 42 C++ Modules 00–09, in C++98. If this helped you, ⭐ the repo — and if you spot a bug, open an issue.

</div>
