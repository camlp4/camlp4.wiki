# Revised
The revised syntax is an alternative syntax for OCaml. Its purpose is to
be simpler, more regular, more logical than the normal syntax, and fix
some problems which sometimes result in bugs not always easy to find.

This chapter presents the changes from regular OCaml syntax.

## The revised syntax and 3.10
There is new direction chosen for the revised syntax in 3.10\. If you
want learn about the revised syntax from scratch please starts at the
next section.

We want to being closer to the original syntax when it's possible. So
when possible we introduce some constructions closer to the original
syntax called "preferred style", but kept the backward compatibility as
most as possible.

### List of changes
- [[Revised abstract types|Revised_abstract_types]]
- [[Extensible Operators in  revised|Extensible_Operators_in_revised]]
- [[Local definitions and  sequences|Local_definitions_and_sequences]]

## A tour of the revised syntax for OCaml
If you want learn about the revised syntax from scratch you'd better put
attention mainly on changes marked "preferred style".

### Top-level phrases
+     A simple semicolon \(**;**\) ends the sentences, in structures and in
 signatures. The double semicolon \(**;;**\) is not a token. There is
 no ambiguity with the sequence, which has a special construction.

+     The declaration of a global variable is introduced by the keyword
 **value**, **let** being reserved to the construction
 **let**..**in**:


<table align="center" border="1" class="pBody">
` `

<tr>
<th>
Regular syntax

</th>
<th>
Revised syntax

</th>
</tr>
` `

<tr>
<td>
**let** x = 23;;

</td>
<td>
**value** x = 23;

</td>
</tr>
` `

<tr>
<td>
**let** x = 23 **in** x + 7;;

</td>
<td>
**let** x = 23 **in** x + 7;

</td>
</tr>
</table>

- In interfaces, one must use **value**, too, instead of **val**.


<table align="center" border="1" class="pBody">
` `

<tr>
<th>
Regular syntax

</th>
<th>
Revised syntax

</th>
</tr>
` `

<tr>
<td>
**val** x : **int**;;

</td>
<td>
**value** x : **int**;

</td>
</tr>
</table>

### Imperative constructions
+     In the preferred style there is just some parentheses more.

+     However the revised syntax also have sequences introduced by the
 keyword **do** followed by **{** and terminated by **}** \(it is
 possible to put a semicolon after the last expression\):


<table align="center" border="1" class="pBody">
` `

<tr>
<th>
Regular syntax

</th>
<th>
Revised syntax (preferred style)

</th>
<th>
Revised syntax

</th>
</tr>
` `

<tr>
<td>
e1; e2; e3; e4

</td>
<td>
(e1; e2; e3; e4)

</td>
<td>
**do** **{** e1; e2; e3; e4 **}**

</td>
</tr>
</table>

- The body of **for** and **while** has the same syntax:


<table align="center" border="1" class="pBody">
` `

<tr>
<th>
Regular syntax or Revised preferred style

</th>
<th>
Revised syntax

</th>
</tr>
` `

<tr>
<td>
**while** e1 **do**

</td>
<td>
**while** e1 **do** **{**

</td>
</tr>
` `

<tr>
<td>
   e2; e3; e4

</td>
<td>
   e2; e3; e4

</td>
</tr>
` `

<tr>
<td>
**done**

</td>
<td>
**}**

</td>
</tr>
</table>

### Tuples and lists
- Parentheses are mandatory in tuples:


<table align="center" border="1" class="pBody">
` `

<tr>
<th>
Regular syntax

</th>
<th>
Revised syntax

</th>
</tr>
` `

<tr>
<td>
1, "hello", World

</td>
<td>
**(**1, "hello", World**)**

</td>
</tr>
</table>

- Lists are always enclosed with **\[** and **\]**. Their syntax is:


<table align="center">
` `

<tr>
<td>
list

</td>
<td>
:   
    :   =
        </td>
        <td>
        **[** *elem-list* *opt-cons* **]**

        </td>
        </tr>

` `

<tr>
<td>
elem-list

</td>
<td>
:   
    :   =
        </td>
        <td>
        *expression* **;** *elem-list* **|** *expression*

        </td>
        </tr>

` `

<tr>
<td>
opt-cons

</td>
<td>
:   
    :   =
        </td>
        <td>
        **::** *expression* | (\*empty\*)

        </td>
        </tr>

</table>

A list is a sequence of expressions separated by semicolons, optionally
ended by a **::** and an expression, the whole being enclosed by
brackets. Examples:


<table align="center" border="1" class="pBody">
` `

<tr>
<th>
Regular syntax

</th>
<th>
Revised syntax

</th>
</tr>
` `

<tr>
<td>
x **::** y

</td>
<td>
**[**x **::** y**]**

</td>
</tr>
` `

<tr>
<td>
**[**x; y; z**]**

</td>
<td>
**[**x; y; z**]**

</td>
</tr>
` `

<tr>
<td>
x **::** y **::** z **::** t

</td>
<td>
**[**x **::** **[**y **::** **[**z **::** t**]]]**

</td>
</tr>
` `

<tr>
<td>
x **::** y **::** z **::** t

</td>
<td>
**[**x; y; z **::** t**]**

</td>
</tr>
</table>

Note the two ways to write the last case.

### Irrefutable patterns
There is a notion of "irrefutable patterns" used by some syntactic
constructions. Matching against these patterns never fails. An
"irrefutable pattern" is either:

- A variable.
- The wildcard **_**.
- The constructor **\(\)**.
- A tuple with irrefutable patterns.
- A record with irrefutable patterns.
- An irrefutable pattern with a type constraint.

Note that the term "irrefutable" does not apply to all patterns which
never fail: constructors alone in their type declarations, except
**\(\)**, are not said "irrefutable".

