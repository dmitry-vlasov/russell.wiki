The definition of an axiom or theorem in Russell is similar and follows the pattern (the pattern of _assertion_):

    axiom ax-1 (ph : wff, ps : wff)  {
        prop 1 : wff = |- ( ph → ( ps → ph ) ) ;;
    }
    axiom ax-mp (ph : wff, ps : wff)  {  
        hyp 1 : wff = |- ph ;;
        hyp 2 : wff = |- ( ph → ps ) ;;
        -----------------------
        prop 1 : wff = |- ps ;;
    }
    theorem syl (ph : wff, ps : wff, ch : wff)  {
        hyp 1 : wff = |- ( ph → ps ) ;;
        hyp 2 : wff = |- ( ps → ch ) ;;
        -----------------------
        prop 1 : wff = |- ( ph → ch ) ;;
    }

In the example there are two axioms of Hilbert-style propositional calculus and modus-ponens inference rule and
syllogism theorem. Inference rules are marked with the same keyword `axiom` because substantially both - axioms and inference rules - are of axiomatic nature. Structurally, all assertions has following parts: 
* a (possibly empty) list of premises, entitled with `hyp` keyword
* a horisontal bar `-------------`, which separates premises from propositions
* a (nonempty) list of propositions, entitled with `prop` keyword
