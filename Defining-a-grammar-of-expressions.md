Russell uses context-free grammar of expressions, which is supplied by user. Up to now, it's a user's responsibility to provide appropriate grammar. In particular, it must be non-left-recursive and unambiguous. If future the ability to handle left-recursive grammars may be added, but yet this possibility is unavailable.

Expressions in Russell consist of non-replaceable symbols (constants) and replaceable symbols (variables). Replaceable symbols have _type_ - it is the same as non-terminal of grammar. Constants are declared with a 'constant' syntactic construction, like:

    constant {
        symbol → ;; 
        ascii -> ;;
        latex \rightarrow ;;
    }

Here a constant → is defined: unicode symbols are allowed, and are accompanied with the ascii and latex codes for them. 

