# Propositional Logic

Namespace `lwb.prop` 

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
or the trivially true or false formulae.

I.e. in lwb when transforming formula to cnf, we reduce it to this
standard form.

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

### Examples

#### Coloring
 
Namespace `lwb.prop.examples.coloring`

A formula is constructed which expresses that a planar map can be colored by a set of colors.
As an example, we show that 3 colorss suffice for a map of the states and territories of Australia.

#### Sudoku 

Namespace `lwb.prop.examples.sudoku`

A puzzle is represented as a vector of digits with an "." for an unknown value in 
the puzzle

`(solve puzzle)` solves a puzzle        
`(pretty-print puzzle)` prints a puzzle

#### Jabeh

Namespace `lwb.prop.examples.sudoku`

Look at [AMS Blog](http://blogs.ams.org/mathgradblog/2015/09/15/fresh-beginnings/) for rules and 
more information about Jabeh.

A puzzle is represented as a map with the keys `:col-holes`, `:row-holes` and `:field`. 
The first two keys each return a list of the numbers of holes in the columns resp. the rows. 
The third list contains a matrix with  the entries.

The arrows are represented by numbers which show directions. The numbering starts at the 
top right in clockwise direction. All other fields contain the symbol `u` for the 
unknown value or a dot ".".

The solution is then held in the `: field` key. Instead of the dots there are now 
plus "+" and minus "-". These indicate that there must be a hole or no hole.

How to solve a puzzle:

`(solve-and-assoc puzzle)` solves a puzzle

`(pretty-print puzzle)` prints a puzzle

`puzzle` stands for the map explained above.

Implementation:

For each rule, specific statements have to be built regarding the current puzzle. 
The following statements must be built:

* Per row exactly x holes
* Per column exactly x holes
* Each region behind an arrow minimum one hole
* No hole at the arrows positions

We use an atomic proposition for each cell, e.g. `c0102` for the cell with index `1``2`.  
With the help of the functions in `lwb.prop.cardinality` the clauses representing 
the constraints are built.

The solution is calculated with the help of SAT4J's solver, wrapped by the function `sat` in 
namespace `lwb.prop.sat`. 

