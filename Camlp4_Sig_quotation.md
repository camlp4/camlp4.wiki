# Camlp4.Sig.quotation
` type quotation =`<br />` { q_name     : string ;`<br />`   q_loc      : string ;`<br />`   q_shift    : int    ;`<br />`   q_contents : string };`

Most of fields are straight forward by just giving an example:

` <:expr@loc<3 + 4>>`<br />` `<br />` (* Is represented as a token *)`<br />` `<br />` Camlp4.Sig.QUOTATION`<br />`   { q_name     = "expr";`<br />`     q_loc      = "loc";`<br />`     q_shift    = 11;`<br />`     q_contents = "3 + 4" }`

The q_shift field represent the the number of characters between the
beginning of the <quotation\> token and the beginning of the contents
itself. This field is not supposed to be considered by the programmer of
a standard [[Quotation Expander|Quotation_Expander]]. Indeed
it's handled internally by the <Quotation.expand\> function.

