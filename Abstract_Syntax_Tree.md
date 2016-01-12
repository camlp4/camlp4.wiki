# Abstract Syntax Tree
Here is the Camlp4 syntactic and abstract representation of OCaml
programs:

## Identifiers

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
&lt;:ident&lt; a . b &gt;&gt;

</td>
<td>
Access in module

</td>
<td>
IdAcc of Loc.t and ident and ident

</td>
</tr>
` `

<tr>
<td>
`&lt;:ident&lt; a b &gt;&gt;

</td>
<td>
Application

</td>
<td>
IdApp of Loc.t and ident and ident

</td>
</tr>
` `

<tr>
<td>
`&lt;:ident&lt; \$lid:i\$ &gt;&gt;

</td>
<td>
Lowercase identifier

</td>
<td>
IdLid of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
`&lt;:ident&lt; $uid:i$ &gt;&gt;

</td>
<td>
Uppercase identifier

</td>
<td>
IdUid of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
`&lt;:ident&lt; $anti:s$ &gt;&gt;

</td>
<td>
Antiquotation

</td>
<td>
IdAnt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
`&lt;:ident&lt; $list:x$ &gt;&gt;

</td>
<td>
list of accesses

</td>
<td>
Ast.idAcc\_of\_list x

</td>
</tr>
</table>

## Types

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; &gt;&gt;

</td>
<td>
Empty type

</td>
<td>
TyNil of Loc.t

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t as t &gt;&gt;

</td>
<td>
Type aliasing

</td>
<td>
TyAli of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; _ &gt;&gt;

</td>
<td>
Wildcard (anonymous type variable)

</td>
<td>
TyAny of Loc.t

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t t &gt;&gt;

</td>
<td>
Application

</td>
<td>
TyApp of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t -> t &gt;&gt;

</td>
<td>
Arrow

</td>
<td>
TyArr of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; #i &gt;&gt;

</td>
<td>
Class type

</td>
<td>
TyCls of Loc.t and ident

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; ~ label : ctyp &gt;&gt;

</td>
<td>
Labeled argument type

</td>
<td>
TyLab of Loc.t and string and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; $id:i$ &gt;&gt;

</td>
<td>
Type identifier

</td>
<td>
TyId of Loc.t and ident

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; $lid:i$ &gt;&gt;

</td>
<td>
</td>
<td>
TyId (\_, IdLid (\_, i))

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; $uid:i$ &gt;&gt;

</td>
<td>
</td>
<td>
TyId (\_, IdUid (\_, i))

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t == t &gt;&gt;

</td>
<td>
Type manifest

</td>
<td>
TyMan of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; type t 'a 'b 'c = t constraint t = t constraint t = t &gt;&gt;

</td>
<td>
Type declaration

</td>
<td>
TyDcl of Loc.t and string and list ctyp and ctyp and list (ctyp \* ctyp)

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; < (t)? (..)? > &gt;&gt;

</td>
<td>
Object type

</td>
<td>
TyObj of Loc.t and ctyp and row\_var\_flag

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; ? label : ctyp &gt;&gt;

</td>
<td>
Optional label type (for function arguments)

</td>
<td>
TyOlb of Loc.t and string and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; ! t . t &gt;&gt;

</td>
<td>
Polymorphic type

</td>
<td>
TyPol of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; 's &gt;&gt;

</td>
<td>
type parameter (invariant or as type expression)

</td>
<td>
TyQuo of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; +'s &gt;&gt;

</td>
<td>
positive type parameter

</td>
<td>
TyQuP of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; -'s &gt;&gt;

</td>
<td>
negative type parameter

</td>
<td>
TyQuM of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; \`s &gt;&gt;

</td>
<td>
constant Polymorphic variant

</td>
<td>
TyVrn of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; { t } &gt;&gt;

</td>
<td>
Record

</td>
<td>
TyRec of Loc.t and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t : t &gt;&gt;

</td>
<td>
Field declaration

</td>
<td>
TyCol of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t; t &gt;&gt;

</td>
<td>
Semicolon-separated type list

</td>
<td>
TySem of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t, t &gt;&gt;

</td>
<td>
Comma-separated type list (class parameter list)

</td>
<td>
TyCom of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; [ t ] &gt;&gt;

</td>
<td>
Sum (variant) type

</td>
<td>
TySum of Loc.t and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t of t &gt;&gt;

</td>
<td>
constructor declaration

</td>
<td>
TyOf of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t and t &gt;&gt;

</td>
<td>
Constructor argument list

</td>
<td>
TyAnd of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t | t &gt;&gt;

</td>
<td>
"Or" pattern between types (variant constructor list)

</td>
<td>
TyOr of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; private t &gt;&gt;

</td>
<td>
Private type

</td>
<td>
TyPrv of Loc.t and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; mutable t &gt;&gt;

</td>
<td>
Mutable type

</td>
<td>
TyMut of Loc.t and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; ( t ) >> or <:ctyp< $tup:t$ &gt;&gt;

</td>
<td>
Tuple

</td>
<td>
TyTup of Loc.t and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t * t &gt;&gt;

</td>
<td>
list inside tuples

</td>
<td>
TySta of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; [ = t ] &gt;&gt;

</td>
<td>
exact polymorphic variant type

</td>
<td>
TyVrnEq of Loc.t and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; [ > t ] &gt;&gt;

</td>
`     `

<td>
open polymorphic variant type

</td>
`     `

<td>
TyVrnSup of Loc.t and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; [ < t ] &gt;&gt;

</td>
`     `

<td>
closed polymorphic variant type with no known tags

</td>
`     `

<td>
TyVrnInf of Loc.t and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; [ < t > t ] &gt;&gt;

</td>
`     `

<td>
closed polymorphic variant type with some known tags

</td>
`     `

<td>
TyVrnInfSup of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; t & t &gt;&gt;

</td>
`     `

<td>
conjuntive type in polymorphic variants

</td>
`     `

<td>
TyAmp of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; $t1$ of & $t2$ &gt;&gt;

</td>
`     `

<td>
Special (impossible) constructor (t1) that has both no arguments and
arguments compatible with t2 at the same time.

</td>
`     `

<td>
TyOfAmp of Loc.t and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; ( module \$mtyp:[mod\_type](#Module_types)\$ ) &gt;&gt;

</td>
`   `

<td>
module package type

</td>
`   `

<td>
TyPkg of Loc.t and [module\_type](#Module_types)

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; $anti:s$ &gt;&gt;

</td>
<td>
Antiquotation

</td>
<td>
TyAnt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
&lt;:ctyp&lt; $list:x$ &gt;&gt;

</td>
<td>
list of accumulated ctyps

</td>
<td>
depending on context, Ast.tyAnd\_of\_list, Ast.tySem\_of\_list,
Ast.tySta\_of\_list, Ast.tyOr\_of\_list, Ast.tyCom\_of\_list,
Ast.tyAmp\_of\_list

</td>
</tr>
</table>

#### Notes
- In a closed variant type <:ctyp< [ < \$t1\$ > \$t2\$ ] \>\> the
 type t2 must not be the empty type; use a TyVrnInf node in this
 case.
- Type conjuctions are stored in a TyAmp tree, use
 Camlp4Ast.list_of_ctyp and Camlp4Ast.tyAmp_of_list to convert
 from and to a list of types.
- Variant constructors with arguments and polymorphic variant
 constructors with arguments are both represented with a TyOf node.
 For variant types the first TyOf type is an uppercase identifier
 \(TyId\), for polymorphic variant types it is an TyVrn node.
- Constant variant constructors are simply represented as uppercase
 identifiers \(TyId\). Constant polymorphic variant constructors take a
 TyVrn node.

## Patterns

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:patt< >>

</td>
<td>
Empty pattern

</td>
<td>
PaNil of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:patt< \$id:i\$ >>

</td>
<td>
Identifier

</td>
<td>
PaId of Loc.t and ident

</td>
</tr>
` `

<tr>
<td>
<:patt< \$lid:i\$ >>

</td>
<td>
</td>
<td>
PaId (\_, IdLid (\_, i))

</td>
</tr>
` `

<tr>
<td>
<:patt< \$uid:i\$ >>

</td>
<td>
</td>
<td>
PaId (\_, IdUid (\_, i))

</td>
</tr>
` `

<tr>
<td>
<:patt< ( p as p ) >>

</td>
<td>
Alias

</td>
<td>
PaAli of Loc.t and patt and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< \$anti:s\$ >>

</td>
<td>
Antiquotation

</td>
<td>
PaAnt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:patt< \_ >>

</td>
<td>
Wildcard

</td>
<td>
PaAny of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:patt< p p >>

</td>
<td>
Application

</td>
<td>
PaApp of Loc.t and patt and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< [| p |] >>

</td>
<td>
Array

</td>
<td>
PaArr of Loc.t and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< p, p >>

</td>
<td>
Comma-separated pattern list

</td>
<td>
PaCom of Loc.t and patt and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< p; p >>

</td>
<td>
Semicolon-separated pattern list

</td>
<td>
PaSem of Loc.t and patt and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< \$chr:c\$ >>

</td>
<td>
Character

</td>
<td>
PaChr of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:patt< \$int:i\$ >>

</td>
<td>
Integer

</td>
<td>
PaInt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:patt< \$int32:i\$ >>

</td>
<td>
Int32

</td>
<td>
PaInt32 of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:patt< \$int64:i\$ >>

</td>
<td>
Int64

</td>
<td>
PaInt64 of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:patt< \$nativeint:i\$ >>

</td>
<td>
NativeInt

</td>
<td>
PaNativeInt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:patt< \$flo:f\$ >>

</td>
<td>
Float

</td>
<td>
PaFlo of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:patt< \~s >> <:patt< \~s:p >>

</td>
<td>
Label

</td>
<td>
PaLab of Loc.t and string and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< ?s >> <:patt< ?s:(p) >>

</td>
<td>
Optional label

</td>
<td>
PaOlb of Loc.t and string and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< ?s:(p = e) >> <:patt< ?(p = e) >>

</td>
<td>
Optional label with default value

</td>
<td>
PaOlbi of Loc.t and string and patt and expr

</td>
</tr>
` `

<tr>
<td>
<:patt< p | p >>

</td>
<td>
Or

</td>
<td>
PaOrp of Loc.t and patt and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< p .. p >>

</td>
<td>
Pattern range

</td>
<td>
PaRng of Loc.t and patt and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< { p } >>

</td>
<td>
Record

</td>
<td>
PaRec of Loc.t and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< i = p >>

</td>
<td>
Equality

</td>
<td>
PaEq of Loc.t and ident and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< \$str:s\$ >>

</td>
<td>
String

</td>
<td>
PaStr of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:patt< ( \$tup:p\$ ) >>

</td>
<td>
Tuple

</td>
<td>
PaTup of Loc.t and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< (p : t) >>

</td>
<td>
Type constraint

</td>
<td>
PaTyc of Loc.t and patt and ctyp

</td>
</tr>
` `

<tr>
<td>
<:patt< \#i >>

</td>
<td>
variant abbreviation

</td>
<td>
PaTyp of Loc.t and ident

</td>
</tr>
` `

<tr>
<td>
<:patt< \`s >>

</td>
<td>
Polymorphic variant

</td>
<td>
PaVrn of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:patt< \$list:x\$ >>

</td>
<td>
list of accumulated patts

</td>
<td>
depending on context, Ast.paCom\_of\_list, Ast.paSem\_of\_list

</td>
</tr>
` `

<tr>
<td>
<:patt< lazy p >>

</td>
<td>
lazy pattern

</td>
<td>
PaLaz of Loc.t and patt

</td>
</tr>
` `

<tr>
<td>
<:patt< (module m) >>

</td>
<td>
package pattern

</td>
<td>
PaMod of Loc.t and string

</td>
</tr>
</table>

#### Notes
- Tuple elements are wrapped in a PaCom tree. The utility functions
 Camlp4Ast.paCom_of_list and Camlp4Ast.list_of_patt convert from
 and to a list of tuple elements.
- The pattern \(module m : pkg_typ\) is syntactic sugar for a package
 pattern wrapped in PaTyc node.

## Expressions

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:expr< >>

</td>
<td>
Empty expression

</td>
<td>
ExNil of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:expr< \$id:i\$ >>

</td>
<td>
Identifier

</td>
<td>
ExId of Loc.t and ident

</td>
</tr>
` `

<tr>
<td>
<:expr< \$lid:i\$ >>

</td>
<td>
</td>
<td>
ExId (\_, IdLid (\_, i))

</td>
</tr>
` `

<tr>
<td>
<:expr< \$uid:i\$ >>

</td>
<td>
</td>
<td>
ExId (\_, IdUid (\_, i))

</td>
</tr>
` `

<tr>
<td>
<:expr< \$e\$.\$e\$ >>

</td>
<td>
Access in module

</td>
<td>
ExAcc of Loc.t and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$anti:s\$ >>

</td>
<td>
Antiquotation

</td>
<td>
ExAnt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:expr< \$e1\$ \$e2\$ >>

</td>
<td>
Application

</td>
<td>
ExApp of Loc.t and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$e1\$.(\$e2\$) >>

</td>
<td>
Array access

</td>
<td>
ExAre of Loc.t and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< [| \$e\$ |] >>

</td>
<td>
Array declaration

</td>
<td>
ExArr of Loc.t and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$e1\$; \$e2\$ >>

</td>
<td>
Semicolon-separated expression list

</td>
<td>
ExSem of Loc.t and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< assert False >>

</td>
<td>
assert False

</td>
<td>
ExAsf of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:expr< assert \$e\$ >>

</td>
<td>
assert e

</td>
<td>
ExAsr of Loc.t and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$e1\$ := \$e2\$ >>

</td>
<td>
Assignment

</td>
<td>
ExAss of Loc.t and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$chr:c\$ >>

</td>
<td>
Character

</td>
<td>
ExChr of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:expr< \$\`chr:c\$ >>

</td>
<td>
</td>
<td>
ExChr (\_, Char.escaped c)

</td>
</tr>
` `

<tr>
<td>
<:expr< (\$e\$ : \$t\$) >> <:expr< (\$e\$ : \$t1\$ :> \$t2\$)
>>

</td>
<td>
Coercion

</td>
<td>
ExCoe of Loc.t and expr and ctyp and ctyp

</td>
</tr>
` `

<tr>
<td>
<:expr< \$flo:f\$ >>

</td>
<td>
Float

</td>
<td>
ExFlo of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:expr< \$\`flo:f\$ >>

</td>
<td>
</td>
<td>
ExFlo (\_, string\_of\_float f)

</td>
</tr>
` `

<tr>
<td>
<:expr< for \$s\$ = \$e1\$ to/downto \$e2\$ do { \$e\$ } >>

</td>
<td>
For loop

</td>
<td>
ExFor of Loc.t and string and expr and expr and meta\_bool and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< fun [ \$a\$ ] >>

</td>
<td>
Function with match case

</td>
<td>
ExFun of Loc.t and match\_case

</td>
</tr>
` `

<tr>
<td>
<:expr< if \$e1\$ then \$e2\$ else \$e3\$ >>

</td>
<td>
if/then/else

</td>
<td>
ExIfe of Loc.t and expr and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$int:i\$ >>

</td>
<td>
Int

</td>
<td>
ExInt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:expr< \$\`int:i\$ >>

</td>
<td>
</td>
<td>
ExInt (\_, string\_of\_int i)

</td>
</tr>
` `

<tr>
<td>
<:expr< \$int32:i\$ >>

</td>
<td>
Int32

</td>
<td>
ExInt32 of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:expr< \$\`int32:i\$ >>

</td>
<td>
</td>
<td>
ExInt32 (\_, Int32.to\_string i)

</td>
</tr>
` `

<tr>
<td>
<:expr< \$int64:i\$ >>

</td>
<td>
Int64

</td>
<td>
ExInt64 of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:expr< \$\`int64:i\$ >>

</td>
<td>
</td>
<td>
ExInt64 (\_, Int64.to\_string i)

</td>
</tr>
` `

<tr>
<td>
<:expr< \$nativeint:i\$ >>

</td>
<td>
NativeInt

</td>
<td>
ExNativeInt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:expr< \$\`nativeint:i\$ >>

</td>
<td>
</td>
<td>
ExNativeInt (\_, NativeInt.to\_string i)

</td>
</tr>
` `

<tr>
<td>
<:expr< \~ \$s\$ >> <:expr< \~ \$s\$ : \$e\$ >>

</td>
<td>
Label argument with/without expression

</td>
<td>
ExLab of Loc.t and string and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< lazy \$e\$ >>

</td>
<td>
Lazy evaluation

</td>
<td>
ExLaz of Loc.t and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< let \$b\$ in \$e\$ >> <:expr< let rec \$b\$ in \$e\$ >>

</td>
<td>
Let statement with/without recursion

</td>
<td>
ExLet of Loc.t and meta\_bool and binding and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< let module \$s\$ = \$me\$ in \$e\$ >>

</td>
<td>
"Let module in" construct

</td>
<td>
ExLmd of Loc.t and string and module\_expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< match \$e\$ with [ \$a\$ ] >>

</td>
<td>
Match case

</td>
<td>
ExMat of Loc.t and expr and match\_case

</td>
</tr>
` `

<tr>
<td>
<:expr< new \$id:i\$ >>

</td>
<td>
New object

</td>
<td>
ExNew of Loc.t and ident

</td>
</tr>
` `

<tr>
<td>
<:expr< object ((\$p\$))? (\$cst\$)? end >>

</td>
<td>
Object declaration

</td>
<td>
ExObj of Loc.t and patt and class\_str\_item

</td>
</tr>
` `

<tr>
<td>
<:expr< ? \$s\$ >> <:expr< ? \$s\$: \$e\$ >>

</td>
<td>
Optional label

</td>
<td>
ExOlb of Loc.t and string and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< {< \$b\$ >} >>

</td>
<td>
Overloading

</td>
<td>
ExOvr of Loc.t and rec\_binding

</td>
</tr>
` `

<tr>
<td>
<:expr< { \$b\$ } >> <:expr< { (\$e\$) with \$b\$ } >>

</td>
<td>
Record

</td>
<td>
ExRec of Loc.t and rec\_binding and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< do { \$e\$ } >> or <:expr< \$seq:e\$ >>

</td>
<td>
Sequence with "do" statement

</td>
<td>
ExSeq of Loc.t and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$e\$ \# \$s\$ >>

</td>
<td>
Method call

</td>
<td>
ExSnd of Loc.t and expr and string

</td>
</tr>
` `

<tr>
<td>
<:expr< \$e\$.[ \$e\$ ] >>

</td>
<td>
String access

</td>
<td>
ExSte of Loc.t and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$str:s\$ >>

</td>
<td>
String

</td>
<td>
ExStr of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:expr< \$\`str:s\$ >>

</td>
<td>
</td>
<td>
ExStr (\_, Ast.safe\_string\_escaped s)

</td>
</tr>
` `

<tr>
<td>
<:expr< try \$e\$ with [ \$a\$ ] >>

</td>
<td>
"Try .. with" construct

</td>
<td>
ExTry of Loc.t and expr and match\_case

</td>
</tr>
` `

<tr>
<td>
<:expr< ( \$tup:e\$ ) >>

</td>
<td>
Tuple

</td>
<td>
ExTup of Loc.t and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$e\$, \$e\$ >>

</td>
<td>
Comma-separated expression list

</td>
<td>
ExCom of Loc.t and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< (\$e\$ : \$t\$) >>

</td>
<td>
Type constraint

</td>
<td>
ExTyc of Loc.t and expr and ctyp

</td>
</tr>
` `

<tr>
<td>
<:expr< \` \$s\$ >>

</td>
<td>
Polymorphic variant

</td>
<td>
ExVrn of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:expr< while \$e1\$ do { \$e2\$ } >>

</td>
<td>
"While .. do" constraint

</td>
<td>
ExWhi of Loc.t and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:expr< \$\`bool:b\$ >>

</td>
<td>
bool

</td>
<td>
ExId (\_, (IdUid (\_, (if x then "True" else "False"))))

</td>
</tr>
` `

<tr>
<td>
<:expr< \$list:x\$ >>

</td>
<td>
list of accumulated exprs

</td>
<td>
depending on context, Ast.exCom\_of\_list, Ast.exSem\_of\_list

</td>
</tr>
</table>

## Module types
` module_type, mt ::=`<br />`   | (* empty *)`<br />`   | ident`<br />`   | functor (s : mt) -> mt`<br />`   | 's`<br />`   | sig sg end`<br />`   | mt with wc`<br />`   | $s$`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:module\_type< \$id:[ident](#Identifiers)\$ >>

</td>
`   `

<td>
named module type

</td>
`   `

<td>
MtId of Loc.t and ident

</td>
</tr>
` `

<tr>
<td>
<:module\_type< functor ( \$uid:id\$ : \$mtyp:mta\$ ) -> \$mtyp:mtr\$
>>

</td>
`   `

<td>
functor type

</td>
`   `

<td>
MtFun of Loc.t and id and mta and mtr

</td>
</tr>
` `

<tr>
<td>
<:module\_type< \$mtyp:mt\$ with
\$with\_constr:[with\_contr](#With_constraints)\$ >>

</td>
`   `

<td>
with constraint

</td>
`   `

<td>
MtWit of Loc.t and mt and with\_constr

</td>
</tr>
` `

<tr>
<td>
<:module\_type< sig \$sigi:[sig\_items](#Signature_items)\$
end >>

</td>
`   `

<td>
signature

</td>
`   `

<td>
MtSig of Loc.t and sig\_items

</td>
</tr>
` `

<tr>
<td>
<:module\_type< module type of
\$mexp:[mexp](#Module_expressions) >>

</td>
`   `

<td>
module type of structure

</td>
`   `

<td>
MtOf of Loc.t and [module\_expression](#Module_expressions)

</td>
</tr>
` `

<tr>
<td>
<:module\_type< ' \$id\$ >>

</td>
`   `

<td>
abstract module type (revised only)

</td>
`   `

<td>
MtQuo of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:module\_type< >>

</td>
`   `

<td>
empty module type

</td>
`   `

<td>
MtNil of Loc.t

</td>
</tr>
</table>

#### Notes
- Several with-constraints are stored in an WcAnd tree. Use
 Ast.wcAnd_of_list and Ast.list_of_with_constr to convert from
 and to a list of with-constraints.
- Several signature items are stored in an SgSem tree. Use
 Ast.sgSem_of_list and Ast.list_of_sig_item to convert from and
 to a list of signature items.
- Abstract module types \(in signatures\) have apparently different
 representations. When parsing original syntax the empty module type
 is used, the revised parser uses a type variable 'a \(node MtQuo\).

## Signature items
` sig_item, sg ::=`<br />`   | (* empty *)`<br />`   | class cict`<br />`   | class type cict`<br />`   | sg ; sg`<br />`   | #s`<br />`   | #s e`<br />`   | exception t`<br />`   | external s : t = s ... s`<br />`   | include mt`<br />`   | module s : mt`<br />`   | module rec mb`<br />`   | module type s = mt`<br />`   | open i`<br />`   | type t`<br />`   | value s : t`<br />`   | $s$`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:sig\_item< exception \$typ:[type](#Types)\$ >>

</td>
`   `

<td>
exception declaration

</td>
`   `

<td>
SgExc of Loc.t and type

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< external \$lid:id\$ : \$typ:[type](#Types)\$ =
\$str\_list:string\_list\$ >>

</td>
`   `

<td>
external declaration

</td>
`   `

<td>
SgExt of Loc.t and id and type and string\_list

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< module \$uid:id\$ :
\$mtyp:[mod\_type](#Module_types)\$ >>

</td>
`   `

<td>
module/functor decl

</td>
`   `

<td>
SgMod of Loc.t and id and mod\_type

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< module rec
\$module\_binding:[module\_binding](#Recursive_module_bindings)\$
>>

</td>
`   `

<td>
recursive module decl

</td>
`   `

<td>
SgRecMod of Loc.t and
[module\_binding](#Recursive_module_bindings)

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< module type \$uid:id\$ =
\$mtyp:[mod\_type](#Module_types)\$ >>

</td>
`   `

<td>
module type declaration

</td>
`   `

<td>
SgMty of Loc.t and id and mod\_type

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< type \$typ:[type](#Types)\$>>

</td>
`   `

<td>
type declaration

</td>
`   `

<td>
SgTyp of Loc.t and type

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< type \$lid:id\$ \$p1\$ ... \$pn\$ = \$t\$ constraint
\$c1l\$ = \$c1r\$ ... constraint \$cnl\$ = \$cnr\$ >>

</td>
`   `

<td>
type declaration

</td>
`   `

<td>
SgTyp of Loc.t and (TyDcl of Loc.t and id and [p1;...;pn] and t and
[(c1l, c1r); ... (cnl, cnr)])

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< value \$lid:id\$ : \$typ:[type](#Types)\$ >>

</td>
`   `

<td>
value/function declaration

</td>
`   `

<td>
SgVal of Loc.t and id and type

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< class \$typ:[class\_type](#Class_types)\$ >>

</td>
`   `

<td>
class declaration

</td>
`   `

<td>
SgCls of Loc.t and class\_type

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< class type \$typ:[class\_type](#Class_types)\$
>>

</td>
`   `

<td>
class type declaration

</td>
`   `

<td>
SgClt of Loc.t and class\_type

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< open \$id:ident\$ >>

</td>
`   `

<td>
open module

</td>
`   `

<td>
SgOpn of Loc.t and [ident](#Identifiers)

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< include \$mtyp:[mtyp](#Module_types)\$ >>

</td>
`   `

<td>
include signature

</td>
`   `

<td>
SgInc of Loc.t and [mod\_type](#Module_types)

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< \$\_\$ ; \$\_\$ >>

</td>
`   `

<td>
signature item list

</td>
`   `

<td>
SgSem of Loc.t and sig\_item and sig\_item

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< >>

</td>
`   `

<td>
empty signature

</td>
`   `

<td>
SgNil of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< \# \$lid:\_\$ \$exp:\_\$ >>

</td>
`   `

<td>
top level directive

</td>
`   `

<td>
SgDir of Loc.t and string and [expr](#Expressions)

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< \$anti:anti\$ >>

</td>
`   `

<td>
anti quotation

</td>
`   `

<td>
SgAnt of Loc.t and string

</td>
</tr>
</table>

#### Syntactic Sugar

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
Expansion

</th>
</tr>
` `

<tr>
<td>
<:sig\_item< module \$uid:mid\$ ( \$uid:arg\$ :
\$mtyp:[arg\_type](#Module_types)\$ ) :
\$mtyp:[res\_type](#Module_types)\$ >>

</td>
`   `

<td>
functor declaration

</td>
`   `

<td>
<:sig\_item< module \$uid:mid\$ : functor ( \$uid:arg\$ :
\$mtyp:[arg\_type](#Module_types)\$ ) ->
\$mtyp:[res\_type](#Module_types)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< module type \$uid:id\$ >>

</td>
`   `

<td>
abstract module type

</td>
`   `

<td>
<:sig\_item< module type \$uid:id\$ = \$mtyp:<:module\_type< >>\$
>>

</td>
</tr>
` `

<tr>
<td>
<:sig\_item< \# \$id\$ >>

</td>
`   `

<td>
directive without arguments

</td>
`   `

<td>
<:sig\_item< \# \$id\$ \$exp:<:expr< >>\$ >>

</td>
</tr>
</table>

#### Notes
- An exception is treated like a single type constructor. For
 exception declarations the type should be either a type identifier
 \(TyId\) or a type constructor \(TyOf\).
- Abstract module type declarations \(i.e., module type declarations
 without equation\) are represented with the empty module type.
- Mutually recursive type declarations \(separated by and\) are stored
 in a TyAnd tree. Use Ast.list_of_ctyp and Ast.tyAnd_of_list to
 convert to and from a list of type declarations.
- The quotation parser for types \(<:ctyp< ... \>\>\) does not parse
 type declarations. Type declarations must therefore be embedded in a
 sig_item or str_item quotation.
- There seems to be no antiquotation syntax for a list of type
 parameters and a list of constraints inside a type declaration. The
 existing form can only be used for a fixed number of type parameters
 and constraints.
- Complete class and class type declarations \(including name and type
 parameters\) are stored as [class types](#Class_types).
- Several "and" separated class or class type declarations are stored
 in a CtAnd tree, use Ast.list_of_class_type and
 Ast.ctAnd_of_list to convert to and from a list of class types.
- Directives without arguments have an empty expression in their
 expression slot.

## With constraints
` with_constraint, with_constr, wc ::=`<br />`   | wc and wc`<br />`   | type t = t`<br />`   | module i = i`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:with\_constr< \$with\_constr:wc1\$ and \$with\_constr:wc2\$ >>

</td>
`   `

<td>
constraint list

</td>
`   `

<td>
WcAnd of Loc.t and wc1 and wc2

</td>
</tr>
` `

<tr>
<td>
<:with\_constr< type \$typ:[type\_1](#Types)\$ =
\$typ:[type\_2](#Types)\$ >>

</td>
`   `

<td>
type constraint

</td>
`   `

<td>
WcTyp of Loc.t and type\_1 and type\_2

</td>
</tr>
` `

<tr>
<td>
<:with\_constr< module \$id:[ident\_1](#Identifiers)\$ =
\$id:[ident\_2](#Identifiers)\$ >>

</td>
`   `

<td>
module constraint

</td>
`   `

<td>
WcMod of Loc.t and ident\_1 and ident\_2

</td>
</tr>
</table>

#### Notes
- Several with-constraints are stored in an WcAnd tree. Use
 Ast.wcAnd_of_list and Ast.list_of_with_constr to convert from
 and to a list of with-constraints.

## Bindings
` binding, bi ::=`<br />`   | bi and bi`<br />`   | p = e`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:binding< \$b1\$ and \$b2\$ >>

</td>
`   `

<td>
simultaneous binding

</td>
`   `

<td>
BiAnd of Loc.t and b1 and b2

</td>
</tr>
` `

<tr>
<td>
<:binding< \$pat:[pattern\$](#Patterns) =
\$exp:[expression\$](#Expressions) >>

</td>
`   `

<td>
value binding

</td>
`   `

<td>
BiEq of Loc.t and pattern and expression

</td>
</tr>
</table>

#### Syntactic Sugar

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
Expansion

</th>
</tr>
` `

<tr>
<td>
<:binding< \$pat:f\$ \$pat:x\$ = \$exp:ex\$ >>

</td>
`   `

<td>
simple function binding

</td>
`   `

<td>
<:binding< \$pat:f\$ = fun \$pat:x\$ -> \$exp:ex\$ >>

</td>
</tr>
` `

<tr>
<td>
<:binding< \$pat:p\$ : \$typ:[type](#Types)\$ = \$exp:ex\$
>>

</td>
`   `

<td>
typed binding

</td>
`   `

<td>
<:binding< \$pat:p\$ = ( \$exp:ex\$ : \$typ:type\$ ) >>

</td>
</tr>
` `

<tr>
<td>
<:binding< \$pat:p\$ :> \$typ:[type](#Types)\$ =
\$exp:ex\$ >>

</td>
`   `

<td>
coercion binding

</td>
`   `

<td>
<:binding< \$pat:p\$ = ( \$exp:ex\$ :> \$typ:type\$ ) >>

</td>
</tr>
</table>

#### Notes
- The utility functions Camlp4Ast.biAnd_of_list and
 Camlp4Ast.list_of_bindings convert between the BiAnd tree of
 parallel bindings and a list of bindings.
- The utility functions Camlp4Ast.binding_of_pel and
 pel_of_binding convert between the BiAnd tree and a pattern \*
 expression list.

## Record bindings
` record_binding, rec_binding, rb ::=`<br />`   | rb ; rb`<br />`   | x = e`<br />` `

## Recursive module bindings
` module_binding, mb ::=`<br />`   | (* empty *)`<br />`   | mb and mb`<br />`   | s : mt = me`<br />`   | s : mt`<br />`   | $s$`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:module\_binding< >>

</td>
`   `

<td>
empty recursive binding

</td>
`   `

<td>
MbNil of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:module\_binding< \$module\_binding:\_\$ and \$module\_binding:\_\$
>>

</td>
`   `

<td>
recursive module sequence

</td>
`   `

<td>
MbAnd of Loc.t and module\_binding\_1 and module\_binding\_2

</td>
</tr>
` `

<tr>
<td>
<:module\_binding< \$name\$ :
\$mtyp:[mtyp](#Module_types)\$ =
\$mexp:[mexp](#Module_expressions)\$ >>

</td>
`   `

<td>
recursive module definition

</td>
`   `

<td>
MbColEq of Loc.t and string and [mod\_type](#Module_types)
and [mod\_ex](#Module_expressions)

</td>
</tr>
` `

<tr>
<td>
<:module\_binding< \$name\$ :
\$mtyp:[mtyp](#Module_types)\$ >>

</td>
`   `

<td>
recursive module specification

</td>
`   `

<td>
MbCol of Loc.t and string and [mod\_type](#Module_type)

</td>
</tr>
` `

<tr>
<td>
<:module\_binding< \$anti:\_\$ >>

</td>
`   `

<td>
Antiquotation

</td>
`   `

<td>
MbAnt of Loc.t and string

</td>
</tr>
</table>

#### Notes
- This type is used for both recursive module definitions and
 recursive module specifications. Probably, MbColEq nodes are only
 valid in definitions while MbCol nodes are only valid in
 specifications.
- Several recursive module definitions or module specifications are
 stored in an MbAnd tree. Use Camlp4Ast.list_of_module_binding and
 Camlp4Ast.mbAnd_of_list to convert to and from lists.

## Match cases
` match_case, mc ::=`<br />`   | (* empty *)`<br />`   | mc | mc`<br />`   | p when e -> e`<br />`   | p -> e           (* a sugar for << p when e1 -> e2 >> where e1 is the empty expression *)`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:match\_case< >>

</td>
`   `

<td>
Empty match case

</td>
`   `

<td>
McNil of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:match\_case< \$mc1\$ | \$mc2\$ >>

</td>
`   `

<td>
Or-separated match cases

</td>
`   `

<td>
McOr of Loc.t and match\_case and match\_case

</td>
</tr>
` `

<tr>
<td>
<:match\_case< \$p\$ -> \$e\$ >> or <:match\_case< \$p\$ when
\$e1\$ or \$e2\$ >>

</td>
`   `

<td>
Match case

</td>
`   `

<td>
McArr of Loc.t and patt and expr and expr

</td>
</tr>
` `

<tr>
<td>
<:match\_case< \$anti:mc\$ >>

</td>
`   `

<td>
Antiquotation

</td>
`   `

<td>
McAnt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:match\_case< \$list:mcs\$ >>

</td>
`   `

<td>
list of or-separated match cases

</td>
`   `

<td>
Ast.mcOr\_of\_list

</td>
</tr>
</table>

#### Notes
## Module expressions
` module_expression, module_expr, me ::=`<br />`   | (* empty *)`<br />`   | ident`<br />`   | me me`<br />`   | functor (s : mt) -> me`<br />`   | struct st end`<br />`   | (me : mt)`<br />`   | $s$`<br />`   | (value pexpr : ptype)`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:module\_expr< \$id:[mod\_ident](#Identifiers)\$ >>

</td>
`   `

<td>
functor application / submodule path

</td>
`   `

<td>
MeId of Loc.t and mod\_ident

</td>
</tr>
` `

<tr>
<td>
<:module\_expr< \$mexp:me1\$ \$mexp:me2\$ >>

</td>
`   `

<td>
functor application

</td>
`   `

<td>
MeApp of Loc.t and me1 and me2

</td>
</tr>
` `

<tr>
<td>
<:module\_expr< functor ( \$uid:id\$ :
\$mtyp:[mod\_type](#Module_types)\$ ) -> \$mexp:me\$ >>

</td>
`   `

<td>
functor abstraction

</td>
`   `

<td>
MeFun of Loc.t and id and mod\_type and me

</td>
</tr>
` `

<tr>
<td>
<:module\_expr< struct
\$stri:[str\_item](#Structure_items)\$ end >>

</td>
`   `

<td>
structure

</td>
`   `

<td>
MeStr of Loc.t and str\_item

</td>
</tr>
` `

<tr>
<td>
<:module\_expr< ( \$mexp:me\$ :
\$mtyp:[mod\_type](#Module_types)\$ ) >>

</td>
`   `

<td>
signature constraint

</td>
`   `

<td>
MeTyc of Loc.t and me and mod\_type

</td>
</tr>
` `

<tr>
<td>
<:module\_expr< ( value \$exp:[expression](#Expressions)\$
) >>

</td>
`   `

<td>
module extraction

</td>
`   `

<td>
MePkg of Loc.t and expression

</td>
</tr>
` `

<tr>
<td>
<:module\_expr< \$anti:string\$ >>

</td>
`   `

<td>
antiquotation

</td>
`   `

<td>
MeAnt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:module\_expr< >>

</td>
`   `

<td>
empty module expression

</td>
`   `

<td>
MeNil of Loc.t

</td>
</tr>
</table>

#### Notes
- Inside a structure several structure items are packed into a StSem
 tree. Use Camlp4Ast.stSem_of_list and
 Camlp4Ast.list_of_str_item to convert from and to a list of
 structure items.
- The expression in a module extraction \(MePkg\) must be a type
 constraint with a package type. Internally the syntactic class of
 module types is used for package types.

#### Syntactic Sugar

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
Expansion

</th>
</tr>
` `

<tr>
<td>
<:module\_expr< ( value \$exp:expression\$ : \$mtyp:mod\_type\$ ) >>

</td>
`   `

<td>
module extraction with type

</td>
`   `

<td>
<:module\_expr< ( value \$exp: <:expr< (\$exp:expression\$ : (module
\$mtyp:mod\_type\$ ) ) >> \$ ) >>

</td>
</tr>
</table>

## Structure items
` structure_item, str_item, st ::=`<br />`   | (* empty *)`<br />`   | class cice`<br />`   | class type cict`<br />`   | st ; st`<br />`   | #s`<br />`   | #s e`<br />`   | exception t or exception t = i`<br />`   | e`<br />`   | external s : t = s ... s`<br />`   | include me`<br />`   | module s = me`<br />`   | module rec mb`<br />`   | module type s = mt`<br />`   | open i`<br />`   | type t`<br />`   | value b or value rec bi`<br />`   | $s$`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:str\_item< value \$rec:r\$ \$[binding](#Bindings)\$ >>

</td>
<td>
general top level binding

</td>
<td>
StVal of Loc.t and r and binding

</td>
</tr>
` `

<tr>
<td>
<:str\_item< value rec \$[binding](#Bindings)\$ >>

</td>
<td>
recursive top level binding

</td>
<td>
StVal of Loc.t and true and binding

</td>
</tr>
` `

<tr>
<td>
<:str\_item< value \$[binding](#Bindings)\$ >>

</td>
<td>
non-recursive top level binding

</td>
<td>
StVal of Loc.t and false and binding

</td>
</tr>
` `

<tr>
<td>
<:str\_item< exception \$typ:[type](#Types)\$ >>

</td>
`  `

<td>
Exception definition

</td>
`  `

<td>
StExc of Loc.t and type and None

</td>
</tr>
` `

<tr>
<td>
<:str\_item< exception \$typ:[type](#Types)\$ =
\$id:ident\$>>

</td>
`  `

<td>
Exception alias

</td>
`  `

<td>
StExc of Loc.t and type and Some ident

</td>
</tr>
` `

<tr>
<td>
<:str\_item< external \$lid:id\$ : \$typ:[type](#Types)\$ =
\$str\_list:string\_list\$ >>

</td>
`  `

<td>
external declaration

</td>
`  `

<td>
StExt of Loc.t and id and string\_list

</td>
</tr>
` `

<tr>
<td>
<:str\_item< module \$uid:id\$ =
\$mexp:[mod\_expr](#Module_expressions)\$ >>

</td>
`  `

<td>
module definition

</td>
`  `

<td>
StMod of Loc.t and id and mod\_expr

</td>
</tr>
` `

<tr>
<td>
<:str\_item< module type \$uid:id\$ =
\$mtyp:[mod\_type](#Module_types)\$ >>

</td>
`  `

<td>
module type definition

</td>
`  `

<td>
StMty of Loc.t and id and mod\_type

</td>
</tr>
` `

<tr>
<td>
<:str\_item< type \$typ:[type](#Types)\$>>

</td>
`   `

<td>
type definition

</td>
`   `

<td>
StTyp of Loc.t and type

</td>
</tr>
` `

<tr>
<td>
<:str\_item< type \$lid:id\$ \$p1\$ ... \$pn\$ = \$t\$ constraint
\$c1l\$ = \$c1r\$ ... constraint \$cnl\$ = \$cnr\$ >>

</td>
`   `

<td>
type definition

</td>
`   `

<td>
StTyp of Loc.t and (TyDcl of Loc.t and id and [p1;...;pn] and t and
[(c1l, c1r); ... (cnl, cnr)])

</td>
</tr>
` `

<tr>
<td>
<:str\_item< class type \$typ:[class\_type](#Class_types)\$
>>

</td>
`   `

<td>
class type definition

</td>
`   `

<td>
StClt of Loc.t and class\_type

</td>
</tr>
` `

<tr>
<td>
<:str\_item< class
\$cdcl:[class\_expr](#Class_expressions)\$ >>

</td>
`   `

<td>
class definition

</td>
`   `

<td>
StCls of Loc.t and class\_expr

</td>
</tr>
` `

<tr>
<td>
<:str\_item< \$anti:anti\$ >>

</td>
`   `

<td>
antiquotation

</td>
`   `

<td>
StAnt of Loc.t and string

</td>
</tr>
` `

<tr>
<td>
<:str\_item< open \$id:[ident](#Identifiers)\$ >>

</td>
`   `

<td>
open

</td>
`   `

<td>
StOpn of Loc.t and [ident](#Identifiers)

</td>
</tr>
` `

<tr>
<td>
<:str\_item< module rec
\$module\_binding:[module\_binding](#Recursive_module_bindings)\$
>>

</td>
`   `

<td>
recursive modules

</td>
`   `

<td>
StRecMod of Loc.t and
[module\_binding](#Recursive_module_bindings)

</td>
</tr>
` `

<tr>
<td>
<:str\_item< include
\$mexp:[mod\_expr](#Module_expressions)\$ >>

</td>
`   `

<td>
include

</td>
`   `

<td>
StInc of Loc.t and [mod\_expr](#Module_expressions)

</td>
</tr>
` `

<tr>
<td>
<:str\_item< \$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
toplevel expression

</td>
`   `

<td>
StExp of Loc.t and [expr](#Expressions)

</td>
</tr>
` `

<tr>
<td>
<:str\_item< \# \$string\$ \$[expr](#Expressions)\$ >>

</td>
`   `

<td>
directive

</td>
`   `

<td>
StDir of Loc.t and string and [expr](#Expressions)

</td>
</tr>
` `

<tr>
<td>
<:str\_item< \$str\_item\_1\$ ; \$str\_item\_2\$ >>

</td>
`   `

<td>
structure item sequence

</td>
`   `

<td>
StSem of Loc.t and str\_item\_1 and str\_item\_2

</td>
</tr>
` `

<tr>
<td>
<:str\_item< >>

</td>
`   `

<td>
empty item

</td>
`   `

<td>
StNil of Loc.t

</td>
</tr>
</table>

#### Syntactic Sugar

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
Expansion

</th>
</tr>
` `

<tr>
<td>
<:str\_item< module \$uid:id\$ ( \$uid:p\$ :
\$mtyp:[mod\_type](#Module_types)\$ ) =
\$mexp:[mod\_expr](#Module_expressions)\$ >>

</td>
`   `

<td>
functor definition

</td>
`   `

<td>
<:str\_item< module \$uid:id\$ = functor ( \$uid:p\$ :
\$mtyp:[mod\_type](#Module_types)\$ ) ->
\$mexp:[mod\_expr](#Module_expressions)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:str\_item< module \$uid:id\$ :
\$mtyp:[mod\_type](#Module_types) =
\$mexp:[mod\_expr](#Module_expressions)\$ >>

</td>
`   `

<td>
signature constraint

</td>
`   `

<td>
<:str\_item< module \$uid:id\$ =
(\$mexp:[mod\_expr](#Module_expressions)\$ :
\$mtyp:[mod\_type](#Module_types) ) >>

</td>
</tr>
` `

<tr>
<td>
<:str\_item< type t >>

</td>
`   `

<td>
abstract type

</td>
`   `

<td>
<:str\_item< type t = \$<:ctyp< >>\$ >>

</td>
</tr>
` `

<tr>
<td>
<:str\_item< \# \$id\$ >>

</td>
`   `

<td>
directive without arguments

</td>
`   `

<td>
<:str\_item< \# \$a\$ \$<:expr< >>\$ >>

</td>
</tr>
</table>

#### Notes
- A whole compilation unit or the contents of a structure is given as
 *one* structure item in the form of a StSem tree. The utility
 functions Camlp4Ast.stSem_of_list and
 Camlp4Ast.list_of_str_item convert from and to a list of
 structure items.
- An exception is treated like a single type constructor. For
 exception definitions the type should be either a type identifier
 \(TyId\) or a type constructor \(TyOf\). For execption aliases it should
 only be a type identifier \(TyId\).
- Abstract types are represented with the empty type.
- Mutually recursive type definitions \(separated by and\) are stored in
 a TyAnd tree. Use Ast.list_of_ctyp and Ast.tyAnd_of_list to
 convert to and from a list of type definitions.
- The quotation parser for types \(<:ctyp< ... \>\>\) does not parse
 type declarations. Type definitions must therefore be embedded in a
 sig_item or str_item quotation.
- There seems to be no antiquotation syntax for a list of type
 parameters and a list of constraints inside a type definition. The
 existing form can only be used for a fixed number of type parameters
 and constraints.
- Complete class type definitions \(including name and type parameters\)
 are stored as class types.
- Several "and" separated class type definitions are stored in a CtAnd
 tree, use Ast.list_of_class_type and Ast.ctAnd_of_list to
 convert to and from a list of class types.
- Several "and" separated classes are stored in a CeAnd tree, use
 Ast.list_of_class_expr and Ast.ceAnd_of_list to convert to and
 from a list of class expressions.
- Several "and" separated recursive modules are stored in a MbAnd
 tree, use Ast.list_of_module_binding and Ast.mbAnd_of_list to
 convert to and from a list of module bindings.
- Directives without argument are represented with the empty
 expression argument.

## Class types
Besides class types, ast nodes of this type are used to describe class
type definitions \(in structures and signatures\) and class declarations
\(in signatures\).

` class_type, ct ::=`<br />`   | (* empty *)`<br />`   | (virtual)? i ([ t ])?`<br />`   | [t] -> ct`<br />`   | object (t) csg end`<br />`   | ct and ct`<br />`   | ct : ct`<br />`   | ct = ct`<br />`   | $s$`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:class\_type< \$decl\$ : \$ctyp:ct\$ >>

</td>
`   `

<td>
class declaration as in "class c : object .. end" in a signature

</td>
`   `

<td>
CtCol of Loc.t and decl and ct

</td>
</tr>
` `

<tr>
<td>
<:class\_type< \$decl\$ = \$ctyp:ct\$ >>

</td>
`   `

<td>
class type declaration/definition as in "class type c = object .. end"

</td>
`   `

<td>
CtEq of Loc.t and decl and ct

</td>
</tr>
` `

<tr>
<td>
<:class\_type< \$ct1\$ and \$ct2\$ >>

</td>
`   `

<td>
mutually recursive class types

</td>
`   `

<td>
CtAnd of Loc.t and ct1 and ct2

</td>
</tr>
` `

<tr>
<td>
<:class\_type< \$virtual:v\$ \$id:[ident](#Identifiers)\$ [
\$list:p\$ ] >>

</td>
`   `

<td>
instanciated class type / left hand side of a class declaration or class
type definition/declaration

</td>
`   `

<td>
CtCon of Loc.t and v and ident and p

</td>
</tr>
` `

<tr>
<td>
<:class\_type< [ \$typ:[type](#Types)\$ ] -> \$ctyp:ct\$
>>

</td>
`   `

<td>
class type valued function

</td>
`   `

<td>
CtFun of Loc.t and type and ct

</td>
</tr>
` `

<tr>
<td>
<:class\_type< object (\$typ:[self\_type](#Types)\$)
\$csg:[class\_sig\_item](#Class_signature_items)\$ end >>

</td>
`   `

<td>
class body type

</td>
`   `

<td>
CtSig of Loc.t and self\_type and class\_sig\_item

</td>
</tr>
</table>

#### Syntactic Sugar

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
Expansion

</th>
</tr>
` `

<tr>
<td>
<:class\_type< \$id:i\$ [ \$list:p\$] >>

</td>
`   `

<td>
instanciated class type / non-virtual class declaration

</td>
`   `

<td>
<:class\_type< \$virtual:Ast.BFalse\$ \$id:i\$ [ \$list:p\$] >>

</td>
</tr>
` `

<tr>
<td>
<:class\_type< \$virtual:v\$ \$id:i\$ >>

</td>
`   `

<td>
missing parameters/arguments

</td>
`   `

<td>
<:class\_type< \$virtual:v\$ \$id:i\$ [ \$<:ctyp< >>\$ ] >>

</td>
</tr>
` `

<tr>
<td>
<:class\_type< object \$x\$ end >>

</td>
`   `

<td>
class body type without self binding

</td>
`   `

<td>
<:class\_type< object (\$<:ctyp< >>\$) \$x\$ end >>

</td>
</tr>
</table>

#### Notes
- CtCon is used for possibly instanciated/parametrized class type
 identifiers. They appear on the left hand side of class declaration
 and class definitions or as reference to existing class types. In
 the latter case the virtual flag is probably irrelevant.
- Several type parameters/arguments are stored in a TyCom tree, use
 Ast.list_of_ctyp and Ast.tyCom to convert to and from list of
 parameters/arguments.
- An empty type parameter list and an empty type argument is
 represented with the empty type.
- The self binding in class body types is represented by a type
 expression. If the self binding is absent, the empty type expression
 \(<:ctype< \>\>\) is used.
- Several class signature items are stored in a CgSem tree, use
 Ast.list_of_class_sig_item and Ast.cgSem_of_list to convert to
 and from a list of class signature items.

## Class signature items
` class_signature_item, class_sig_item, csg ::=`<br />`   | (* empty *)`<br />`   | type t = t`<br />`   | csg ; csg`<br />`   | inherit ct`<br />`   | method s : t or method private s : t`<br />`   | value (virtual)? (mutable)? s : t`<br />`   | method virtual (mutable)? s : t`<br />`   | $s$`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:class\_sig\_item< >>

</td>
`   `

<td>
empty

</td>
`   `

<td>
CgNil of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:class\_sig\_item< constraint \$typ:[type\_1](#Types)\$ =
\$typ:[type\_2](#Types)\$ >>

</td>
`   `

<td>
type constraint

</td>
`   `

<td>
CgCtr of Loc.t and type\_1 and type\_2

</td>
</tr>
` `

<tr>
<td>
<:class\_sig\_item< \$csg:i1\$ ; \$csg:i2\$ >>

</td>
`   `

<td>
sequence

</td>
`   `

<td>
CgSem of Loc.t and i1 and i2

</td>
</tr>
` `

<tr>
<td>
<:class\_sig\_item< inherit
\$ctyp:[class\_type](#Class_types)\$ >>

</td>
`   `

<td>
inheritance

</td>
`   `

<td>
CgInh of Loc.t and class\_type

</td>
</tr>
` `

<tr>
<td>
<:class\_sig\_item< method \$private:pf\$ \$lid:id\$ :
\$typ:[type](#Types)\$ >>

</td>
`   `

<td>
non-virtual method

</td>
`   `

<td>
CgMeth of Loc.t and id and pf and type

</td>
</tr>
` `

<tr>
<td>
<:class\_sig\_item< value \$mutable:mf\$ \$virtual:vf\$ \$lid:id\$ :
\$typ:[type](#Types)\$ >>

</td>
`   `

<td>
value

</td>
`   `

<td>
CgVal of Loc.t and id and mf and vf and type

</td>
</tr>
` `

<tr>
<td>
<:class\_sig\_item< method virtual \$private:pf\$ \$lid:id\$ :
\$typ:[type](#Types)\$ >>

</td>
`   `

<td>
virtual method

</td>
`   `

<td>
CgVir of Loc.t and id and pf and type

</td>
</tr>
` `

<tr>
<td>
<:class\_sig\_item< \$anti:a\$ >>

</td>
`   `

<td>
Antiquotation?

</td>
`   `

<td>
CgAnt of Loc.t and a

</td>
</tr>
</table>

#### Syntactic Sugar

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
Expansion

</th>
</tr>
` `

<tr>
<td>
<:class\_sig\_item< type \$typ:[type\_1](#Types)\$ =
\$typ:[type\_2](#Types)\$ >>

</td>
`   `

<td>
type constraint

</td>
`   `

<td>
<:class\_sig\_item< constraint \$typ:[type\_1](#Types)\$ =
\$typ:[type\_2](#Types)\$ >>

</td>
</tr>
</table>

#### Notes
- The empty class signature item is used as a placeholder in empty
 class body types \(class type e = object end\).

## Class expressions
Ast nodes of this type are additionally used to describe whole \(mutually
recursive\) class definitions.

` class_expression, class_expr, ce ::=`<br />`   | (* empty *)`<br />`   | ce e`<br />`   | (virtual)? i ([ t ])?`<br />`   | fun p -> ce`<br />`   | let (rec)? bi in ce`<br />`   | object (p) (cst) end`<br />`   | ce : ct`<br />`   | ce and ce`<br />`   | ce = ce`<br />`   | $s$`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:class\_expr< >>

</td>
`   `

<td>
empty class expression

</td>
`   `

<td>
CeNil of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< \$cexp:ce\$ \$exp:[exp](#Expressions)\$ >>

</td>
`   `

<td>
application

</td>
`   `

<td>
CeApp of Loc.t and ce and exp

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< \$virtual:vf\$ \$id:[ident](#Identifiers)\$
[ \$typ:[type\_param](#Types)\$ ] >>

</td>
`   `

<td>
instanciated class / left hand side of class definitions

</td>
`   `

<td>
CeCon of Loc.t and vf and ident and type\_parem

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< fun \$pat:[pattern](#Patterns)\$ ->
\$cexp:ce\$ >>

</td>
`   `

<td>
class valued function

</td>
`   `

<td>
CeFun of Loc.t and pattern and ce

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< let \$rec:rf\$
\$binding:[binding](#Bindings)\$ in \$cexp:ce\$ >>

</td>
`   `

<td>
class let binding

</td>
`   `

<td>
CeLet of Loc.t and rf and binding and ce

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< object ( \$pat:[self\_binding](#Patterns)\$
) \$cst:[class\_str\_items](#Class_structure_items)\$ end
>>

</td>
`   `

<td>
class structure

</td>
`   `

<td>
CeStr of Loc.t and self\_binding and class\_str\_items

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< (\$cexp:ce\$ :
\$ctyp:[class\_type](#Class_types)\$) >>

</td>
`   `

<td>
type constraint

</td>
`   `

<td>
CeTyc of Loc.t and ce and class\_type

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< \$cexp:c1\$ and \$cexp:c2\$ >>

</td>
`   `

<td>
mutually recursive class definitions

</td>
`   `

<td>
CeAnd of Loc.t and c1 and c2

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< \$ci\$ = \$cexp:ce\$ >>

</td>
`   `

<td>
class definition as in class c = object .. end

</td>
`   `

<td>
CeEq of Loc.t and ci and ce

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< \$anti:a\$ >>

</td>
`   `

<td>
Antiquotation?

</td>
`   `

<td>
CeAnt of Loc.t and a

</td>
</tr>
</table>

#### Syntactic Sugar

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
Expansion

</th>
</tr>
` `

<tr>
<td>
<:class\_expr< \$id:id\$ [ \$tp\$ ] >>

</td>
`   `

<td>
non-virtual class / instanciated class

</td>
`   `

<td>
<:class\_expr< \$virtual:Ast.BFalse\$ \$id:id\$ [ \$tp\$ ] >>

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< \$virtual:vf\$ \$id:id\$ >>

</td>
`   `

<td>
no type parameters/argument

</td>
`   `

<td>
<:class\_expr< \$virtual:vf\$ \$id:id\$ [ \$<:ctyp< >>\$ ] >>

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< fun \$pat:p1\$ \$pat:p2\$ -> \$cexp:ce\$ >>

</td>
`   `

<td>
several arguments

</td>
`   `

<td>
<:class\_expr< fun \$pat:p1\$ -> fun \$pat:p2\$ -> \$cexp:ce\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< let \$binding:bi\$ in \$cexp:ce\$ >>

</td>
`   `

<td>
non recursive binding

</td>
`   `

<td>
<:class\_expr< let \$rec:Ast.BFalse\$ \$binding:bi\$ in \$cexp:ce\$
>>

</td>
</tr>
` `

<tr>
<td>
<:class\_expr< object \$cst:cst\$ end >>

</td>
`   `

<td>
missing self binding

</td>
`   `

<td>
<:class\_expr< object ( \$<:patt< >>\$ ) \$cst:cst\$ end >>

</td>
</tr>
</table>

#### Notes
- No type parameters or arguments in an instanciated class \(CeCon\) are
 represented with the empty type \(TyNil\).
- Several type parameters or arguments in an instanciated class
 \(CeCon\) are stored in a TyCom tree. Use Ast.list_of_ctyp and
 Ast.tyCom_of_list convert to and from a list of type parameters.
- There are three common cases for the self binding in a class
 structure:
    1. An absent self binding is represented by the empty pattern
 \(PaNil\).
    2. An identifier \(PaId\) binds the object.
    3. A typed pattern \(PaTyc\) consisting of an identifier and a type
 variable binds the object and the self type.
- More than one class structure item are stored in a CrSem tree. Use
 Ast.list_of_class_str_item and Ast.crSem_of_list to convert to
 and from a list of class items.

## Class structure items
` class_structure_item, class_str_item, cst ::=`<br />`   | (* empty *)`<br />`   | cst ; cst`<br />`   | type t = t`<br />`   | inherit(!)? ce (as s)?`<br />`   | initializer e`<br />`   | method(!)? (private)? s : t = e or method (private)? s = e`<br />`   | value(!)? (mutable)? s = e`<br />`   | method virtual (private)? s : t`<br />`   | value virtual (private)? s : t`<br />`   | $s$`


<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
AST

</th>
</tr>
` `

<tr>
<td>
<:class\_str\_item< >>

</td>
`   `

<td>
empty item

</td>
`   `

<td>
CrNil of Loc.t

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< \$i1\$ ; \$i2\$ >>

</td>
`   `

<td>
sequence

</td>
`   `

<td>
CrSem of Loc.t and i1 and i2

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< constraint \$typ:[type\_1](#Types)\$ =
\$typ:[type\_2](#Types)\$ >>

</td>
`   `

<td>
type constraint

</td>
`   `

<td>
CrCtr of Loc.t and type\_1 and type\_2

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< inherit \$!:override\$
\$cexp:[class\_exp](#Class_expressions)\$ as \$lid:id\$ >>

</td>
`   `

<td>
inheritance

</td>
`   `

<td>
CrInh of Loc.t and override\_flag and class\_exp and id

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< initializer
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
initializer

</td>
`   `

<td>
CrIni of Loc.t and expr

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< method \$!:override\$ \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
method (possibly polymorphic)

</td>
`   `

<td>
CrMth of Loc.t and string and override\_flag and private\_flag and
poly\_type

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< value \$!:override\$ \$mutable:mf\$ \$lid:id\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
instance variable

</td>
`   `

<td>
CrVal of Loc.t and string and override\_flag and mutable\_flag and expr

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< method virtual \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ >>

</td>
`   `

<td>
virtual method

</td>
`   `

<td>
CrVir of Loc.t and id and private\_flag and poly\_type

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< value virtual \$mutable:mf\$ \$lid:id\$ :
\$typ:[type](#Types)\$ >>

</td>
`   `

<td>
virtual instance variable

</td>
`   `

<td>
CrVvr of Loc.t and id and mutable\_flag and type

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< \$anti:a\$ >>

</td>
`   `

<td>
antiquotation?

</td>
`   `

<td>
CrAnt of Loc.t and a

</td>
</tr>
</table>

#### Syntactic Sugar

<table border="1" cellspacing="0" cellpadding="2" align="center">
` `

<tr>
<th>
Quotation

</th>
<th>
Signification

</th>
<th>
Expansion

</th>
</tr>
` `

<tr>
<td>
<:class\_str\_item< constraint \$typ:[type\_1](#Types)\$ =
\$typ:[type\_2](#Types)\$ >>

</td>
`   `

<td>
type constraint

</td>
`   `

<td>
<:class\_str\_item< type \$typ:[type\_1](#Types)\$ =
\$typ:[type\_2](#Types)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< inherit \$!:override\$
\$cexp:[class\_exp](#Class_expressions)\$ >>

</td>
`   `

<td>
superclass without binding

</td>
`   `

<td>
<:class\_str\_item< inherit \$!:override\$
\$cexp:[class\_exp](#Class_expressions)\$ as \$lid:""\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< inherit
\$cexp:[class\_exp](#Class_expressions)\$ as \$lid:lid\$ >>

</td>
`   `

<td>
superclass without override

</td>
`   `

<td>
<:class\_str\_item< inherit \$!:Ast.OvNil\$
\$cexp:[class\_exp](#Class_expressions)\$ as \$lid:lid\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< method \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
non-overriding method

</td>
`   `

<td>
<:class\_str\_item< method \$!:Ast.OvNil\$ \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< method \$private:pf\$ \$lid:id\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
monomorphic method

</td>
`   `

<td>
<:class\_str\_item< method \$private:pf\$ \$lid:id\$ : \$typ:<:ctyp<
>>\$ = \$exp:[expr](#Expressions)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< method \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
public method

</td>
`   `

<td>
<:class\_str\_item< method \$private:Ast.PrNil\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< method \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$
\$pat:[pattern](#Patterns)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
method arguments

</td>
`   `

<td>
<:class\_str\_item< method \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ = fun
\$pat:[pattern](#Patterns)\$ ->
\$exp:[expr](#Expressions)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< method \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ :
\$typ:[res\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
return type constraint

</td>
`   `

<td>
<:class\_str\_item< method \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ =
(\$exp:[expr](#Expressions)\$ :
\$typ:[res\_type](#Types)\$) >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< method \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ :>
\$typ:[res\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
return type coercion

</td>
`   `

<td>
<:class\_str\_item< method \$private:pf\$ \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ =
(\$exp:[expr](#Expressions)\$ :>
\$typ:[res\_type](#Types)\$ ) >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< value \$mutable:mu\$ \$lid:id\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
non-overriding instance variable

</td>
`   `

<td>
<:class\_str\_item< value \$!:Ast.OvNil\$ \$mutable:mf\$ \$lid:id\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< value \$!:override\$ \$lid:id\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
immutable instance variable

</td>
`   `

<td>
<:class\_str\_item< value \$!:override\$ \$mutable:Ast.MuNil\$
\$lid:id\$ = \$exp:[expr](#Expressions)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< value \$!:override\$ \$mutable:mf\$ \$lid:id\$ :
\$typ:[res\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
type restriction

</td>
`   `

<td>
<:class\_str\_item< value \$!:override\$ \$mutable:mf\$ \$lid:id\$ =
(\$exp:[expr](#Expressions)\$ :
\$typ:[res\_type](#Types)\$) >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< value \$!:override\$ \$mutable:mf\$ \$lid:id\$ :>
\$typ:[res\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
simple value coercion

</td>
`   `

<td>
<:class\_str\_item< value \$!:override\$ \$mutable:mf\$ \$lid:id\$ =
(\$exp:[expr](#Expressions)\$ :>
\$typ:[res\_type](#Types)\$) >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< value \$!:override\$ \$mutable:mf\$ \$lid:id\$ :
\$typ:[expr\_type](#Types)\$ :>
\$typ:[res\_type](#Types)\$ =
\$exp:[expr](#Expressions)\$ >>

</td>
`   `

<td>
complete value coercion

</td>
`   `

<td>
<:class\_str\_item< value \$!:override\$ \$mutable:mf\$ \$lid:id\$ =
(\$exp:[expr](#Expressions)\$ :
\$typ:[expr\_type](#Types)\$ :>
\$typ:[res\_type](#Types)\$) >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< method virtual \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ >>

</td>
`   `

<td>
public virtual method

</td>
`   `

<td>
<:class\_str\_item< method \$private:Ast.PrNil\$ virtual \$lid:id\$ :
\$typ:[poly\_type](#Types)\$ >>

</td>
</tr>
` `

<tr>
<td>
<:class\_str\_item< value \$!:override\$ virtual \$lid:id\$ :
\$typ:[type](#Types)\$ >>

</td>
`   `

<td>
immutable virtual value

</td>
`   `

<td>
<:class\_str\_item< value \$!:override\$ virtual \$mutable:Ast.MuNil\$
\$lid:id\$ : \$typ:[type](#Types)\$ >>

</td>
</tr>
</table>

#### Notes
- A missing superclass binding is represented with the empty string as
 identifier.
- Normal methods and explicitly polymophically typed methods are
 represented with the same ast node \(CrMth\). For a normal method the
 poly_type field holds the empty type \(TyNil\).

## Compilation units
An implementation of a compilation unit \(read a .ml file\) is given as
*one* [structure item](#Structure_items). An interface of a
compilation unit \(read a .mli file\) is given as *one* [signature
item](#Signature_items).


