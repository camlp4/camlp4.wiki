# Stream Parser
OCaml features a module implementing lazy destructive
[[streams|Stream]].

Then [[Stream Parsers|Stream_Parser]] provide a syntax to
construct, and de-construct them.

### Original syntax, for [[Stream Parsers|Stream_Parser]]
` caml-expression, e ::=`<br />`   | ...`<br />`   | [< `<stream-item\>` ; ... ; `<stream-item\>` >]`<br />`   | match `<caml-expression\>` with parser |? `<parser-case\>` | ... | `<parser-case\><br />`   | parser |? `<parser-case\>` | ... | `<parser-case\><br />` `<br />` stream-item ::=`<br />`   | ' `<caml-expression\>`  (* An atomic element of the stream *)`<br />`   | `<caml-expression\>`    (* A flattened stream *)`<br />` `<br />` parser-case ::=`<br />`   | [< `<stream-item-pattern\>` `<stream-err\>`? ; ... ; `<stream-item-pattern\>` `<stream-err\>`? >]`<br />` `<br />` stream-item-pattern ::=`<br />`   | ' `<caml-pattern\>` (when `<caml-expression\>`)? (* A pattern to match an atomic element of the stream *)`<br />`   | `<caml-pattern\>` = `<caml-expression\>`         (* Invoke the parser and filter its result *)`<br />`   | `<caml-pattern\>`                             (* Match the current stream *)`<br />` `<br />` stream-err ::=`<br />`   | ?? `<caml-expression\>`   (* Error handling *)`

### Revised syntax, for [[Stream Parsers|Stream_Parser]]
Almost the same expect that it's backquote \(\`\) instead of a quote \('\),
and [: ... :] instead of [\< ... \>].


