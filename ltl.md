# Linear Temporal Logic (LTL)

Namespace `lwb.ltl`, see [API documentation](https://rawgit.com/esb-dev/lwb/master/docs/lwb.ltl.html). 

## Representation of propositions in Clojure

Atomic propositions, short atoms, are represented by Clojure symbols,
e.g., `P` or `Q`.

A proposition is an atom or a constant, or an expression composed
of boolean operators, propositional atoms and constants in the usual
lispy syntax, e.g., `(impl P (impl Q P)`.

## Additional operators 

In addition to the operators of propositional logic, ltl has the temporal
operator

operator | description | arity
-------- | ----------- | -----
always | holds in every state | unary
atnext | holds in the next state | unary
finally | holds in some later state | unary
until | first holds until second is true | binary
release | second remains true until and including once first becomes true | binary

## Functions

### Well-formed formulas

Is `phi` a well-formed formula?   
`(wff? phi)` returns true or false.   
`(wff? phi :msg)` returns true or a message on the error in `phi`.   
e.g. `(wff? '(always P))'`

### Negation normal form

A formula in ltl is in negation normal form, iff

1. the operator `not` appears only on atomic propositions,
2. the other propositional operators are just `and` and `or`,
3. constants can be `true` and `false`,
4. as temporal operators just `atnext`, `until`, and `release` can appear.

Is `phi` a literal?     
`(literal? phi)` checks whether `phi` is a literal
e.g. `(literal? '(not P))`

Transformation of a formula of ltl to negation normal form      
`(nnf phi)` returns the negation normal form of `phi`.     
e.g. `(nff '(always (finally P))`

Is `phi` in negation normal form?      
`(nnf? phi)` checks whether `phi` is nnf.     
`(nnf? phi :msg)` checks whether `phi` is nnf, gives msg if not

### Visualisation of formulas

Generation of tikz-code or pdf visualising the formula       
`(texify phi)` generates tikz-code     
`(texify phi filename)` generates and opens pdf       
e.g. `(texify '(always (finally P)) "infinitely-often"'`

### Kripke structures

Namespace `lwb.ltl.kripke`, see [API documentation](https://rawgit.com/esb-dev/lwb/master/docs/lwb.ltl.kripke.html). 

A Kripke structure is a map with the following keys:

The set of atomic propositions defining the "worlds" in the states is given
with the keyword `:atoms`.

The nodes of a Kripke structure are represented by pairs of a keyword and a set of the
atoms of the structure that are true at that node, associated with the keyword
`:nodes`.

The edges of a Kripke structure is a set of vectors of the keywords of the nodes that are
connected by that edge, associated with the keyword `:edges`.

The keyword :initial indicates the starting state of the Kripke model.

Here is the specification:      
```clojure
(s/def ::atoms (s/coll-of atom? :kind set? :distinct true :into #{}))
(s/def ::nodes (s/map-of keyword? (s/coll-of atom? :kind set? :distinct true :into #{})))
(s/def ::initial keyword?)
(s/def ::edges (s/coll-of (s/tuple keyword? keyword?) :into #{}))
```

For Kripke structure we have the following constraints:

1. the initial node is an element of the node set,
2. all nodes of edges are elements of the node set,
3. for each node there is at least one edge which starts at that node,nd
4. the set of true atoms of a node is a subset of `:atoms`

```clojure
(defn kripke-ok?
  [{:keys [atoms nodes initial edges]}]
  (let [nodeset   (set (keys nodes))
        nodeset'  (set (flatten (seq edges)))
        nodeset'' (set (map first (seq edges)))
        atomset   (reduce set/union (vals nodes))]
    (and (contains? nodeset initial)
         (= nodeset nodeset')
         (= nodeset nodeset'')
         (set/subset? atomset atoms))))
```         

The final specification of a Kripke structure, i.e. a model in the linear temporal logic.     
`(s/def ::model (s/and kripke-ok? (s/keys :req-un [::nodes ::initial ::edges])))`

Here are two examples

```clojure
(def ks1 {:atoms   '#{P Q}
          :nodes   {:s_1 '#{P Q}
                    :s_2 '#{P Q}
                    :s_3 '#{P}}
          :initial :s_1
          :edges   #{[:s_1 :s_2]
                     [:s_2 :s_1]
                     [:s_2 :s_3]
                     [:s_3 :s_3]}})

(def ks2 {:atoms   '#{P}
          :nodes   {:s_1 '#{}
                    :s_2 '#{P}
                    :s_3 '#{}}
          :initial :s_1
          :edges   #{[:s_1 :s_2]
                     [:s_1 :s_3]
                     [:s_2 :s_2]
                     [:s_3 :s_3]}})
```                       
 
### Visualisation of Kripke structures

Visualisation of the Kripke structure `ks`.      

`(dotify ks mode)` generates code for graphviz, mode `:dot` or `:neato`.

`(tikzify ks mode)` uses `dot2tex` and generates code for `tikz`, mode `:dot` or `:neato`.

`(texify ks filename mode)` generates a pdf file of the given Kripke structure. 

### Evaluation of a LTL formula in a Kripke structure, aka model checking

The steps for checking if the Kripke structure `ks` fulfills the formula `phi` are:

1. Construct a Büchi automaton corresponding to the given Kripke structure `ks`.
2. Take the neagation `(not phi)` of the formula and translate it to a Büchi automaton.
3. Build the synchronized product of the two automaton. A successful run
   in the product correspond to the initial runs of `ks`  satisfying `(not phi)`.
   Thus: if the product is empty, `phi` is true in `ks` otherwise the product
   automaton gives a counterexample.
   
The function for step 1 is defined in namespace `lwb.ltl.buechi`:      

`(ks->ba ka)` given the Kripke structure `ks` we construct a corresponding Büchi automaton `ba`.

For step2 we use the library LTL2 Buchi, see the follwong section

Step 3 is part of the function `eval-phi` defined in namespace `lwb.ltl.eval`:

`(eval-phi ks phi)` checks whether the LTL formula `phi` is true in the Kripke structure `ks`.

`(eval-phi ks phi :counter-expl` returns a counterexample if the formula is not true.  
The counterexample is a vector of ints indexing the nodes in the given
Kripke structure beginning with index `1`.

### Büchi automaton and satisfiability of LTL formulas

Namespaces `lwb.ltl.buechi`, see [API documentation](https://rawgit.com/esb-dev/lwb/master/docs/lwb.ltl.buechi.html) and
`lwb.ltl.sat`, see [API documentation](https://rawgit.com/esb-dev/lwb/master/docs/lwb.ltl.sat.html). 

Checking the satisfiability of LTL formulas and finding a model i.e. a Kripke structure is done in two steps:

1. A Büchi automaton for the formula is generated. For this step lwb uses the library `ltl2buchi`, which has been
   developed by Dimitra Giannakopoulou and Flavio Lerda, see 
   [Website of Dimitra Giannakoploulou at NASA Ames](https://ti.arc.nasa.gov/profile/dimitra/).
2. Form the Büchi automaton (if not empty), we construct a Kripke structure as a model for the formula.   

In namespace `lwb.ltl.buechi`:

`(fml phi)` transforms a formula of LTL in our lispy notation into an Formula object of `ltl2buchi`.

`(translate phi)` uses `ltl2buchi` for the translation of `phi` into a Büchi automaton, instantiated as a Graph object 
 of `ltl2buchi`.

`(ba phi)` generates a Büchi automaton represented as a Clojure data structure from `phi`.

#### Functions to analyze Büchi automaton

`(id->node ba id)` returns the node of the automaton with the given `id`.

`(accepting? ba id)` checks whether the node with the given `id` is an accepting node.

`(init-id ba)` gives the initial node of the automaton `ba`.

`(ids->edge ba from to)` returns the edge of the automaton from the node with the id `from` to
the node with the id `to`.

`(loop? ba id)` checks whether the node with `id` has a loop, i.e. an edge from `id` to `id`.

`(path ba)` returns a sequence of the paths beginning at the initial node and leading into
a cycle that has an accepting node.

In namespace `lwb.ltl.sat`:

`(ba->ks ba)` transforms a Büchi automaton into a Kripke structure.

`(sat phi)` gives a model i.e. a Kripke structure for the LTL formula `phi` if the formula is staisfiable, returns 
nil otherwise.

`(sat? phi)` Is `phi` satisfiable?

`(valid? phi)` Is `phi` valid?

### Constructing a Büchi automaton from a given Kripke structure

In namespace `lwb.ltl.buechi`:

`(ks->ba ka)` given the Kripke structure `ks` we construct a corresponding Büchi automaton `ba`.

