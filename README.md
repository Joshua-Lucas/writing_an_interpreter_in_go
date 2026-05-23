# Monkey Interpreter in Go

This repository contains my implementation of the Monkey programming
language interpreter while working through [Thorsten Ball's book,
*Writing An Interpreter In Go*](https://interpreterbook.com/).

The project follows the structure and implementation guidance from the
book, with my own notes, organization choices, tests, and any extensions
documented below.

## About

Monkey is a small programming language used in the book to teach how
interpreters work. This implementation includes the major parts of a
tree-walking interpreter:

- lexer
- parser
- abstract syntax tree
- evaluator
- object system
- lexical scoping
- functions and closures
- REPL

## Attribution

This project is based on the book:

**Writing An Interpreter In Go**  
Thorsten Ball  
https://interpreterbook.com/

The code presented in the book is MIT licensed. This repository is my
personal implementation created for learning and portfolio purposes.

## Goals

The goals of this project are to:

- learn how interpreters are structured
- practice writing idiomatic Go
- understand lexing, parsing, and evaluation
- build a complete language implementation from small pieces
- document what I learned while following the book

