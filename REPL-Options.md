Here is the list of REPL options that can be passed to all
ClojureScript REPLs.

- [:repl-verbose](https://github.com/clojure/clojurescript/wiki/REPL-options#repl-verbose)
- [:watch](https://github.com/clojure/clojurescript/wiki/REPL-Options#watch)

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