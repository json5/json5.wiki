`JSON5.stringify` produces a String that conforms to the following JSON5 grammar.
`JSON5.parse` accepts a String that conforms to the JSON5 grammar.


## The JSON5 Lexical Grammar

[JSON5][json] is similar to [ECMAScript][ecmascript] source text in that it
consists of a sequence of characters conforming to the rules of
[*SourceCharacter*][sourcechar]. The JSON5 Lexical Grammar defines the tokens that
make up a JSON5 text similar to the manner that the [ECMAScript lexical
grammar][ecmagrammar] defines the tokens of an ECMAScript source test. The JSON5
lexical grammar shares some productions with the ECMAScript lexical grammar. All
nonterminal symbols of the grammar that do not begin with the characters "JSON5"
are defined by productions of the ECMAScript lexical grammar.


### Syntax

*JSON5WhiteSpace* ::

> &lt;TAB>

> &lt;CR>

> &lt;LF>

> &lt;SP>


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


[json]:        http://json5.org/
[ecmascript]:  http://ecma-international.org/ecma-262/5.1/
[sourcechar]:  http://ecma-international.org/ecma-262/5.1/#sec-6
[ecmagrammar]: http://ecma-international.org/ecma-262/5.1/#sec-A.1
[whitespace]:  http://ecma-international.org/ecma-262/5.1/#sec-7.2
[comment]:     http://ecma-international.org/ecma-262/5.1/#sec-7.4
[digits]:      http://ecma-international.org/ecma-262/5.1/#sec-7.8.3
[null]:        http://ecma-international.org/ecma-262/5.1/#sec-7.8.1
[boolean]:     http://ecma-international.org/ecma-262/5.1/#sec-7.8.2
[strnumber]:   http://ecma-international.org/ecma-262/5.1/#sec-9.3.1
[string]:      http://ecma-international.org/ecma-262/5.1/#sec-7.8.4