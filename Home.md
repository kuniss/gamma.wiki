## What Is Gamma?

Gamma is a compiler generator.
Like a parser generator generates a parser from a (context-free) grammar, gamma generates a compiler from two grammars tied together.
The two levels of grammars are called _[extended affix grammar]_.
As extended affix grammars are compiled into compilers, gamma could also be called a [compiler-compiler].

## What Is Gamma For?

Gamma shines when the target language has a rich structure, which can be nicely defined by a grammar.
So gamma can be a good choice for a [transpiler].
While gamma can also be used to generate compilers with machine (assembly) language as target language, [compiler optimization] is not really supported.
Also, [compile-time function evaluation] is quite difficult with gamma.

## Why "Gamma"?

The Greek letter gamma (γ) stands for both "c" (as in compiler) and "g" (as in generator).
It all started with the compiler generator eta (η) of the TU Berlin in the 1980s.
In the late 1990s, epsilon (ε) was implemented as a redesign of a reduced system.
And gamma (γ) is now a revival of epsilon.
So we stay true to the tradition of the Greek letters, if only because they look so scientific.

[compile-time function evaluation]: https://en.wikipedia.org/wiki/Compile-time_function_execution
[compiler-compiler]: https://en.wikipedia.org/wiki/Compiler-compiler
[compiler optimization]: https://en.wikipedia.org/wiki/Optimizing_compiler
[extended affix grammar]: https://en.wikipedia.org/wiki/Extended_affix_grammar
[transpiler]: https://en.wikipedia.org/wiki/Source-to-source_compiler