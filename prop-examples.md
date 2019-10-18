# Propositional Logic - Examples

## Examples

### Coloring
 
Namespace `lwb.prop.examples.coloring`

A formula is constructed which expresses that a planar map can be colored by a set of colors.
As an example, we show that 3 colors suffice for a map of the states and territories of Australia.

### Feature models

Namespace `lwb.prop.examples.feature-model`

Domain specific language for feature models in lwb together with the
transformation of feature models to formulas of  propositional logic.

### Sudoku 

Namespace `lwb.prop.examples.sudoku`

A puzzle is represented as a vector of digits with an "." for an unknown value in 
the puzzle

`(solve puzzle)` solves a puzzle        
`(pretty-print puzzle)` prints a puzzle

### Jabeh

Namespace `lwb.prop.examples.jabeh`

Look at [AMS Blog](http://blogs.ams.org/mathgradblog/2015/09/15/fresh-beginnings/) for rules and 
more information about Jabeh.

A puzzle is represented as a map with the keys `:col-holes`, `:row-holes` and `:field`. 
The first two keys each return a list of the numbers of holes in the columns resp. the rows. 
The third list contains a matrix with  the entries.

The arrows are represented by numbers which show directions. The numbering starts at the 
top right in clockwise direction. All other fields contain the symbol `u` for the 
unknown value or a dot ".".

The solution is then held in the `:field` key. Instead of the dots there are now 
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

