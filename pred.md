# Predicate Logic

Namespace `lwb.pred`, see [API documentation](https://rawgit.com/esb-dev/lwb/master/docs/lwb.pred.html). 

We are using equality as a primitive logical symbol `=` i.e. our
logic is _predicate logic with equality_
  
## Representation of formulas in Clojure

There is not _the_ language of predicate logic, since the syntax
depends on the definition of predicate symbols, function symbols and 
constant symbols, the so called _signature_. 

### Signatures

A signature for a language of predicate logic comprises the definition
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

It is also possible to define nullary functions as constants.

Variables are represented as symbols which does not occur in the signature.

### The operators of predicate logic

operator | description | arity
-------- | ----------- | -----
`not`    | negation    | unary
`and`    | conjunction | n-ary
`or`     | disjunction | n-ary
`impl`   | implication | binary
`equiv`  | equivalence | binary
`xor`    | exclusive or | binary
`ite`    | if-then-else | ternary

#### Equality

We have a distinguished predicate symbol `=` of arity 2

#### Quantors

`forall` is the universal quantor, it is written in the form i.e.     
`(forall [x y] (and (P x) (Q y)))` with unary predicates `P`and `Q`.

`exists` is the existential quantor, it is written in the form i.e.     
`(exists [x] (= (f x) (g x)))` with unary functions `f` and `g`.

## Models

A model is a "world" consisting of a universe, as well as functions and relations 
on the universe. A model assigns concrete functions and relations to the
function symbols and relation symbols defined in a signature.

Models are represented in Clojure as maps.

- The key `:univ` denotes the universe, the value is a set of constants
- Functions are given by the keyword build from the name of the function, 
together with a vector consisting of the keyword `:func`, the arity of the
function and the function itsself.
-  Propositions are given by the keyword build from the name of the
proposition together with a vector consisting of the keyword `:prop`,
the arity `0` and the value for the proposition i.e. `true` or `false`.   
- Relations are given by the keyword build from the name of the corresponding
predicate symbol together with a vector consisting of the keyword `:pred`, 
the arity of the relation and a predicate. The predicate may be constructed 
by `make-pred` from a provided relation.

Example for a group of 2 elements:

    (def c2
         {:univ #{0 1}
          :op   [:func 2 #(mod (+ %1 %2) 1)]
          :inv  [:func 1 #(mod (- 1 %) 1)]
          :unit [:func 0 0]})
     
see `lwb.pred.examples.groups`

Example for the relations between Shakespeare's characters:

    {:univ #{:romeo :juliet :benedick :beatrice}
     :m    [:func 0 :romeo]
     :n    [:func 0 :juliet]
     :F    [:pred 1 (make-pred #{[:romeo] [:benedick]})]
     :G    [:pred 1 (make-pred #{[:juliet] [:beatrice]})]
     :L    [:pred 2 (make-pred #{[:romeo :juliet] 
                               [:juliet :romeo]
                               [:benedick :beatrice]
                               [:beatrice :benedick]
                               [:benedick :benedick]})]}

see `lwb.pred.examples.romeo`

## Functions for formulas
  
### Well-formed formulas
  
Is `phi` a well-formed formulae with respect to the signature `sig`?   
`(wff? phi sig)` returns true or false   
`(wff? phi sig :exception-if-not)` returns true or an exception describing the error in `phi`.   

### Signature from model

`(sig-from-model)` gives the signature from a model

### Evaluation of a formula with respect to a model

`(eval-phi phi model)` evaluates the formula `phi` in the given "world" `model`.

Example:

The formula `grp-comm` is the commutative law

    (def grp-comm '(forall [x y] (= (op x y) (op y x))))
    
Ergo for the group of two elements from above we get

    (eval-phi grp-comm c2)
    ; => true
    
## Examples

see [Examples predicate logic](pred-examples).
