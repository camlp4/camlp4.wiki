# Extensible Parser
## General Concepts:


- Topdown parser LL\(1+epsilon\).
- The parsing is done by *evaluating* the grammar.
- The underlying parsing system is done with [[Stream  Parsers|Stream_Parser]].

### Limitations

<table>
` `

<tr>
<td>
x

</td>
<td>
:   
    :   =
        </td>
        <td>
        y | z

        </td>
        </tr>

` `

<tr>
<td>
y

</td>
<td>
:   
    :   =
        </td>
        <td>
        A B | ...

        </td>
        </tr>

` `

<tr>
<td>
z

</td>
<td>
:   
    :   =
        </td>
        <td>
        A C | ...

        </td>
        </tr>

</table>

How to make it work:


<table>
` `

<tr>
<td>
x

</td>
<td>
:   
    :   =
        </td>
        <td>
        A B | A C

        </td>
        </tr>

</table>

This way, the two rules are factorized into something like: A
x_rule_remaining, with x_rule_remaining ::= B | C

## The language of specifications:
The language specification is done by extending a <grammar\> using the
<EXTEND\> syntax.

- The structure of grammars in short:

This is just to indicate the nested structure of Camlp4 grammars.

```
[Grammars](Grammar.html) -> [Entries](Entries.html) -> [Levels](Level.html) -> [Rules](Rule.html) -> [Symbols](Symbol.html)
```
- An example: [[Arithmetic Example|Arithmetic_Example]]

## Static/Dynamic
There is one grammar instance per module in the static setting.

The dynamic setting is for a very advanced usage and will not be
detailed here.

### Involved Modules
` Sig.Grammar.{Static,Dynamic}`

` open Camlp4.PreCast;;`<br />` module Gram = MakeGram(Lexer);;`

` EXTEND Gram  (* Gram : Sig.Grammar.Static *)`<br />` ...`<br />` END`

### Rules
` LIST1, LIST0`

` i = INT ~~> Will call Token.extract_string `

## What's changed in 3.10
- abstract lexer + predefined implementation
- abstract token + predefined implementation
- abstract locations + predefined implementation
- functorized \(see <grammar\>\)

