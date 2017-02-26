Russell has a special syntactic construction for the **Definitions**. The example of definition:

    definition df-or (ph : wff, ps : wff)  {
        defiendum : wff = # ( ph ∨ ps ) ;;
        definiens : wff = # ( ¬ ph → ps ) ;;
        -----------------------
        prop : wff = |- ( defiendum ↔ definiens ) ;;
    }

Here the disjunction is defined via negation and implication. Structurally, definition has following parts:
* defiendum - what is defined - a _primitive_ term (i.e. it doesn't have any proper subterms),
* definiens - the definition itself - a term, which doesn't include the construction, which is defined,
* proposition - like in assertion, it is a statement of how the defiendum and definiens are related to each other in the enclosing deductive system.

**Note** Definitions may have premises.