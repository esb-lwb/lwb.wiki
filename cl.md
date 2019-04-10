# Combinatory Logic

Library for playing with combinatory logic written in Clojure. 

## Background

## Syntax

### Representation of combinatory logic in Clojure:

1. Combinators are represented by Clojure symbols whose name begins with
	 an upper case letter, for example `S`, `K`.
2. Variables are represented by Clojure symbols whose name begins with a
	 lower case letter, e.g. `x`, `a`.
3. Application is represented by a Clojure list with 2 elements, e.g.
	 `(K x)`.
4. A term is represented as a Clojure vector. It may have all
	 parentheses or they are omitted from the left-associated application.
	 The outermost parentheses may be omitted too. Examples: `[K x]`, `[S
	 x y]`, `[((S x) y)]`. 
5. A sterm is a symbol (i.e. a variable or a combinator) or a nested
	 list of applications. In a term with all parentheses, the sterm is
	 the element in the vector.
	 
The syntax is specified in [lwb.cl.spec.clj](https://rawgit.com/esb-lwb/lwb/master/docs/lwb.cl.spec.html). 	 

The specification for combinators just defines the syntax. 
Combinators are not built-in, but were defined with `def-combinator`.

## Functions

### Syntax

`(combinator? symb)`

`(variable? symb)`

`(wff? term)`
`(wff? term :exception-if-not)`

`(variables)`
`(combinators)`

`(vfree?)`

### Handling of parentheses

`(max-parens term)`
`(min-parens term)`

### Subterms and substitution

`(subst term var sterm)` 
`(subterms term)` 

### Concatenation of terms

`(comb-concat term1 term2 .... termn)`

### Definition of combinators

`(def-combinator redex effect)`

`(comb-defined? comb-key)`

`(show-combinator comb-key)`

`(show-combinators)`

`(reset-combinators)`

### One-step reduction and expansion

`(one-step-red term comb-key)`
`(one-step-red term comb-key position)`

`(one-step-exp term comb-key)`
`(one-step-exp term comb-key position)`

### Multi-step reduction

`(weak-reduce term)`
`(weak-reduce term limit)`

### Bracket abstraction

#### Algorithms

`(curry-naive var sterm)`
`(curry-weak var sterm)`
`(curry-eta var sterm)`

#### Abstraction

`(abstract var-vec term)`
`(abstract var-vec term algo)`

## Collections of pre-defined combinators

`(def-combinators-ski)`
`(def-combinators-birds)`

