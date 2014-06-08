# Level
[[Levels|Level]] take parts of Camlp4 [[Grammar Extensions|Grammar_Extension.md]], expressed with the <EXTEND\>
syntax.

Merely an <entry\> is a list of [[levels|Level]]. And a <level\>
is an optional name, an optional associativity \(left by default\) and a
list of [[rules|Rule]].

Example:

` EXTEND Gram`<br />`   expression:`<br />`   [ "top"`<br />`     [ ... ]`<br />`   | "+"`<br />`     [ ... ]`<br />`   | "*"`<br />`     [ ... ]`<br />`   | "**" RIGHTA`<br />`     [ ... ]`<br />`   ...`<br />`   | "simple"`<br />`     [ ... ] ]`<br />`   ;`<br />` END;;`

Here "top", "+", "\*", "\*\*", and "simple" are level names.

