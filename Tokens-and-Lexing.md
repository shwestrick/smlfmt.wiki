The directory `src/lex` provides two main structures: `Token` and `Lexer`.

## Tokens

Code: [src/lex/Token.sml](https://github.com/shwestrick/smlfmt/blob/main/src/lex/Token.sml)

A value of type `Token.t` is a single element of an SML file, such as a
reserved keyword (e.g. `fun` or `let`), a comment, an identifier, a string
literal, etc.

Each token has a *class*, to distinguish between different types of tokens.
Note that we consider whitespace to be a token; this way, if desired,
a source file can be exactly reproduced by concatenating its sequence of tokens.
```sml
datatype class =
  Comment
| Whitespace
| Reserved of reserved (* reserved keywords *)
| IntegerConstant
| StringConstant
| Identifier
... (* other cases omitted *)

val getClass: token -> class
```

Each token keeps track of its position within a source file.
```sml
val getSource: token -> Source.t
```

Each token also keeps track of its neighbors, to make it easy to "walk" through
source code. These will return `NONE` appropriately for the first and last tokens
of a source file.
```sml
val nextToken: token -> token option
val prevToken: token -> token option
```

## Lexing

Code: [src/lex/Lexer.sml](https://github.com/shwestrick/smlfmt/blob/main/src/lex/Lexer.sml)

The main function of the lexer is called `Lexer.tokens`, which reads the contents of a source file
and extracts its tokens. The first argument is used to control which syntax
extensions are permitted, and the second argument should be the contents of an
SML source file. The output is a sequence of tokens.
```sml
val tokens: AstAllows.t -> Source.t -> Token.t Seq.t
```

Example usage:
```sml
(* Controls for various syntax extensions (mostly SuccessorML stuff)
 * See base/AstAllows.sml. *)
val allowedExtensions = AstAllows.make ...

(* load the contents of a file *)
val filepath = FilePath.fromUnixPath "path/to/file.sml"
val contents = Source.loadFromFile filepath

(* run the lexer *)
val tokens = Lexer.tokens allowedExtensions contents
```