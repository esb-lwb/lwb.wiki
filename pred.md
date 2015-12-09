# Predicate Logic

Namespace `lwb.prep` 
  
## Representation of formulae in Clojure

There is not _the_ language of predicate logic, since the syntax
depends on the definition of predicate symbols, function symbols and 
constant symbols, the so called _signature_. 

### Signatures

A signature for a langugae of predicate logic comprises the definition
of

* constants (which can be seen as functions with arity 0),
* functions together with their arity,
* propositions (which can be seen as predicates with arity 0)
* predicates with their arity

Signatures are represented in Clojure as maps.
The keys are keywords build from the names of the elements of the
signature,
the values are vectors with type and arity of the element

Example:
```
{:c [:const 0]
 :f [:func  2]
 :a [:prop  0]
 :p [:pred  1]}
```
defines a signature comprising the constant `:c`, the binary function `f`,
the proposition `a`, and the unary predicate `p`.

Constants are represented as keywords in Clojure. Thus it's not necessary
to declare them in the signature. The declaration in the signature is just
the documentation, but even an undeclared keyword is recognized and accepted
in a formula.

Variables ars represented as symbols which does not occur in the signature.



### The operators of predicate logic

operator | description | arity
-------- | ----------- | -----
not | negation | unary
and | conjunction | n-ary
or | disjunction | n-ary
impl | implication | binary
equiv | equivalence | binary
xor | exclusive or | binary
ite | if-then-else | ternary

### Quantors

`forall` is the universal quantor, it is written in the form i.e.     
`(forall [x y] (and (P x) (Q y)))` with unary predicates `P`and `Q`.

`exists` is the existential quantor, it is written in the form i.e.     
`(exists [x] (= (f x) (g x)))` with unary functions `f` and `g`.

## Functions for formulae
  
### Well-formed formulae
  
Is `phi` a well-formed formulae with respect to the signature `sig`?   
`(wff? phi sig)` returns true or false   
`(wff? phi sig :msg)` returns true or a message on the error in `phi`.   