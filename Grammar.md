# Grammar
[[Grammars|Grammar]] take parts of Camlp4 [[Extensible Parser|Extensible_Parser]] system.

[[Grammars|Grammar]] are extensible trough [[Grammar Extensions|Grammar_Extension.md]], that mutate the internal
structure in order to recognize the extended language.

### Make a new <grammar\>
Internally there is an OCaml that hold the <grammar\> structure.
However for a safer manipulation, [[grammars|Grammar]] are
encapsulated \(and hidden\) in an OCaml module.

<EXTEND\> statements take a module to extend, such a module should
respect the <Camlp4.Sig.Grammar.Static\> signature.

The Camlp4 implementation provides the functor
Camlp4.Struct.Grammar.Static to do that. The hard part here is to define
a <lexer\> module that respect the <Camlp4.Sig.Lexer\> signature.

` module Token = ...;;`<br />` module Lexer = ...;;`<br />` module Gram = Camlp4.Struct.Grammar.Static Lexer;;`<br />` let expr = Gram.Entry.mk "expression";; `<br />` ...`<br />` EXTEND Gram`<br />`   ...`<br />` END;;`

For those that wants to keep the same <lexer\> and <token\> type \(that are
quite general\), it's simpler.

` open Camlp4.PreCast;;`<br />` module MyGram = MakeGram Lexer;;`<br />` let expr = MyGram.Entry.mk "expression";; `<br />` ...`<br />` EXTEND MyGram`<br />`   ...`<br />` END;;`

Most of the time one just want to reuse the same implementation for that
module

=== Differences with \<=3.09 ===

There was two styles classical and functorised
[[grammars|Grammar]].

Functorized ones where extended with <GEXTEND\> instead of <EXTEND\>,
witch no longer exists in >=3.10.

Now all [[grammars|Grammar]] are functorized.

