#PBug Setup

If `cabal` is not setup, the following sequence of commands can be used
to run a `pbug` test:

- `cabal init sandbox`
- `cabal install -j`
- `cabal repl`
- `:l Examples\e1.hs`
- `works`

`e1.hs` should produce a parse function `parseE`, that parses the language
{a}<sup>*</sup> b