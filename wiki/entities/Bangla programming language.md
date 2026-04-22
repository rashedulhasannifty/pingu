---
title: Bangla Programming Language
type: entity
created: 2026-04-08
updated: 2026-04-08
tags: [project, compiler, interpreter, bangla, bison, flex]
sources: []
---

# Bangla Programming Language

A mini programming language interpreter that uses **Bangla syntax** — code written in Bengali script. Built with Bison (parser generator) and Flex (lexer generator).

## Significance

This is one of Pingu's most technically distinctive projects. Building a language interpreter requires understanding:
- Lexical analysis (tokenizing Bangla characters)
- Parsing (grammar rules in a non-Latin script)
- AST construction and evaluation
- The Bison/Flex toolchain

It also reflects a recurring theme across Pingu's work: **building tech for the Bengali-speaking world**. See also [[Muktipath]] (legal chatbot in Bengali) and [[Sahos browser]] (Bangla-named mobile browser).

## Tech

| Tool | Role |
|------|------|
| Flex | Lexer — tokenizes Bangla source code |
| Bison | Parser — builds parse tree from tokens |

## Related pages

- [[Tech stack]]
- [[Muktipath]]
- [[Sahos browser]]
- [[About Pingu]]
