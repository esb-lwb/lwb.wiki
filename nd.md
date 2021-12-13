# Natural Deduction

Library for natural deduction written in Clojure. 
It supports propositional, predicate and temporal logic (LTL) 
out of the box and is expandable with own deduction rules and logics. 

Natural Deduction may be used interactive in a Clojure REPL or embedded
as a part of a project.

## Syntax

Formulas are represented in a clojure-like syntax. 

math syntax    | clojure-like syntax
---------------|-----------
A &#x22A2; B   | `(infer A B)`
A &#x22C0; B   | `(and A B)`
A &#x22C1; B   | `(or A B)`
A &#x2192; B   | `(impl A B)` 
&#x00AC;A      | `(not A)` 
&#x22A4;       | `truth`
&#x22A5;       | `contradiction`
&#x2200;x P(x) | `(forall [x] (P x))`
&#x2203;x P(x) | `(exists [x] (P x))` 
*i:* A         | `(at [i] A)` 
&#x25A1;A      | `(always A)` 
&#x25CB;A      | `(atnext A)` 
&#x2662;A      | `(finally A)` 
A &#x1D4E4; B  | `(until A B)` 

## Interactive proving

Interactive natural deduction is provided by the namespace `lwn.nd.repl`,
see [API documentation](https://rawgit.com/esb-lwb/lwb/master/docs/lwb.nd.repl.html). 

As first step one has to load the rules (and already proved theorems) of
a logic: e.g. `(load-logic :prop)` 

The three logics are:

- `:prop` classical propositional logic
- `:pred` classical predicate logic
- `:ltl`  linear temporal logic

### Proof

`(proof [premises] conclusion)` starts a new proof.

```clojure
=> (proof '(and A B) 'A)
  ----------------------------------------
1:	(and A B)      :premise
2:	...
3:	A
  ----------------------------------------
```
> Formulas must be quoted since otherwise clojure tries to evaluate them.

### Steps

In proofing a claim natural deduction in lwb checks the given proof
steps. There are several functions for proof steps:

`(step-f rule lines)` makes a forward step with the 
given *rule* and the given *lines*

```clojure
=> (proof '(and A B) 'A)
  ----------------------------------------
1:	(and A B)      :premise
2:	...
3:	A
  ----------------------------------------
=> (step-f :and-e1 1)
  ----------------------------------------
1:	(and A B)      :premise
2:	A              :and-e1 (1)
  ----------------------------------------
```

`(step-b rule lines)` makes a backward step with the 
given *rule* and the given *lines*

```clojure
=> (proof '[(impl A B) (impl B C)] '(impl A C))
  ----------------------------------------
1:	(impl A B)      :premise
2:	(impl B C)      :premise
3:	...
4:	(impl A C)
  ----------------------------------------
  
=> (step-b :impl-i 4)
  ----------------------------------------
1:	(impl A B)      :premise
2:	(impl B C)      :premise
     -------------------------------------
3:	| A             :assumption
4:	| ...
5:	| C
	 -------------------------------------
6:	(impl A C)
  ----------------------------------------
```

#### New parts of a proof

At certain steps the natural deduction engines inserts new formulas or
new elements of the universe (in the case of `:pred` or new states (in
the case of `:ltl`. These new invented items are marked in the form `?1`
e.g.

The function `(swap old new)` is used to replace such invented items
with the actual formula (or element or state) that's needed to advance
the proof.

An example:
```clojure
=> (proof '(or P (not P)))
=> (step-b :raa 2)
   --------------------------------------------------
    ------------------------------------------------
1:  | (not (or P (not P)))                  :assumption 
2:  | ...                                    
3:  | contradiction                          
    ------------------------------------------------
4: (or P (not P))                           :raa [[1 3]]
   --------------------------------------------------
=> (step-b :not-e 3)	 
   --------------------------------------------------
    ------------------------------------------------
1:  | (not (or P (not P)))                  :assumption 
2:  | ...                                    
3:  | (not ?1)                               
4:  | ...                                    
5:  | ?1                                     
6:  | contradiction                         :not-e [3 5]
    ------------------------------------------------
7: (or P (not P))                           :raa [[1 6]]
   --------------------------------------------------
=> (swap '?1 '(or P (not P)))	 
   --------------------------------------------------
    ------------------------------------------------
1:  | (not (or P (not P)))                  :assumption 
2:  | ...                                    
3:  | (or P (not P))                         
4:  | contradiction                         :not-e [1 3]
    ------------------------------------------------
5: (or P (not P))                           :raa [[1 4]]
   --------------------------------------------------
```	 

#### Optional Parameters

With an optional parameter it's possible to do the example a bit
smarter:


```clojure
=> (proof '(or P (not P)))
=> (step-b :raa 2)
   --------------------------------------------------
    ------------------------------------------------
1:  | (not (or P (not P)))                  :assumption 
2:  | ...                                    
3:  | contradiction                          
    ------------------------------------------------
4: (or P (not P))                           :raa [[1 3]]
   --------------------------------------------------
=> (step-f :not-e 3 1)
   --------------------------------------------------
    ------------------------------------------------
1:  | (not (or P (not P)))                  :assumption 
2:  | ...                                    
3:  | (or P (not P))                         
4:  | contradiction                         :not-e [1 3]
    ------------------------------------------------
5: (or P (not P))                           :raa [[1 4]]
   --------------------------------------------------
```
#### More functions

`(subclaim formula)` inserts a subclaim as intermediate proof
obligation.

`(load-theorem id)` loads the current proof as a theorem with the given
id into the current theorem storage. That's useful to use subproofs.

`(undo)` sets the proof one proof step back.

`(show)` the current proof.

`(show-rules)` prints the rules of the current logic.

`(show-theorems)` prints the already proved and exported theorems 
of the current logic.

### Export

It is possible to export a solved proof, in order to use it in other proofs 
as a theorem:

`(export filename id)` exports the current proof as a theorem with the
given id into the given file.

`(import-theorems filename)` imports the theorems in the given file into
the current theorem storage.

`(show-proof id)` shows the proof of a previously exported theorem
provided it's loaded in the current logic via `load-logic`.

### TeX support

`(texify)` generates TeX code of the current proof

`(texify filename)` generates a pdf documenting the current proof.

## Examples

- Proofs of theorems of propositional logic: see [Examples propositional logic](nd-prop).
- Proofs of theorems of predicate logic: see [Examples predicate logic](nd-pred).
- Proofs of theorems of LTL: see [Examples LTL](nd-ltl).


## More about natural deduction

A good book is _Proof and Disproof in Formal Logic_ by Richard Bornat.
Richard Bornat and Bernard Sufrin developed the proof calculator Jape
which in many respects is an example for natural deduction in lwb.

The rules for the linear temporal logic in lwb are based on the PhD
thesis _Natural Deduction Systems for Temporal Logic_ by Davide
Marchignoli.

