# Binary Decision Diagrams

Namespace `lwb.prop.bdd`

## What are binary decsion diagrams

The truth table shows the evaluation of a propositional formula for each
possible evaluation. The same information can be depicted by an _binary decision
tree_.  Given e.g. the formula `(and (or x_1 x_2) (or x_1 x_3) (or x_2 x_3))` 
the diagram below shows the results from all possible evaluations. Each rounded
node corresponds to an atom in the formula. A dotted edge denote the choice of
value `false` for the atom for the parent of the edge and a solid edge the
value `true`.

![Binary decision tree](./bdt.jpg "Binary decision tree for the majority function")

The example of the formula is the _majority function_ which is true 
whenever the majority of the atoms is true.
 
It's obvious that the diagram has redundant information: If `x_1` and `x_2` are both `false`
the formula is `false` no matter which truth value `x_3` has. 

Given an ordering of the atoms of the formula, the tree can be reduced by two reductions:

- eliminate nodes that have isomorphic children, and
- unify isomorphic subgraphs.

The result is a directed acyclig graph called an ordered reduced binary decision diagram 
or short a _binary decision diagram_. 

Our example of the majority function has the binary decision diagram (bdd) below for the
ordering of the atoms given by the indices.

![Binary decision diagram](./bdd.jpg "Binary decision diagram for the majority function")

More about binary decision diagrams:

- Mordechai Ben-Ari: _Mathematical Logic for Computer Science_ Chap. 4.2
- Donald E. Knuth: _The Art of Computer Programming Volume 4, Fascicle 1: Bitwise tricks & techniques; 
  Binary Decision Diagrams_

## Our implemeantation

The implementation is a rather thin wrapper around the Java library _JavaBDD_ which is a
Java implemntation of _BuDDy_.

See

- [JavaBDD](http://javabdd.sourceforge.net)
- [BuDDy](http://buddy.sourceforge.net/manual/main.html)

The concept of the implementation of these libraries is explained in the paper 
[An Introduction to Binary Decision Diagrams](http://www.cs.utexas.edu/~isil/cs389L/bdd.pdf)
by Henrik Reif Andersen.


## The functions

All functions with binary decision diagrams have to be executed in the
context of an initialized BDDFactory, see the documentation of JavaBDD and BuDDy.
The following macro should be used when generating a bdd with the library.

### Frame for calling JavaBDD
`(with-bddf [binding & body])` where `binding` is a vector that assigns a BDDFactory to a symbol.
   The body is evaluated in a try block, finally the BDDFactory is reset.
   
   
### Getting a BDDFactory   
   
A BDDFactory can be constructed by one of the following functions:
   
`(init-bddf :type)` where `:type` is one of `:small, :medsize, :large`.
   
`(init-bddf nodesize cachesize)` with explicit `nodesize` and `cachesize` for the internal
    data structures for the BDDFactory - see the documentation of JavaBDD and BuDDy.
    
`(reasonable-bddf phi)` returns a BDDFactory for the use with the given formula `phi`.
(Actually the number of nodes in a bdd for a given formula may be 2^{cn} for some c > 0 and n the number
of atoms in the formula. So there is no well founded relationship between the number of the atoms and the 
size of the internal data structures of the BDDFactory, i.e. the function is just a convenience.)

### Representing bdds as a Cloujre data structure

bdds are in Clojure represented as a vector of nodes, each node has a unique identifiying `no`,
the symbol for the `atom` of the node, as well as the number of the
child in the false branch `lo-no`and the number of the child in the
true branch `hi-no`.
    
Nodes are defined by
`(defrecord Node [no atom lo-no hi-no])`
   
We have two special nodes for the sinks, defined as follows
    (def ^:private false-node (Node. 0 'false 0 0))
    (def ^:private true-node  (Node. 1 'true 1 1))


### Constructing bdds

`(bdd phi)` bdd initializes the JFactory with a reasonable size depending on the number of atoms in `phi`,
   generates the internal data structure for the bdd and transforms it to
   the representation of the bdd in Clojure."
  [phi]
  
The building blocks of `bdd` are
  
`(with-bddf ...)` see above
  
`(reasonable-bddf phi)` see above
  
`(build-bddi bddf phi)` a function that uses the BDDFactory `bddf` to build the internal data structure
in JavaBDD for the bdd of `phi`.

`(build-bdd bddi)` generates a Clojure representation of the given `bddi`.
   Must be called within the context of a BDD Factory.

### Using the bdd to check satisfiability

`(sat phi)` gives an assignment vector for `phi` if the formula is satisfiable, nil if not.
   If `phi` is trivially valid, the result is true.
   
`(sat phi :all)` returns a sequence of all the satisfying assignments."

`(sat? phi)` Is `phi` satisfiable?

`(valid? phi)` Is `phi` valid?

### Visualizing bdds

`(vis-dot phi)` Visualization of the bdd for the formula `phi`.
   Generates code for graphviz (dot)."
   
`(vis-tikz phi)` Uses `dot2tex` to get the code of a picture environment in `tikz`.
   Result sometimes has to be reworked.
   
`(vis-pdf phi filename :mode)` Makes a pdf file with the visualization of the bdd for `phi`.
  `filename` is the name of the file to be generated, must have no extension.
  `mode` can be `:tikz` (default) oder `:dot`.
  In case `:dot` the function uses the command `dot`from graphviz.
  In case `:tikz` it uses furthermore `dot2tex` and `texi2pdf`.
  In both cases the generated file is open by the command `open`.

## Examples

see namespace `prop.examples.bdd`.