ClojureScript cannot currently compile itself. The following enumerates the remaining tasks:

* Portable [tools.reader](https://github.com/clojure/tools.reader) than runs on Node.js
* ClojureScript compiler source conditionalized with feature expressions to map Clojure
  types to ClojureScript ones: `clojure.lang.PersistentVector` -> `cljs.core/Vector`
* Native macroexpander - currently we rely on Clojure's
* Port all relevant macros - currently we import several macros from Clojure itself
