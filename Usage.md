`PBug` can be used inside regular Haskell files using the Haskell Quasiquotation mechanism as follows:

    [pbug|
      -- Code here
    |]

The generated Parser is of type `String -> Either ParseError AST`, and is named `parse<Goal>` where `<Goal>` is the
name of the first non-terminal specified in the grammar.

The `AST` type holds generic abstract syntax trees and has the following form:

    AST = NT String [AST]
        | T [AST]
        | S String
        | EndOfFile

Tokens parsed after a non-terminal are stored in the list after the non-terminal's name, even if they are from a 'higher'-level production. Future plans involve generating more specific data structures to hold specified grammars.

The current implementation of `PBug` notifies the user of:

- Explicit left recursion
- More general first-first conflicts
- First-follow conflicts