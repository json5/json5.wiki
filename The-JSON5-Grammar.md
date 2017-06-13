### This document is deprecated. For an up to date grammar, see https://github.com/json5/json5-spec

`JSON5.stringify` produces a String that conforms to the following JSON5
grammar. `JSON5.parse` accepts a String that conforms to the JSON5 grammar.


## The JSON5 Lexical Grammar

[JSON5][json] is similar to [ECMAScript][ecmascript] source text in that it
consists of a sequence of characters conforming to the rules of
[*SourceCharacter*][sourcechar]. The JSON5 Lexical Grammar defines the tokens
that make up a JSON5 text similar to the manner that the [ECMAScript lexical
grammar][ecmagrammar] defines the tokens of an ECMAScript source test. The JSON5
lexical grammar shares some productions with the ECMAScript lexical grammar. All
nonterminal symbols of the grammar that do not begin with the characters "JSON5"
are defined by productions of the ECMAScript lexical grammar, with the following
exception: when ECMAScript references its [*LineTerminator*][lineterm] and
[*LineTerminatorSequence*][lineterm] productions, substitute them with the
*JSON5LineTerminator* and *JSON5LineTerminatorSequence* productions defined
here, respectively.


### Syntax

*JSON5WhiteSpace* ::

> &lt;TAB>

> &lt;SP>

> &lt;NBSP>

> &lt;BOM>


*JSON5LineTerminator* ::

>  &lt;LF>

>  &lt;CR>


*JSON5LineTerminatorSequence* ::

> &lt;LF>

> &lt;CR> [lookahead ∉ &lt;LF> ]

> &lt;CR> &lt;LF>


*JSON5Comment* ::

> [*Comment*][comment]


*JSON5Identifier* ::

> *JSON5IdentifierStart*

> *JSON5Identifier* *JSON5IdentifierPart*


*JSON5IdentifierStart* ::

> *JSON5Letter*

> `$`

> `_`


*JSON5IdentifierPart* ::

> *JSON5IdentifierStart*

> [*DecimalDigits*][digits]


*JSON5Letter*

> `A` through `Z` or `a` through `z`


*JSON5NullLiteral* ::

> [*NullLiteral*][null]


*JSON5BooleanLiteral* ::

> [*BooleanLiteral*][boolean]


*JSON5Number* ::

> [*StrNumericLiteral*][strnumber]


*JSON5String* ::

> [*StringLiteral*][string]


## The JSON5 Syntactic Grammar

The JSON5 Syntactic Grammar defines a valid JSON5 text in terms of tokens
defined by the JSON5 lexical grammar. The goal symbol of the grammar is
*JSON5Text*.


### Syntax

*JSON5Text* :

> *JSON5Value*


*JSON5Value* :

> *JSON5NullLiteral*

> *JSON5BooleanLiteral*

> *JSON5Object*

> *JSON5Array*

> *JSON5String*

> *JSON5Number*


*JSON5Object* :

> `{` `}`

> `{` *JSON5MemberList* `,`*<sub>opt</sub>* `}`


*JSON5MemberList* :

> *JSON5Member*

> *JSON5MemberList* `,` *JSON5Member*


*JSON5Member* :

> *JSON5MemberName* `:` *JSON5Value*


*JSON5MemberName* :

> *JSON5Identifier*

> *JSON5String*


*JSON5Array* :

> `[` `]`

> `[` *JSON5ElementList* `,`*<sub>opt</sub>* `]`


*JSON5ElementList* :

> *JSON5Value*

> *JSON5ElementList* `,` *JSON5Value*


## Additional Syntax

Some additional functionality has been planned for JSON5, but due to
limitations, has not yet been implemented. The following non-normative additions
may be supported by implementations of `JSON5.parse`, however all
implementations of `JSON5.stringify` must conform to the normative syntax.


### Unicode characters and Unicode escape sequences in member names

ECMAScript allows for certain Unicode characters, and Unicode escape sequences
representing those characters, to be included in identifiers. The syntax and
semantics of JSON5 can be extended as follows:


#### Syntax

*JSON5Identifier* ::

> [*IdentifierName*][identifier]


[json]:        http://json5.org/
[ecmascript]:  http://ecma-international.org/ecma-262/5.1/
[sourcechar]:  http://ecma-international.org/ecma-262/5.1/#sec-6
[ecmagrammar]: http://ecma-international.org/ecma-262/5.1/#sec-A.1
[lineterm]:    http://ecma-international.org/ecma-262/5.1/#sec-7.3
[comment]:     http://ecma-international.org/ecma-262/5.1/#sec-7.4
[digits]:      http://ecma-international.org/ecma-262/5.1/#sec-7.8.3
[null]:        http://ecma-international.org/ecma-262/5.1/#sec-7.8.1
[boolean]:     http://ecma-international.org/ecma-262/5.1/#sec-7.8.2
[strnumber]:   http://ecma-international.org/ecma-262/5.1/#sec-9.3.1
[string]:      http://ecma-international.org/ecma-262/5.1/#sec-7.8.4
[identifier]:  http://ecma-international.org/ecma-262/5.1/#sec-7.6
