# lwb Logic WorkBench

The Logic WorkBench (lwb) comprises tools for propositional, predicate, and
linear temporal logic. It is written in Clojure.

lwb is a playground, it's work in progress.

## Getting started

<!-- not maintained anymore
#### Using lwb in atom

1. Download atom from [atom.io](https://atom.io)
2. Load the package `lwb-ui` in atom
3. Set Autocomplete Characters in the Settings of bracket-matcher to `(), [], {}, "", “”, ‘’, «», ‹›`
4. Activate the package by using the menu item `Packages/Logic Workbench/Toggle`

October 2019: The package manager of atom installs not the right version of ink. You should use revision 0.10.10 of ink. And: You should have installed leiningen on your machine. 

You are now ready to explore all the functions 
for propositional logic, predicate logic, linear temporal logic, and combinatory logic.

The key combination `control-shift-t` evaluates the expression under the cursor
in the REPL.-->

#### lwb in a Clojure development environment

1. Clone lwb from [esb-lwb](https://github.com/esb-lwb/lwb) and create a project in your favorite
setting for Clojure development
2. Put the libraires `kodkod` and `ltl2buchi` into your local maven repository, 
see [lwb/Dependencies](https://github.com/esb-lwb/lwb#dependencies) 

You are now ready to play with the Logic Workbench

#### Dependencies to other programms
- Some functions of lwb use TeX, so using them you should have a running 
TeX distribution on your machine. The TeX code that is generated in lwb uses the 
following packages of TeX: `standalone.cls`,  `amssymb`, `MnSymbol`, `babel`, `tikz`, `tikz-qtree`, `logicproof`.
- Some functions use [graphviz](https://www.graphviz.org) together with [dot2tex](https://ctan.org/pkg/dot2tex).


## Propositional Logic

[[More about propositional logic|prop]]

[[Binary Decision Diagrams|bdd]]

[[Examples|prop-examples]]

## Predicate Logic

[[More about predicate logic|pred]]

[[Examples|pred-examples]]

## Linear Temporal Logic

[[More about ltl|ltl]]

## Visualizing formulas

[[Visualisung formulas with tikz|vis]]

## Natural Deduction

[[More about natural deduction|nd]]

[[Examples of natural deduction in propositional logic |nd-prop]]

[[Examples of natural deduction in predicate logic |nd-pred]]

[[Examples of natural deduction in linear temporal logic |nd-ltl]]

## Combinatory Logic

[[More about combinatory logic|cl]]

[[Interactive Combinatory Logic|cl-repl]]

[[Examples|cl-examples]]

### License

The use and distribution terms for this software are covered by the Eclipse Public License 1.0, 
(https://opensource.org/licenses/eclipse-1.0.php).
By using this software in any fashion, you are agreeing to be bound by the terms of this license.
You must not remove this notice, or any other, from this software.

### Collaborators

Markus Bader, Mathias Gutenbrunner, Marcel Hoppe, Nicola Justus, Daniel Kirsten, Jens Lehnhäuser, 
Juan Markowich, Marco Stephan, Tobias Völzel

