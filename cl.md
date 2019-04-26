# Combinatory Logic

Library for playing with combinatory logic written in Clojure. 

## Background

Combinatory logic is a formalism for doing logic with just the symbols _S_, _K_ 
and the parenthesis _(_ and _)_. 

Combinatory logic was introduced by [Moses Schönfinkel](https://en.wikipedia.org/wiki/Moses_Schönfinkel), 
who wanted a formalism for predicate logic without quantifiers. 
[Haskell Curry](https://en.wikipedia.org/wiki/Haskell_Curry)
brought the field of combinatorial logic to full development.

A recent book is Katalin Bimbó  _Combinatory Logic: Pure, Applied and Typed_, 2012, 
that presents the theory in full breadth.

A well-known and very original and witty book on combinatory logic is
[Raymond Smullyan](https://en.wikipedia.org/wiki/Raymond_Smullyan) 
_[To Mock a Mockingbird](https://en.wikipedia.org/wiki/To_Mock_a_Mockingbird)_, 1985.

## Syntax

### Representation of combinatory logic in Clojure

1. Combinators are represented by Clojure symbols whose name begins with
	 an upper case letter, for example `S`, `K`.
2. Variables are represented by Clojure symbols whose name begins with a
	 lower case letter, e.g. `x`, `a`.
3. Application is represented by a Clojure list with 2 elements, e.g.
	 `((K x) y)`.
4. A term is represented as a Clojure vector. It may have all
	 parentheses or they are omitted from the left-associated application.
	 The outermost parentheses may be omitted too. Examples: `[K x y]`, `[S
	 x y z]`, `[(((S x) y) z)]`. 
5. A sterm is a symbol (i.e. a variable or a combinator) or a nested
	 list of applications. In a term with all parentheses, the sterm is
	 the element in the vector. Example: `(((S x) y) z)`.
	 
The syntax is specified in [lwb.cl.spec.clj](https://rawgit.com/esb-lwb/lwb/master/docs/lwb.cl.spec.html). 	 

The specification for combinators just defines the syntax. 
Combinators are not built-in, but were defined with `def-combinator`.

## Functions

### Syntax

#### combinator? and variable?
The function `(combinator? symb)` checks whether `symb`is a combinator.
Caveat: The check is purely syntactic, i.e. it may be true, even the combinator
is not yet defined.

```
(combinator? 'S)
; => true
(combinator? 'x)
; => false
(combinator? :S)
; => false
(combinator? 'Phi)
; => true
```

The function `(variable? symb)` checks whether `symb` is a variable.

```
(variable? 'x)
; => true
(variable? 'S)
; => false
```

#### wff?

The function `(wff? term)` checks the term for well-formedness. In the variant 
`(wff? term :exception-if-not)` it throws an exception indicating the syntax error.

```
(wff? '[K x y])
; => true
(wff? '[(I x)])
; => true
(wff? '[x])
; => true
(wff? '[(x y)])
; => true
(wff? '[(x)])
; => false
(wff? '[(x)] :exception-if-not)
; Syntax error.
; (x) - failed: symbol? in: [0] at: [:simpl-expr :combinator] spec: :lwb.cl.spec/combinator
; (x) - failed: symbol? in: [0] at: [:simpl-expr :variable] spec: :lwb.cl.spec/variable
; (x) - failed: (> (count %) 1) in: [0] at: [:compl-expr] spec: :lwb.cl.spec/compl-expr
```

#### combinators and variables

The function `(combinators term)` returns the set of combinators in `term`,  
the function `(variables term)` the set of variables in `term`.

```
(combinators '[S B (K I) f x])
; => #{S K I B}
(variables '[S B (K I) f x])
; => #{x f}
```

#### vfree?

The function `(vfree? var sterm)` checks whether the variable `var` does _not_
occur in `sterm`. The function is useful for bracket abstraction (see below).

```
(vfree? 'w '(((K x) ((W y) z)) y))
; => true
(vfree? 'x '(((K x) ((W y) z)) y))
; => false
```

#### size

`(size term)` gives the number of occurences of combinators and variables in `term`.

```
(size '[K x (W y z) y])
; => 6
(size '[x x x])
; => 3
(size '[(S I) y B])
; => 4
```

### Handling of parentheses

Application i.e. `(x y)` is left-associative in combinatory logic, therefore parentheses can safely be omitted:
a term `((x y) z)` may be written `(x y z)`. Furthermore the outer parentheses are usually omitted too, giving `x y z`.

We have two functions for terms `(max-parens term)` and `(min-parens term)` that put all the parentheses to the term or
takes them all away according to the rules just mentioned.

```
(max-parens '[(B x y) z])
; => [(((B x) y) z)]
(max-parens '[B W B x (B W B x)])
; => [((((B W) B) x) (((B W) B) x))]
(max-parens '[B x y z])
; => [(((B x) y) z)]
(max-parens '[K x (W y z) y])
; => [(((K x) ((W y) z)) y)]

(min-parens '[(((y z) (I I)) x)])
; => [y z (I I) x]
(min-parens '[((M x) ((B y) (W z)))])
; => [M x (B y (W z))]
(min-parens '[(((S K) K) x)])
; => [S K K x]
(min-parens '[(((S M) M) (I (N P)))])
; => [S M M (I (N P))] 
``` 

### Subterms and substitution

The function `(subterms term)` returns a sequence of all subterms of a term.

```
(subterms '[(((S M) M) (I (N P)))])
; => ([S M M (I (N P))] [S M M] [S M] [S] [M] [I (N P)] [I] [N P] [N] [P])
```

The function `(subst term subterm subterm')` substitutes the subterm `subterm` in `term` by `subterm'`.

```
(subst '[S K K x y] '[S K K] '[I])
; => [I x y]
(subst '[I (x y) z] '[I] '[S K K])
; => [S K K (x y) z]
(subst '[I (x y) I z] '[I] '[S K K])
; => [S K K (x y) (S K K) z]
```

### Concatenation of terms

The functions `(comb-concat term_1 term_2 .... term_n)` produces the concatenation of the given terms.

```
(comb-concat '[S] '[K] '[K])
; => [S K K]
(comb-concat '[S B (K I)] '[f] '[x])
; => [S B (K I) f x]
(comb-concat '[B] '[S B (K I)] '[S B (K I)])
; => [B (S B (K I)) (S B (K I))]
```

### Definition of combinators

There are no built-in combinators. Combinators are defined using the function `(def-combinator redex effect)`.
`def-combinator` stores the defined combinator in the global storage for combinators indexed by a keyword, that's formed 
from the name of the first symbol in the given `redex`. An already defined combinator with the same key will be overwritten.

```
(def-combinator '[S x y z] '[x z (y z)])
(def-combinator '[K x y] '[x])
(def-combinator '[I x] '[x])

; but

(def-combinator '[x y z] '[x (y z)])
; Syntax error (AssertionError).
; Redex '[x y z]' has no combinator!
```

We have some more function to inspect the global storage of combinators.

- `(comb-defined? comb-key)`
- `(show-combinator comb-key)`
- `(show-combinators)`

```
(comb-defined? :S)
; => true
(comb-defined? :Y)
; => false
(comb-defined? 'I)
; => false

(show-combinator :K)
; K := [K x y] -> [x] 
; => nil
(show-combinator :Y)
; No combinator with key ':Y' defined.
; => nil

(show-combinators)
; --- Defined combinators --------
; I  := [I x] -> [x]
; K  := [K x y] -> [x]
; S  := [S x y z] -> [x z (y z)]
; --------------------------------
; => nil
```

`(reset-combinators)` clears the combinator storage.

```
(reset-combinators)
; => {}
(show-combinators)
; There are no combinators defined yet!
; => nil
```

### One-step reduction and expansion

`(one-step-red term comb-key)`
`(one-step-red term comb-key position)`

`(one-step-exp term comb-key)`
`(one-step-exp term comb-key position)`

### Multi-step reduction

The reflexive transitive closure of the one-step reduction relation is called _weak reduction_.

"The idea that every function can be viewed as unary is not reﬂected by weak reduction, and that 
is why this relation is called “weak.” Neither the axioms for combinators nor one-step reduction 
gives any hint as to how to compute with a term in which a combinator is followed by fewer terms
than its arity." [Bimbó, p.14] 

There may be several possibilities of one-step reductions in a given term. But the choice of the
order of the steps does not matter: If a term weakly reduces to R₁ and R₂, then there is a term 
to which they both weakly reduce. This is guaranteed by the _Church-Rosser theorem_.

`(weak-reduce term)`

The reflexive transitive symmetric closue of one-step reduction is called _weak equality_. Since 
this relation is symmetric, we have expansions too. We can perform expansions in the interactive 
repl for combinatory logic, see [Interactive combinatory logic](cl-repl).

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
`(def-combinatory-birds)`

## Examples

See [Examples for Combinatory Logic](cl-examples).
