ClojureScript REPLs can take nearly all the same options that can be supplied to 
`cljs.closure/build`, for details see [[Compiler Options]]. This page documents additional supported options.

- [:repl-verbose](https://github.com/clojure/clojurescript/wiki/REPL-options#repl-verbose)
- [:watch](https://github.com/clojure/clojurescript/wiki/REPL-Options#watch)
- [:watch-fn](https://github.com/clojure/clojurescript/wiki/REPL-Options#watch-fn)

#### repl-verbose

Enable verbose reporting for the REPL. Useful for debugging. Defaults to `false`.

```clojure
:repl-verbose true
```

#### watch

Watch a source directory for recompilation to avoid spinning up an additional JVM.

```clojure
:watch "src"
```

#### watch-fn

```clojure
:watch-fn (fn [] (println "built!"))
```

A function of no arguments to run after a successful build.
