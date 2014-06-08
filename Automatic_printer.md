# Automatic printer
The automatic printer feature changes the output of camlp4 depending on
how it's being executed.

If the output of the camlp4 executable is a terminal, then the <AST\>
will be printed with the pretty-printer for the original syntax.
Otherwise, camlp4 assumes it's being run by the OCaml compiler and will
dump a binary marshaled <AST\> so the compiler doesn't have to reparse
the output.

