# Two-Pass Assembler in C

An assembler that translates programs written in a small assembly language into encoded machine code for a 14-bit educational CPU. It is about 3,200 lines of ANSI C and uses only the standard library.

> **About the source code:** this was a university project that I designed and built independently, so the full source is private to keep it from being reused as a coursework solution. I'm happy to share it with recruiters and interviewers on request.

## What it does

- Expands **macros** before assembly begins
- Supports **16 instructions**, **8 registers** and **4 addressing modes**: immediate, direct, indexed and register
- Handles the `.data`, `.string`, `.define`, `.entry` and `.extern` directives
- Resolves **forward references**, so code can use a label before it is defined
- Reports **several errors in one run**, with line numbers, instead of stopping at the first one
- Writes an object file, plus symbol files for entry and external labels

## How it works

```mermaid
flowchart LR
    A[Source .as] --> B[Macro expansion]
    B --> C[First pass]
    C --> D{Errors?}
    D -- yes --> E[Report errors]
    D -- no --> F[Second pass]
    F --> G[.ob object code]
    F --> H[.ent entry symbols]
    F --> I[.ext external symbols]
```

1. **Macro expansion** stores each macro and replaces its uses with its contents.
2. **First pass** parses and validates each line, builds the symbol table and encodes what is already known. Unknown label addresses are left as placeholders.
3. **Second pass** replaces the placeholders with real addresses and records where external symbols are used.

## Example

**Input**

```asm
.define step = 3
.entry TOTAL
.extern PRINT
mcr bump
 add r3, r2
 inc r4
endmcr
START: clr r2
bump
 mov r2, TOTAL
 jsr PRINT
 hlt
TOTAL: .data 0, -7
```

**Object file (first lines)**

The header shows the number of instruction words and data words. Each 14-bit word is then written as seven symbols, one for every two bits.

```text
12  2
100 **##*!*
101 ***#***
102 ***%!!*
103 ***#%%*
```

**Symbol files**

| File | Address | Symbol |
|---|---|---|
| `.ent` | 112 | `TOTAL` |
| `.ext` | 110 | `PRINT` |

**Error reporting**

This invalid program:

```asm
START: mov r1, r9
 add r2, #5000
 jmp #4
 prn #limit
 hlt now
```

produces one message for each faulty line:

```text
Line 1: Reg number is out of range
Line 2: Number is out of range
Line 3: The type of the argument is illegal in this function
Line 4: Argument is not a number or a sign from sign table
Line 5: Unnecessary character at the end of the sentence
```

<sub>Message prefixes are shortened here for readability.</sub>

## Design highlights

**Table-driven dispatch.** Each instruction name is mapped to a handler through a table of function pointers, and instructions with the same operand rules share a handler:

```c
struct {
    char *name;
    int (*func)(sign **, char *, int);
} cmds[] = {
    {"mov", create_code_first_group},
    {"lea", create_code_third_group},
    /* ... */
};
```

**Dynamic memory.** The code image, data image, macros and label lists grow as the input is read.

**Modular structure.** Macro handling, parsing, operand validation and code generation are in separate source files, built with a Makefile.

## Skills demonstrated

C · pointers and function pointers · manual memory management · linked lists · string parsing · two's complement and binary encoding · file I/O · Make
