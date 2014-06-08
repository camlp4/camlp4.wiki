# Setup a new printer
NOTE: Thanks to Hendrik Tews for this HOWTO

First a word on side effects: I mean those side effects that newly
loaded modules perform inside camlp4 to register their functions in the
camlp4 engine.

In the good old times one simply used assignments for that, for instance
Pcaml.print_implem := f has always been used to install f as printer
for a .ml file.

In the new camlp4 \(some of\) these side effects are performed not by the
user but by camlp4 itself. The user only supplies the structure. It
works the following way: The user defines a functor Make that maps some
structure to a structure that defines the entities that camlp4 should
use:

`  module Make (some arg) = struct`<br />`    let important_fun ...`<br />`  end`

The user then uses Make in a functor application with a higher-order,
registering functor from camlp4:

` module IgnoreResult = Camlp4.Register.Purpose(Make)`

where Purpose is one of the functors that Camlp4.Register provides. On
invocation Purpose applies the user supplied Make to the right
arguments, obtains a structure with important_fun and, finally,
performs the side effect to register important_fun in the right hook.
Actually the story is a bit more complicated, because the side effects
are delayed: First Make is registered as a loaded module inside camlp4
together with a function that will perform the necessary side effects
some time later. See for example functor Printer in
camlp4/Camlp4/Register.ml line 78.

In order to install a new camlp4 printer we only have to find the right
registering functor and apply it to our arguments, put everything into
some file and compile it into a .cmo.

To install a new printer I chose Register.Printer, which takes two
arguments: an identification module and a Make functor with my new
printer functions inside.

Here is the complete code:

`(* identification module *)`<br />`module Id = struct`<br />`  (* name is printed with the -loaded-modules switch *)`<br />`  let name = "Printer HOWTO"`<br />`  (* cvs id's seem to be the preferred version string *)`<br />`  let version = "$Id: howto verion 1 $"`<br />`end`

`(* the real thing containing the real functions *)`<br />`module Make (Syntax : Camlp4.Sig.Syntax) :`<br />`  Camlp4.Sig.Printer(Syntax.Ast).S =`<br />`struct`<br />`  module Ast = Syntax.Ast`

`  let opt_string = function`<br />`    | None -> "`<None\>`"`<br />`    | Some s -> s`

`  let info ?input_file ?output_file name =`<br />`    Printf.eprintf`<br />`      "printer on %s\n input : %s\n output : %s\n"`<br />`      name`<br />`      (opt_string input_file)`<br />`      (opt_string output_file)`

`  (* print_interf shall be called on .mli files *)`<br />`  let print_interf ?input_file ?output_file ast =`<br />`    info ?input_file ?output_file "signature"`

`  (* print_implem shall be called on .ml files *)`<br />`  let print_implem ?input_file ?output_file ast =`<br />`    info ?input_file ?output_file "structure"`<br />`end`

`(* apply everything to register the new printer *)`<br />`module M = Camlp4.Register.Printer(Id)(Make)`

`(* end of source *)`

Put the source into a file printer.ml and compile with

`$ ocamlc -c -I +camlp4 printer.ml`

Use examples:

`  $ camlp4o printer.cmo printer.ml`<br />`  printer on structure`<br />`   input : printer.ml`<br />`   output : `<None\>

`  $ camlp4o -o output_file printer.cmo printer.ml`<br />`  printer on structure`<br />`   input : printer.ml`<br />`   output : output_file`<br />`  `<br />`  $ ocamlc -pp 'camlp4o printer.cmo' printer.ml`<br />`  printer on structure`<br />`   input : printer.ml`<br />`   output : `<None\>

Happy printing,

