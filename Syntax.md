`PBug` is embedded in Haskell, using the Quasiquotation mechanism. Its syntax is designed to be intuitive, and very similar to Backus Naur Form. A `PBug` program is of the form:

     symbol => __expression__ <haskell code>

The following concrete rules apply:

- **Terminals**  must be enclosed in `"`s
- **Non-terminals** must be alpha-numeric
- **Haskell code** should be enclosed in angle brackets.
- `$` is a reserved character, specifying end-of-file

Examples of `PBug` use can be found in the [Examples](https://github.com/sidprasad/pbug/tree/master/Examples) directory.


