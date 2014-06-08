# Generic Token Type
The [[Generic Token Type|Generic_Token_Type]] is made to be
used in conjunction with the [[Generic Lexer|Generic_Lexer]].

Thus we just give the type declaration:

`type camlp4_token =`<br />` | KEYWORD       of string`<br />` | SYMBOL        of string`<br />` | LIDENT        of string`<br />` | UIDENT        of string`<br />` | ESCAPED_IDENT of string`<br />` | INT           of int * string`<br />` | INT32         of int32 * string`<br />` | INT64         of int64 * string`<br />` | NATIVEINT     of nativeint * string`<br />` | FLOAT         of float * string`<br />` | CHAR          of char * string`<br />` | STRING        of string * string`<br />` | LABEL         of string`<br />` | OPTLABEL      of string`<br />` | QUOTATION     of quotation`<br />` | ANTIQUOT      of string * string`<br />` | COMMENT       of string`<br />` | BLANKS        of string`<br />` | NEWLINE`<br />` | LINE_DIRECTIVE of int * option string`<br />` | EOI`

