# Visualizing formulae

Namespace `lwb.vis`

[TikZ] (https://sourceforge.net/projects/pgf/) by Till Tantau is an awesome
 tool for creating graphic in TeX. We use it to visualize the syntax tree
 of formulae in the propositional, predicate and linear temporal logic.
 
## The functions

`vis phi` generates TikZ-code for the formula `phi`.
 
 Since `{` and `}` are reserved characters in Clojure, one has to
 use `<` and `>` as grouping characters, e.g. `P_<12>` will be
 printed as _P<sub>12</sub>_.
 
 `vis-pdf phi filename` generates a pdf file with the syntax tree of
 the given formula `phi`. `filename` ist just the name of the file 
 to be generated without extension. The resulting files will have the 
 extensions `.tex` and `.pdf` respectively. 
 
 Prerequisite for `vis-pdf` is that the programs `texi2pdf' and `open`
 are accessible.

