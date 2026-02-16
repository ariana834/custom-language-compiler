# Custom Programming Language & Compiler Front-End

This project implements a custom programming language and compiler front-end,
focusing on lexical analysis, syntax analysis, and semantic validation.

The implementation goes beyond basic grammar construction by supporting
control-flow constructs, function definitions with overloading, and a fully
structured Abstract Syntax Tree (AST), demonstrating a practical understanding
of compiler internals and language design.

---

## Overview

The compiler is structured as a classical front-end pipeline:

1. **Lexical Analysis** – tokenization using Flex
2. **Syntax Analysis** – grammar parsing using Bison
3. **Semantic Analysis** – symbol table management, scope resolution, and type checking
4. **Abstract Syntax Tree (AST)** – structured representation of the program

The goal of the project is to model how a real compiler processes source code,
from raw input to a semantically validated intermediate representation.

---

## Language Features

The custom language supports:

- Variable declarations and assignments
- Arithmetic and logical expressions
- Control-flow constructs:
  - `if`
  - `for`
  - `while`
- Function definitions
- **Function overloading**, resolved during semantic analysis
- Nested scopes and block-level visibility

---

## Compiler Components

### Lexical Analysis
- Implemented using **Flex**
- Identifies tokens such as identifiers, keywords, operators, and literals
- Provides clean separation between lexical rules and syntax rules

### Syntax Analysis
- Implemented using **Bison**
- Grammar rules define valid language constructs
- Semantic actions are attached to grammar rules to build the AST

### Abstract Syntax Tree (AST)
- The AST is explicitly modeled using dedicated node structures
- Represents expressions, statements, control-flow constructs, and functions
- Serves as the backbone for semantic validation
- Ensures a clear and structured representation of program semantics

### Semantic Analysis
- Implemented using a custom **Symbol Table**
- Handles:
  - scope resolution
  - variable and function lookup
  - function signature matching for overloading
  - type consistency checks
- Enforces semantic correctness independently of syntactic validity

---

## Project Structure

```text
lfac_proiect_final/
├── AST.cpp / AST.h          # Abstract Syntax Tree implementation
├── SymTable.cpp / SymTable.h# Symbol table and semantic checks
├── limbaj.l                 # Lexical rules (Flex)
├── limbaj.y                 # Grammar and semantic actions (Bison)
├── lex.yy.c                 # Generated lexer
├── limbaj.tab.c / .h        # Generated parser
├── test.txt                 # Example source program
├── tables.txt               # Symbol table output/debugging
└── compile.sh               # Build script

