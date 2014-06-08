# Syntactic Category
Here the list of Camlp4 syntactic categories:

- Core language:

` type ctyp               (* Representaion of types                                     *)`<br />` type patt               (* The type of patterns                                       *)`<br />` type expr               (* The type of expressions                                    *)`<br />` type match_case         (* The type of cases for match/function/try constructions     *)`<br />` type ident              (* The type of identifiers (including path like Foo(X).Bar.y) *)`<br />` type binding            (* The type of let bindings                                   *)`<br />` type rec_binding        (* The type of record definitions                             *)`

- Modules:

` type module_type        (* The type of module types                                   *)`<br />` type sig_item           (* The type of signature items                                *)`<br />` type str_item           (* The type of structure items                                *)`<br />` type module_expr        (* The type of module expressions                             *)`<br />` type module_binding     (* The type of recursive module definitions                   *)`<br />`` type with_constr        (* The type of `with' constraints                             *)``

- Classes:

` type class_type         (* The type of class types                                    *)`<br />` type class_sig_item     (* The type of class signature items                          *)`<br />` type class_expr         (* The type of class expressions                              *)`<br />` type class_str_item     (* The type of class structure items                          *)`

