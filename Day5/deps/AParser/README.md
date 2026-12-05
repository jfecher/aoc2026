# AParser

AParser is a parser combinator library written in [Ante](https://github.com/jfecher/ante).

It is among the first libraries written for Ante and as such favors simplicity over performance.

## Example Usage

An excerpt from the [algorithm-j](https://github.com/jfecher/algorithm-j-ante) repository to parse lambda calculus:

```scala
/// The output of our parser
shared type Expr =
   | Unit
   | Identifier String
   | Lambda String Expr
   | FnCall Expr Expr
   | Let String Expr Expr

is_ident_char c = is_alpha c or c == '_'

/// `let` and `in` are reserved words, so they never parse as identifiers.
is_reserved (s: ref String): Bool =
    s == "let" or s == "in"

/// An identifier is one or more identifier characters and is never a reserved word.
ident (): String can Fail, Parse, Panic =
    parser = token (take_while1 is_ident_char)
    word = parser ()
    if is_reserved word then fail ()
    word

/// atom := "()" | '(' term ')' | ident
atom (): Expr can Fail, Parse, Panic =
    unit_expr = map (literal "()") (fn _ -> Expr.Unit)
    paren = between (literal "(") (literal ")") term
    variable = map ident Expr.Identifier
    parser = unit_expr |> or_else paren |> or_else variable
    parser ()

/// app := atom atom*
app (): Expr can Fail, Parse, Panic =
    parser = fold1 atom Expr.FnCall
    parser ()
```

## Installation

To add this library as a dependency to your Ante program, create a `deps` directory next to the `src` directory
containing your program. Then: `cd deps && git clone https://github.com/jfecher/aparser`.

From there you can use the various parsers defined in `src/Parse.an` under the namespace `AParser.Parse`
