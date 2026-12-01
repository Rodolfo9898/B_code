*This project has been created as part of the 42 curriculum by rperez-t.*

# B_code

## Description

The attached file of the B project ("B, the letter before C"), kept in one place:
`brt0.o`, the runtime that every compiled B program is linked with. The subject gives it
as an attachment on the intranet; it is not something a student writes or turns in.

It is meant to be added to the B repository as a submodule, under `eval_helper/`. The
evaluation then has everything it needs inside the project, without downloading anything
during the review.

### Layout

```
B_code/
├── brt0.o          # the attachment of the subject, as downloaded
└── README.md
```

### What brt0.o contains

An i386 ELF relocatable object (`elf32-i386`) with two symbols:

| Symbol | What it is |
|---|---|
| `_start` | The entry point of a B program. It pushes `envp`, `argv` and `argc`, calls `main` through its pointer (`call *main`), then exits with the value `main` returned (`int 0x80`, call 1) |
| `syscall` | A B function that works like `syscall(2)` in C: the first argument is the system call number (i386 numbers: 1 is `exit`, 4 is `write`, ...), the next ones, up to six, are its arguments. It starts with `.long syscall + 4`, like every B function: its symbol designates a pointer to its code |

Because `_start` calls `main` through a pointer, a compiled `main` must follow the rule of
the subject: `main: .long main + 4`, then the code. A B program reaches `syscall` with
`extrn syscall;`:

```
main() {
	extrn syscall;
	syscall(4, 1, "hi\n", 3);    /* write(1, "hi\n", 3) */
	return (0);
}
```

Its checksum, to compare with the file of the intranet:

```
sha256  b5e4be78715a3f5e976856ef16fabc321fcbbe292feeb6b54e16f653d897a9b0  brt0.o
```

## Instructions

### Adding it to the B project

From the root of the B repository:

```sh
git submodule add https://github.com/Rodolfo9898/B_code.git eval_helper/B_code
git commit -m "Add B_code as eval helper"
```

The Makefile of B copies `eval_helper/B_code/brt0.o` to the root of the project when it
builds `B`, and `make fclean` removes that copy. The subject's `compile()` function has to
run "in the folder containing B and brt0.o": after `make`, the root of the project is that
folder.

### Cloning the project that already has it

```sh
git clone --recurse-submodules <B-url>
# or, in an existing clone
git submodule update --init --recursive
```

### Updating it

```sh
git submodule update --remote eval_helper/B_code
git add eval_helper/B_code
git commit -m "Update B_code"
```

### Checking a project's brt0.o

The subject says the file is attached, not written: an evaluator can check that the one a
project links with is the original.

```sh
cmp eval_helper/B_code/brt0.o brt0.o && echo same
sha256sum brt0.o       # shasum -a 256 brt0.o on macOS
objdump -d brt0.o      # _start and syscall, as described above
```

### Compiling a B program with it

The function the subject gives for the evaluation, run in the folder that has `B` and
`brt0.o`:

```sh
./B < main.b > main.s
gcc -c -m32 -x assembler main.s -o main.o
ld -m elf_i386 main.o brt0.o
./a.out; echo $?
```

`gcc -m32 -x assembler` only assembles and `ld -m elf_i386` links without any library, so
no 32-bit C library is needed. Running `a.out` needs an x86 Linux (or a Linux container).

### Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Empty `eval_helper/B_code` folder | The submodule was not fetched: `git submodule update --init` |
| `ld: cannot find brt0.o` | Run `make` in the B project first: it copies `brt0.o` to the root |
| `ld: i386 architecture of input file ... is incompatible` | The `.s` was assembled without `-m32`: use `gcc -c -m32 -x assembler` |
| `undefined reference to 'main'` | No file of the program defines `main` |
| Segmentation fault right at the start | `main` is not a pointer to its code: it must start with `.long main + 4` |
| `exec format error` | The machine is not x86 Linux: run it in a Linux container |

## Resources

- The B subject, version 1.2, chapter *Mandatory part*: the attachment `brt0.o` and the
  `compile()` function.
- K. Thompson, [*Users' Reference to B*](https://en.wikipedia.org/wiki/B_%28programming_language%29), Bell Laboratories, MM-72-1271-1, 1972.
- [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [`man 2 syscall`](https://man7.org/linux/man-pages/man2/syscall.2.html), [`man objdump`](https://man.archlinux.org/man/objdump), [`man ld`](https://man.archlinux.org/man/ld)
