# Camlp4 3.09 conventions
Files are named according to their role:

- **pa**_ \(as in **pa**rsing\) is used as a prefix for the files that
 define or modify a grammar, i.e. how the input file should be
 converted into an abstract syntax tree \(AST\)
- **q\*\*\* \(as in \*\*q**uotation\) is used as a prefix for the files that
 define how to expand the contents of
 [[quotations|Quotation]]. These files are not named with
 the \*pa\*\* prefix since technically they do not add rules in the
 general grammar that we may extend.
- **pr**_ \(as in **pr**inting\) is used as a prefix for the files that
 define how to export the AST.

