Russell uses context-free grammar of expressions, which is supplied by user. Up to now, it's a user's responsibility to provide appropriate grammar. In particular, it must be non-left-recursive and unambiguous. If future the ability to handle left-recursive grammars may be added, but yet this possibility is unavailable.

Expressions in Russell consist of non-replaceable symbols (constants) and replaceable symbols (variables). Each expression must satisfy appropriate grammar, which is formed by:

1. [Constants](https://github.com/dmitry-vlasov/russell/wiki/Constants)
2. [Types](https://github.com/dmitry-vlasov/russell/wiki/Types)
3. [Variables](https://github.com/dmitry-vlasov/russell/wiki/Variables)
4. [Rules](https://github.com/dmitry-vlasov/russell/wiki/Rules)