Debugging machine generated parsers is a non-trivial task. Tools like YACC and ANTLR provide error messaging either at the most general level or in terms of the underlying parser implementation. For instance, YACC provides error messaging in terms of the automaton utilized by a bottom up parser. Thus, to correct errors in their code, a user needs to be familiar not only with the specified grammar, but also LALR(1) parsing. It is evident to users of current parser generators that error messaging should be provided in terms of the grammar specified by the user. It makes sense for debugging resources to preserve an abstraction barrier between specification and implementation.

`PBug` is a Parser-generator language that aims to solve this problem. While it is designed to work with LL(1) and SLR parsers, the current implementation generates a top-down parser.

Special thanks to Kathleen Fisher for her guidance and support.

