# Interactive Combinatory Logic

Namespace `lwb.cl.repl`

This namespace contains the functions to perform an interactive session doing combinatory logic.

###### An example

We start a session with the function `(session term)`.

``` 
(session '[B M (R M B) x])
; --- Current session -----------------
;     0: [B M (R M B) x]  [:given]
; -------------------------------------
```

In this example, we want to show that `[B M (R M B)]` is a fixed point combinator `Theta`,
i.e. `Theta x = x (Theta x)`. 

First we nedd to define the combinators used.

```
(def-combinator '[B f g x] '[f (g x)])
(def-combinator '[M x] '[x x])
(def-combinator '[R x y z] '[y z x])
```

Now we can make a sequence of reduction by means of `(red combinator-key)`:

``` 
(red :B)
(red :M)
(red :R)
(red :B)
(red :M)

; --- Current session -------------------------
;     0: [B M (R M B) x]          [:given]
;     1: [M (R M B x)]            [:red :B 1]
;     2: [R M B x (R M B x)]      [:red :M 1]
;     3: [B x M (R M B x)]        [:red :R 1]
;     4: [x (M (R M B x))]        [:red :B 1]
;     5: [x (R M B x (R M B x))]  [:red :M 1]
; ---------------------------------------------
```

and then some further steps including expansions:

````
(exp :B 2)
(red :B)
(exp :M)
(exp :B 2)

; --- Current session -----------------------------
;     0: [B M (R M B) x]              [:given]
;     1: [M (R M B x)]                [:red :B 1]
;     2: [R M B x (R M B x)]          [:red :M 1]
;     3: [B x M (R M B x)]            [:red :R 1]
;     4: [x (M (R M B x))]            [:red :B 1]
;     5: [x (R M B x (R M B x))]      [:red :M 1]
;     6: [x (B (R M B x) (R M B) x)]  [:exp :B 2]
;     7: [x (R M B x (R M B x))]      [:red :B 1]
;     8: [x (M (R M B x))]            [:exp :M 1]
;     9: [x (B M (R M B) x)]          [:exp :B 2]
; -------------------------------------------------
````

and we get the result, that `B M (R M B) x = x (B M (R M B) x)`, a fixed point combinator.


###### A second example, showing `swap` and `undo`

We want to show that we can expand the term `[x]` to `[S K K x]`.

````
(def-combinators-ski)

(session '[x])
(exp :K)

; --- Current session ----------
;     0: [x]       [:given]
;     1: [K x ?1]  [:exp :K 1]
; ------------------------------
````

Since `K` is a cancellator, we got an invented fresh variable `?1`, that we must
substitute:

````
(swap '?1 '[(K x)])

; --- Current session -------------
;     0: [x]          [:given]
;     1: [K x (K x)]  [:exp :K 1]
; ---------------------------------

````

Now let's expand with `K` again -- oops:

````
(exp :K)

; --- Current session --------------------
;     0: [x]                 [:given]
;     1: [K x (K x)]         [:exp :K 1]
;     2: [K (K x (K x)) ?2]  [:exp :K 1]
; ----------------------------------------
````

We can now undo the last step and end the session by expansion  with `S`:

````
(undo)
(exp :S)

; --- Current session -------------
;     0: [x]          [:given]
;     1: [K x (K x)]  [:exp :K 1]
;     2: [S K K x]    [:exp :S 1]
; ---------------------------------
````






