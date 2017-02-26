Russell uses context-free grammar of expressions, which is supplied by user. Up to now, it's a user's responsibility to provide appropriate grammar. In particular, it must be non-left-recursive and unambiguous. If future the ability to handle left-recursive grammars may be added, but yet this possibility is unavailable.

Expressions in Russell consist of non-replaceable symbols (constants) and replaceable symbols (variables).  **Constants** are declared with a 'constant' syntactic construction, like:

    constant {
        symbol → ;; 
        ascii -> ;;
        latex \rightarrow ;;
    }

Here a constant → is defined: unicode symbols are allowed, and are accompanied with the ascii and latex codes for them. 

**Types**. Variables (replaceable symbols) have _type_ - it is the same as non-terminal of grammar. And declaration of type is done by the following patterns:

    type wff ;;
    type class ;;
    type set : class ;;

Here three types are declared: `wff`, `class` and `set`. The last type declaration binds types `set` and `class` by a chain grammar rule: `class` → `set`. This means, that you can replace any variable of type `set` with an expression of type `class` (but not in the opposite direction). Here `class` is called a _supertype_ of `set`. You can set up any number of supertypes for a defined type:

    type <t0> : <t1>, <t1>, ... , <tn> ;;

**Variables** are declared in a local scope, and declaration of a variable has a standard notation:

    var <x> : <t> ;;

Here variable `x`  of type `t` is declared. A list of variables may be declared simultaneously without `var`
keyword, like:

    <x1> : <t1>, <x2> : <t_2>, ... , <xn> : <t_n>

