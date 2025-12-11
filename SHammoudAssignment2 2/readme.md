# PL 2025 – Programming Assignment 2: Normalizing Lambda-Calculus Interpreter

### Sami Hammoud

A Python implementation of the untyped lambda calculus using Lark for parsing and a normalizing evaluation strategy.

This interpreter:

- Parses lambda expressions into an AST.
- Performs capture-avoiding substitution.
- Uses a normal-order (leftmost-outermost) strategy, ensuring that if a term has a normal form, the interpreter will reach it.
- Evaluates either a single expression passed as a command-line argument or the contents of a file.

---

## FILES

- interpreter.py  
  Main CLI program. Loads grammar.lark, parses and evaluates lambda expressions.

- grammar.lark  
  Grammar specifying variables, abstractions (\x.e), and applications (e e). Must remain unchanged.

- testing-data.txt  
  Input/output pairs used by the automated tester.

- testing4b.py  
  Instructor-provided testing script.

---

## SETUP

Install dependencies (example):

    pip install lark-parser
