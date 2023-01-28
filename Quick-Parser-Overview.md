The parser is defined in the [src/parse/](https://github.com/shwestrick/smlfmt/tree/main/src/parse) subdirectory. The entrypoint is a function [Parser.parse](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/parse/Parser.sml#L15), which takes a sequence of tokens as input and produces an Ast. The parser largely mirrors the Ast, so we'll first consider the Ast.

The Ast datatype is defined in [src/ast/AstType.sml](https://github.com/shwestrick/smlfmt/blob/main/src/ast/AstType.sml) and then [opened in src/ast/Ast.sml](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/Ast.sml#L11). It follows the formal SML grammar very closely. (Actually, it might be best to think of this as a concrete syntax tree, because all source tokens---except comments and whitespace---are accounted for in the data type.)

For example, [here](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/AstType.sml#L264-L270) is the Ast node definition for a tuple of expressions. For an N-ary tuple, there are N elems and N-1 delims. We use this pattern (elems and delims) throughout the Ast.
```sml
  datatype exp =    
    ...    
  | Tuple of
      { left: Token.t         (* open paren *)
      , elems: exp Seq.t      (* elements *)
      , delims: Token.t Seq.t (* commas between elements *)
      , right: Token.t        (* close paren *)
      }
```

The Ast structure is partitioned into a few substructures to help organize the SML grammar. For example, `Ast.Exp.exp` is the type of an expression node in the Ast, and `Ast.Fun.fundec` is the type of a node that declares a functor. All of these substructures are:
  * [Ast.Ty](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/AstType.sml#L42): types
  * [Ast.Pat](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/AstType.sml#L74): patterns
  * [Ast.Exp](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/AstType.sml#L151): expressions and declarations (mutually recursive)
  * [Ast.Sig](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/AstType.sml#L475): signature expressions, specifications, and declarations (mutually recursive)
  * [Ast.Str](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/AstType.sml#L625): structure expressions and declarations (mutually recursive)
  * [Ast.Fun](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/AstType.sml#L702): functor declarations

The parser (defined in the [src/parse/](https://github.com/shwestrick/smlfmt/tree/main/src/parse) subdirectory) is organized to mirror the Ast type, and therefore is broken up into a number of smaller structures. For example, the structure [ParsePat](https://github.com/shwestrick/smlfmt/blob/main/src/parse/ParsePat.sml) produces Ast nodes of type [Ast.Pat.pat](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/AstType.sml#L89), and the structure [ParseTy](https://github.com/shwestrick/smlfmt/blob/main/src/parse/ParseTy.sml) produces nodes of type [Ast.Ty.ty](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/ast/AstType.sml#L44).

The parser is mostly just a standard recursive-descent parser. We define a [parser type](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/parse/ParserCombinators.sml#L8) for parser combinators:
```sml
  type ('state, 'result) parser = 'state -> ('state * 'result)
```

And then each individual parsing function typically has type `Token.t Seq.t -> (int, X) parser` where `X` is the result type. For example, the function [ParseTy.ty](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/parse/ParseTy.sml#L6-L11) has the type `Token.t Seq.t -> (int, Ast.Ty.ty) parser`.

The integer in the parser type encodes the state of the parser, which is just its position in the token sequence. This enables a particular mode of use which is maybe best exemplified [here](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/parse/ParseExpAndDec.sml#L988-L1001), where we parse an if-then-else expression:
```sml
  val (i, exp1) = consume_exp infdict Restriction.None i
  val (i, thenn) = parse_reserved Token.Then i
  val (i, exp2) = consume_exp infdict Restriction.None i
  val (i, elsee) = parse_reserved Token.Else i
  val (i, exp3) = consume_exp infdict Restriction.None i
  
  val result = Ast.Exp.IfThenElse
    { iff = iff
    , exp1 = exp1
    , thenn = thenn
    , exp2 = exp2
    , elsee = elsee
    , exp3 = exp3
    }
```

The term `consume_exp infdict Restriction.None` has type `(int, Ast.Exp.exp) parser` and the variable `i` is the current position of the parser. (The other arguments are just some additional details needed, e.g., an infix precedence lookup table.) We advance the parser by passing `i` as argument, and receive a new position and an `Ast.Exp.exp` node in return.

Almost all of the parser has this flavor, of passing around the current position `i` and advancing by recursive descent. The parser is purely functional, and does not have any implicit state.

The nice error messages come from functions like [ParserUtils.error](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/parse/ParserUtils.sml#L21-L24), which raises an exception describing the error. Here’s an [example](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/parse/ParseExpAndDec.sml#L941-L951) which informs the user about the record punning SuccessorML syntax:
```sml
  ParserUtils.error
    { pos = Token.getSource lab
    , what = "Incomplete row in record expression."
    , explain = SOME
        "In Standard ML, each element of a record expression must \
        \look like: `<label> = <expression>`. Note that SuccessorML \
        \allows for \"record punning\", where (for example) the syntax \
        \`{x, y, z = foo}` is shorthand for `{x = x, y = y, z = foo}`. \
        \To enable this feature, use the command-line argument \
        \'-allow-record-pun-exps true'."
    }
```

These exceptions are [caught at the top-level](https://github.com/shwestrick/smlfmt/blob/656885b0ce79de139bfd84b2c49d940609fae841/src/smlfmt.sml#L162-L175) and handled by outputting a nice message:

<img width="609" alt="Screen Shot 2023-01-28 at 2 53 16 PM" src="https://user-images.githubusercontent.com/3360515/215290331-9ae111dc-bd5c-43e4-986c-abc7c90d54ee.png">
