# Visualising formulae

Namespace `lwb.vis`

[TikZ](https://sourceforge.net/projects/pgf/) by Till Tantau is an awesome
tool for creating graphic in TeX. We use it to visualize the syntax tree
of formulae in the propositional, predicate and linear temporal logic.
 
## The functions

`(texify phi)` generates TikZ-code for the formula `phi`.
 
Since `{` and `}` are reserved characters in Clojure, one has to
use `<` and `>` as grouping characters, e.g. `P_<12>` will be
printed as _P<sub>12</sub>_.
 
`(texify phi filename)` generates a pdf file with the syntax tree of
the given formula `phi`. `filename` is just the name of the file 
to be generated without extension. The resulting files will have the 
extensions `.tex` and `.pdf` respectively. 
 
For `texify` a TeX systems must be installed. The call of TeX and the call to open
the generated PDF file is platform dependent - see namespace `lwb.util.shell`.

