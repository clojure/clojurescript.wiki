When packaging a non-Closure compatible library for ClojureScript consumption make sure to include the development version of the library, the production version of the library, and an externs file. For example if you were packaging React for consumption the directory structure should look like the following:

```
src/deps.cljs
src/react/react.js
src/react/react.min.js
src/react/externs.js
```

Note that you must specify **deps.clj**