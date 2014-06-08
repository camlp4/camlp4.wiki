# Entry
<Entries\> take parts of Camlp4 [[Grammar Extensions|Grammar_Extension.md]], expressed with the <EXTEND\>
syntax.

Merely a [[Grammar Extension|Grammar_Extension.md]] is a list of
<entries\>. An <entry\> is a name, an optional insertion position and a
list of [[levels|Level]].

Example:

` EXTEND Gram`<br />`   expression:`<br />`   [ [ ... ] ]`<br />`   ;`<br />` END;;`

Here **expression** is the entry name.

