# Rule
[[Rules|Rule]] take parts of Camlp4 [[Grammar Extensions|Grammar_Extension.md]], expressed with the <EXTEND\>
syntax.

Merely a <level\> is a list of [[rules|Rule]]. A <rule\> is a
list of [[symbols|Symbol]] and a semantic action.

Example:

` EXTEND Gram`<br />`   expression:`<br />`   [ "top"`<br />`     [ "let"; x = var; "="; e1 = expresssion; "in"; e2 = expression ->`<br />`         Let(_loc, x, e1, e2) ] ]`<br />`   ;`<br />` END;;`

