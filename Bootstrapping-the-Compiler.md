See https://github.com/swannodette/cljs-bootstrap

Current status:

* ClojureScript can now compile both its analyzer & compiler w/o errors. Can eval trivial ClojureScript exprs from within the JS host.

The following enumerates the remaining tasks:

* ClojureScript compiler source conditionalized with feature expressions to support optional bootstrap to JavaScript. In progress.
* Add macro support by appending `cljs.core` macros (including imported ones) to end of standard library and suppressing the usual redef warnings for this special case.

_\* you can use the [CLJS API reference] to help identify imported macros and related Clojure types_

[CLJS API reference]:https://github.com/cljsinfo/api-refs/tree/catalog#-clojurescript-api-reference

#### cljs-in-cljs from 2012

As a point of reference, https://github.com/kanaka/clojurescript is a previous project to bootstrap the ClojureScript compiler. It is fairly dated since it was forked from the main tree on Nov 16th, 2012, however, it was self-hosting and allowed for a fully browser-based REPL: http://clojurescript.net/ A presentation of the project from Clojure West 2013 is here: http://www.infoq.com/presentations/cljs-in-cljs