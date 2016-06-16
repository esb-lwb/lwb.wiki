# Linear Temporal Logic (LTL)

Namespace `lwb.prop` 

## Representation of propositions in Clojure

Atomic propositions, short atoms, are represented by Clojure symbols,
e.g., `p` or `q`.

The propositional constants for truth and falsity are represented
by `true` and `false`, respectively.

A proposition is an atom or a constant, or an expression composed
of boolean operators, propositional atoms and constants in the usual
lispy syntax, e.g., `(impl p (impl q p)`.

## Additional operators 

In addition to the operators of propositional logic, ltl has the temporal
operator

operator | description | arity
-------- | ----------- | -----
always | holds in every state | unary
atnext | holds in the next state | unary
finally | holds in some later state | unary
until | first holds until second is true | binary

## Functions

### Well-formed formulae

Is `phi` a well-formed?   
`(wff? phi)` returns true or false   
`(wff? phi :msg)` returns true or a message on the error in `phi`.   

### Kripke structures

The nodes of a Kripke structure are represented by a pair of a keyword and a set of the
atoms of the structure that are true at that node.

The edges of a Kripke structure are vectors of the keywords of the nodes that are
connected by that edge.
The keyword :initial indicates the starting state of the Kripke model.

Composed together a Kripke structure is a map of a map of :nodes and a set of :edges

Here are two examples

    (def ks1 {:nodes {:s_0 '#{P Q}
                      :s_1 '#{P Q}
                      :s_2 '#{P}}
              :initial :s_0
              :edges #{[:s_0 :s_1]
                       [:s_1 :s_0]
                       [:s_1 :s_2]
                       [:s_2 :s_2]}})

    (def ks2 {:nodes {:s_0 '#{}
                      :s_1 '#{P}
                      :s_2 '#{}}
              :initial :s_0
              :edges #{[:s_0 :s_1]
                       [:s_0 :s_2]
                       [:s_1 :s_1]
                       [:s_2 :s_2]}})
 
### Visualisation of Kripke structures

Visualisation of the Kripke structure `ks`.
`vis-dot ks mode` generates code for graphviz, mode `:dot` or `:neato`.

`vis-tikz ks mode` uses `dot2tex` and generates code for `tikz`, mode `:dot` or `:neato`.

`vis-pdf ks filename mode` generates a pdf file of the given Kripke structure. 

Namespace `lwb.ltl`


