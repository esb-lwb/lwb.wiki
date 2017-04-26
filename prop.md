# Syntax, models and evaluation in propositional Logic

Namespace `lwb.prop`, see [API documentation](https://rawgit.com/esb-dev/lwb/master/docs/lwb.prop.html). 

## Syntax of formulas of propositional logic

Atomic propositions, short atoms, are represented by Clojure symbols,
e.g., `P` or `Q`.

The propositional constants for truth and falsity are represented
by `true` and `false`, respectively.

A proposition is an atom or a constant, or an expression composed
of boolean operators, propositional atoms and constants in the usual
lispy syntax, e.g., `(impl P (impl Q P)`.

### The operators of propositional logic

operator | description | arity
-------- | ----------- | -----
`not`    | negation    | unary
`and`    | conjunction | n-ary
`or`     | disjunction | n-ary
`impl`   | implication | binary
`equiv`  | equivalence | binary
`xor`    | exclusive or | binary
`ite`    | if-then-else | ternary

### Well-formed formula

Is `phi` a well-formed formula?   
`(wff? phi)` returns true or false   
`(wff? phi :exception-if-not)` returns true or an exception describing the error in `phi`.   
e.g. `(wff? '(and A (or B C D))`

### Visualization of the syntax tree of a formula

`(texify phi filename)` generates a pdf file with the syntax tree of
the given formula `phi`. `filename` is just the name of the file 
to be generated without extension. The resulting files will have the 
extensions `.tex` and `.pdf` respectively. 
 
`texify` uses `texi2pdf` (hence a TeX installation) and `open`.

## Models and evaluation of a formula

### Models in propositional logic

A model for a formula is a function from the atoms of the formula into the set of 
the boolean values {true, false}.

### Evaluation of a formula

`(eval-phi phi model)` evaluates the formula `phi` with the given model.        
`model` must be a map that binds truth values to the atoms of the formula
 `{'atom1 true, 'atom2 false, ...}` for the
 atoms of `phi`.     
 `(eval-phi '(and P Q) '{P true, Q false}`
 
### Truth table

The truth table of a proposition is represented as a map with the keys:   
`:prop`  the proposition itself   
`:header` a vector of the atoms and the last entry named `:result`   
`:table` a vector of vectors of boolean assignments to the corresponding atom   
         in the header as well as the result of the evaluation.   
         
`(truth-table phi)` returns the truth table of proposition `phi` (with <= 10 atoms)   
`(truth-table phi :true-only)` gives only the rows that evaluate to true   
`(truth-table phi :false-only)` gives only the rows that evaluate to false   
`(print-truth-table tt)` prints truth table `tt`      

Printing the truth table in pretty layout:     
`(ptt phi)` Pretty prints the truth table for `phi`.     
e.g. `(ptt '(and P Q))`

# Normal forms 

Namespace `lwb.prop.nf`, see [API documentation](https://rawgit.com/esb-dev/lwb/master/docs/lwb.prop.nf.html). 

## Conjunctive normal form

Transformation to conjunctive normal form   
`(cnf phi)` transforms proposition `phi` to conjunctive normal form   
`(cnf? phi)` checks whether `phi` is cnf     
`(cnf? phi :exception-if-not)` checks whether `phi` is cnf, exception if not

Conjunctive normal form in lwb is defined as a formula of the form
`(and (or ...) (or ...) (or ...) ...)` where the clauses contain
only literals, no constants --
or the trivially true or false formulas; i.e. when transforming formula to cnf, we reduce it to this
standard form.

## Disjunctive normal form

`(dnf phi)` transforms proposition `phi` to disjunctive normal form      
`(dnf? phi)` checks whether `phi` is dnf       
`(dnf? phi :exception-if-not)` checks whether `phi` is dnf, exception if not

# Satisfiability 

Namespace `lwb.prop.sat`, see [API documentation](https://rawgit.com/esb-dev/lwb/master/docs/lwb.prop.sat.html). 

## Tseitin transformation

`(tseitin phi)` transforms `phi` to a proposition in cnf that is equivalent 
to `phi` with respect to satisfiability.
     
## Satisfiability 

`(sat phi)` returns a model if `phi` is satisfiable, `nil` otherwise   
`(sat phi :all)` returns a sequence of all satisfying models   

`(sat? phi)` Is `phi` satisfiable?    
`(valid? phi)` Is `phi` valid?

### Cardinality constraints 

Namespace `lwb.prop.cardinality`, see [API documentation](https://rawgit.com/esb-dev/lwb/master/docs/lwb.prop.cardinality.html). 

`(min-kof k acoll)` -> a seq of clauses expressing that  at least k of the atoms in acoll are true    
`(max-kof k acoll)` -> a seq of clauses expressing that  at most k of the atoms in acoll are true    
`(kof k acoll)` -> a seq of clauses expressing that exactly k of the atoms in acoll are true    
`(oneof acoll)` -> a seq of clauses expressing that exactly 1 atoms in acoll is true

## Examples

see [Examples propositional logic](prop-examples).


