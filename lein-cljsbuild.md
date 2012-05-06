We recommend using [lein-cljsbuild](https://github.com/emezeske/lein-cljsbuild) over using the ClojureScript compiler directly.

If you'd like to work against ClojureScript master, make a checkouts directory in your project and clone the ClojureScript repository into it. Then modify your project.clj to look something like this:

```clojure
(defproject foo "0.0.0" 
  :description "A logic/relational programming library for Clojure"
  :extra-classpath-dirs ["checkouts/clojurescript/src/clj"
                         "checkouts/clojurescript/src/cljs"]
  :dev-dependencies [[lein-cljsbuild "0.1.8"]]
  :cljsbuild {:builds {:release {:source-path "src"
                                 :compiler {:optimizations :advanced
                                            :output-to "main.js"}}}})
```