In order to test ClojureScript patches in your own project (assuming you are using lein-cljsbuild) please do the following.

# Lein 1.7.X

git clone clojurescript into a directory in your project called checkouts. Add the following to your project.clj

```clojure
:extra-classpath-dirs ["checkouts/clojurescript/src/clj"
                       "checkouts/clojurescript/src/cljs"]
```

Apply the patch and use lein-cljsbuild as usual.

# Lein 2

git clone clojuresript into your project directory. Append the following to your :source-paths in your project.clj

```clojure
:source-paths [... your source paths ...
               "checkouts/clojurescript/src/clj"
               "checkouts/clojurescript/src/cljs"]
```

Apply the patch and use lein-cljsbuild as usual.