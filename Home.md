# Camlp4
**Warning: status of this documentation**

This documentation tries to cover the latest version of Camlp4 \(3.10\)
by explaining it from scratch and also by explaining differences with
the previous version \(3.09\). This is a work in progress, so please
feel free to contribute.

[[Here|Documentation_priorities]] is a page that states the
priorities of that documentation.

## Introduction
Camlp4 is a **P**re-**P**rocessor-**P**retty-**P**rinter \(this is what
the "p4" part stands for\) for the OCaml language.

+     Pre-processor: Camlp4 may be used as a Pre-Processor for the OCaml
 compiler; the parsing is done by Camlp4, and the OCaml compiler
 resumes the rest of the compilation.

+     Pretty-printer: Camlp4 can pretty print the normal OCaml concrete
 syntax or the <revised\> one using a <Pretty-Printer\>. It is
 therefore always possible to have a version of your sources
 compilable by the compiler OCaml without preprocessing.


## Where to begin?
+     The [[using Camlp4|Using_Camlp4]] page describes how to use the
 various Camlp4 executables.

+     The [[syntax extension tutorial|Syntax_extension_tutorial]] is a
 must-see for the new Camlp4 user, as it explains how to create a
 basic [[syntax extension|Syntax_extension]] module.

+     The [[OCaml code generation  tutorial|OCaml_code_generation_tutorial]] provides information
 on how to generate OCaml code in Camlp4.

+     The [[full parser tutorial|Full_parser_tutorial]] explains how
 to use Camlp4 as a complete parser for a given grammar.

+     [[pa_float|Pa_float]], a simple OCaml extension showing how to
 *locally* transform the AST.


## Camlp4 in-depth
*This part should be reorganized*

### Syntax
It offers tools for syntax \([[Stream Parsers|Stream_Parser]] and
[[Grammars|Grammar]]\) and the ability to modify the concrete
syntax of the language \([[Quotations|Quotation]], [[Syntax extensions|Syntax_extension]]\).

Camlp4 can parse normal OCaml concrete syntax or any other
user-definable syntax. As an example, an alternative syntax is
provided, named [[Revised]], because it tries to fix some
problems of the original syntax.

Camlp4 can also serve as a [[Program Transformation|Program_Transformation]] tool, the user can supply
transformations and apply them easily as a pre-processing task. This
is done with [[Filters|Filter]].

### OCaml-independent parts of Camlp4
Camlp4 can be compared to parsers generators such as Yacc, OCamlYacc,
Menhir, Dypgen...

The main source of documentation about theses parsers is: [[Extensible Parser|Extensible_Parser]].

However there are some related points.

- Dealing with Locations.
- Connecting your own [[Lexer]].
- Handling Keywords.

It includes a [[Quotation]] system.

### Camlp4 is also OCaml oriented
- Support of the <Original\> and <Revised\> syntax.
- [[Syntax extensions|Syntax_extension]]
- New [[Quotations|Quotation]] for OCaml
- [[Reflective OCaml|Reflective_OCaml]]: Reflection in
 OCaml through [[Quotations|Quotation]]
- <Camlp4MapGenerator\> and <Camlp4FoldGenerator\>: A way to "scrap your
 boiler plate" in OCaml
- Existing [[Camlp4 contributions|Camlp4_contributions]]
 \(syntax extensions, quotations...\)
- [[Relevant Source Files|Relevant_Source_Files]]

