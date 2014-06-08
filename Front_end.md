# Front-end
Like in almost any compiler front-end, the <lexer\> convert a characters
to words, and the parser converts words to sentences. In a compiler
setting words are called [[tokens|token]] and sentences are
represented trees called [[Abstract Syntax Trees|Abstract_Syntax_Tree]] \(or <AST\> for short\). Let's
recall the type of the <lexer\> and <parser\>.

` val lexer  : char stream -> token stream`<br />` val parser : token stream -> ast`

In fact that's not so simple, since we are talking about a structured
language like OCaml, there not just one kind of <AST\>. Indeed
expressions, patterns, types, structure items, signatures items are
distinct [[Syntactic Categories|Syntactic_Category]]. In
Camlp4, different <grammar\> <entries\> are used to represent these
categories.

` (* An entry is parametrized by the type of things parsed by that entry *)`<br />` type 'a entry;;`<br />` `<br />` (* That way one can define a generic parsing function *)`<br />` val parse : 'a entry -> token stream -> 'a;;`<br />` `<br />` (* Then the grammar writer can define entries, with different types *)`<br />` val expression : Ast.expr entry;;`<br />` val pattern : Ast.patt entry;;`<br />` val typ : Ast.ctyp entry;;`<br />` ...`

