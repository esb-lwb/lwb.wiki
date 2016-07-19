# Propositional Logic

Namespace `lwb.prop`, see [API documentation](https://github.com/esb-dev/lwb/blob/master/docs/lwb.prop.html). 

## Representation of propositions in Clojure

Atomic propositions, short atoms, are represented by Clojure symbols,
e.g., `p` or `q`.

The propositional constants for truth and falsity are represented
by `true` and `false`, respectively.

A proposition is an atom or a constant, or an expression composed
of boolean operators, propositional atoms and constants in the usual
lispy syntax, e.g., `(impl p (impl q p)`.

## The operators of propositional logic

operator | description | arity
-------- | ----------- | -----
not | negation | unary
and | conjunction | n-ary
or | disjunction | n-ary
impl | implication | binary
equiv | equivalence | binary
xor | exclusive or | binary
ite | if-then-else | ternary

## Functions for propositions

### Well-formed propositions

Is `phi` a well-formed proposition?   
`(wff? phi)` returns true or false   
`(wff? phi :msg)` returns true or a message on the error in `phi`.   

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

### Conjunctive normal form

`(cnf phi)` transforms proposition `phi` to conjunctive normal form   
`(cnf? phi)` checks whether `phi` is cnf

Conjunctive normal form in lwb is defined as a formula of the form
`(and (or ...) (or ...) (or ...) ...)` where the clauses contain
only literals, no constants --
or the trivially true or false formulae; i.e. when transforming formula to cnf, we reduce it to this
standard form.

### Disjunctive normal form

`(dnf phi)` transforms proposition `phi` to disjunctive normal form   

### Satisfiability 

Namespace `lwb.prop.sat`

`(tseitin phi)` transforms `phi` to a proposition in cnf that is equivalent 
to `phi` with respect to satisfiability
     
An assignment vector is a vector of the atoms of a proposition each one
followed by an assigned truth value, e.g., `[p true q false]`      

`(sat phi)` returns an assignment vector if `phi` is satisfiable, `nil` otherwise   
`(sat phi :all)` returns a sequence of all satisfying valuations   

`(sat? phi)` Is `phi` satisfiable?    
`(valid? phi)` Is `phi` valid?

### Cardinality constraints 

Namespace `lwb.prop.cardinality`

`(min-kof k coll)` -> a seq of clauses expressing that  at least k of the atoms in coll are true    
`(max-kof k coll)` -> a seq of clauses expressing that  at most k of the atoms in coll are true    
`(kof k coll)` -> a seq of clauses expressing that exactly k of the atoms in coll are true    
`(oneof coll)` -> a seq of clauses expressing that exactly 1 atoms in coll is true

## Examples

see [Examples propositional logic](prop-examples).


